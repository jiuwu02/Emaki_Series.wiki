# EmakiCooking 工位与流程

本页按当前实现说明 Cooking 的玩家交互流程、系统检查顺序和四类工位的真实行为。重点是“源码里现在怎么跑”，不是概念性功能介绍。

## 当前总入口

EmakiCooking 的玩家入口不是统一总菜单，而是：

1. 在世界里与配置好的工位方块交互
2. 配合正确工具、碗、燃料或水分源
3. 需要时再用 `/ecooking inspect hand` 排查物品来源

## 总体交互流程

```mermaid
flowchart TD
    interact["玩家与世界方块交互"] --> listener["CookingStationListener"]
    listener --> match["按方块来源匹配工位类型"]
    match --> runtime["对应工位 RuntimeService"]
    runtime --> check["权限 / 潜行 / 热源 / 节流 / 配方检查"]
    check --> state["读写 data/stations 状态"]
    state --> reward["完成时发放结果或回写槽位"]
```

## 所有工位共享的几条规则

### 1. 是否触发工位，先看 `block_source`

工位不是靠固定 `Material` 写死，而是看：

- `stations.chopping_board.block_source`
- `stations.wok.block_source`
- `stations.grinder.block_source`
- `stations.steamer.block_source`

如果安装了 `CraftEngine`，这些来源也可以匹配自定义方块。

### 2. 默认都要求玩家潜行

当前四类工位在默认配置中都设置了：

```yaml
require_sneaking: true
```

所以很多“为什么没反应”的第一原因，不是配方错，而是玩家没有潜行。

### 3. 工位中间状态默认会持久化

运行时会把工位状态写到：

```text
plugins/EmakiCooking/data/stations/<world>/<x>_<y>_<z>.yml
```

这也是为什么重载或重进后，部分工位还能恢复中间进度。

### 4. 工位被破坏时，会尽量掉出已存物品

当前四类工位在破坏时都会尝试：

- 读出已保存状态
- 把中间食材或结果掉到方块上方
- 删除状态文件

## 砧板工作流

### 默认配置入口

| 项目 | 默认值 |
| ---- | ---- |
| 工位方块 | `minecraft-oak_log` |
| 是否潜行 | `true` |
| 切割节流 | `1000 ms` |
| 默认工具 | `minecraft-iron_axe` |
| 完成后掉落结果 | `true` |

### 当前真实交互顺序

| 操作 | 当前行为 |
| ---- | ---- |
| 左键空砧板且手上有可识别物品 | 放入 1 个食材，并记录来源 |
| 左键已有食材的砧板且空手 | 直接取回当前食材 |
| 左键已有食材的砧板且手持非刀具 | 提示需要正确工具 |
| 左键已有食材的砧板且手持刀具 | 增加切割次数、扣刀具耐久、可能切手 |
| 右键已有食材的砧板 | 直接取回当前食材 |

### 完成判定

砧板当前按这条线工作：

1. 根据已放入食材的 `input.source` 找配方
2. 读取 `cuts_required`
3. 每次有效切割后累加 `cut_count`
4. 达到阈值时发放 `result.outputs` 与 `result.actions`
5. 清理展示实体和状态文件

### 当前最容易误解的一点

右键砧板当前不是“切一下”，而是“取回食材”。真正切割使用的是：

- 左键
- 并且要手持 `tool_sources` 中允许的刀具

## 炒锅工作流

### 默认配置入口

| 项目 | 默认值 |
| ---- | ---- |
| 工位方块 | `minecraft-iron_block` |
| 是否潜行 | `true` |
| 是否需要碗出锅 | `true` |
| 翻炒节流 | `5000 ms` |
| 断火超时 | `30000 ms` |
| 默认锅铲 | `minecraft-iron_shovel` |
| 默认热源等级 | `minecraft-campfire=1`、`minecraft-magma_block=2`、`minecraft-lava=3` |

### 当前真实交互顺序

| 操作 | 当前行为 |
| ---- | ---- |
| 左键空炒锅且手持食材 | 只有在下方有有效热源时才会放入第一份食材 |
| 左键已有食材的炒锅且手持食材 | 按顺序追加食材；若与最后一种来源相同则叠加数量 |
| 左键已有食材的炒锅且手持锅铲 | 翻炒全部食材，增加总翻炒次数和每项翻炒次数 |
| 右键已有食材的炒锅且手持锅铲 | 显示锅内内容、总翻炒和当前火候 |
| 左键已有食材的炒锅且手持碗 | 尝试按当前配方出锅 |
| 左键已有食材的炒锅且空手 | 取回最后一个食材；如果已经翻炒过，可能触发烫伤 |

### 当前出锅判定顺序

源码里，炒锅结果不是只看“有没有这条配方”，而是还会继续判断：

1. 食材顺序与数量是否命中某条配方
2. 当前火候等级是否满足 `heat_level`
3. 总翻炒次数是否落在 `stir_total.min/max`
4. 每种食材的 `stir_rule` 与实际翻炒次数是否匹配
5. 不匹配数量是否落在 `fault_tolerance` 允许范围内
6. 是否触发全局失败概率
7. 是否因为断火超时被判定为过火

最终会落到四个分支之一：

- `result.success`
- `result.undercooked`
- `result.overcooked`
- `result.invalid`

### 当前最容易误解的点

1. 第一份食材入锅时就需要有效热源，不是等最后出锅时才检查。
2. 默认需要手持碗才能出锅，因为 `need_bowl: true`。
3. 右键锅铲是查看内容，不是翻炒；翻炒使用左键。

## 研磨机工作流

### 默认配置入口

| 项目 | 默认值 |
| ---- | ---- |
| 工位方块 | `minecraft-grindstone` |
| 是否潜行 | `true` |
| 完成检查周期 | `20 ticks` |
| 完成后掉落结果 | `true` |

### 当前真实交互顺序

1. 玩家潜行左键研磨机
2. 主手必须有可识别物品
3. 当前工位不能已经处于运行中
4. 根据物品来源匹配 `input.source`
5. 命中配方后取走 1 个输入物
6. 写入开始时间、配方 ID 与玩家上下文
7. 后台定时器按 `check_delay_ticks` 轮询是否完成

### 完成时会做什么

- 根据 `grind_time_seconds` 计算是否达到完成时间
- 发放 `result.outputs` 与 `result.actions`
- 发送完成提示
- 清理工位状态

### 当前最容易误解的一点

研磨机不是放进去立刻出料，也没有当前可见 GUI。它更像一个“开始加工 -> 后台计时 -> 时间到结算”的世界工位。

## 蒸锅工作流

### 默认配置入口

| 项目 | 默认值 |
| ---- | ---- |
| 工位方块 | `minecraft-barrel` |
| 是否潜行 | `true` |
| GUI 类型 | `HOPPER` |
| 默认槽位 | `5` |
| 下方有效热源 | `minecraft-furnace`、`minecraft-smoker` |
| 是否自动点燃热源 | `true` |
| 默认燃料 | `minecraft-stick`、`minecraft-coal`、`minecraft-charcoal` |
| 默认水分源 | `minecraft-water_bucket`、`minecraft-potion` |

### 当前真实交互顺序

| 操作 | 当前行为 |
| ---- | ---- |
| 右键蒸锅本体 | 检查下方是否有有效热源，有则打开 GUI |
| 右键热源块且主手为空 | 显示当前燃烧时间、水分、蒸汽与总体进度 |
| 右键热源块且主手为水分源 | 消耗输入物，增加 `moisture`，必要时返还输出容器 |
| 右键热源块且主手为燃料 | 延长 `burning_until_ms`，可自动点燃热源 |
| 关闭 GUI | 把当前槽位内容快照保存回状态文件 |

### 后台 tick 当前怎么推进

蒸锅每秒会做三类事：

1. 如果正在燃烧且仍有水分，就按 `steam_production_efficiency` 把水分转成蒸汽。
2. 根据 `steam_consumption_efficiency` 扣基础蒸汽消耗。
3. 对每个可匹配配方的槽位，按 `steam_conversion_efficiency` 推进进度。

如果蒸汽不足：

- 会先扣掉能扣的基础与配方蒸汽
- 进度只按比例推进
- 若 `reset_progress_when_steam_empty: true`，蒸汽耗尽时会把已命中配方的槽位进度清零

### 完成时的两种结果去向

蒸锅完成某一槽配方后，有两种收尾方式：

1. `drop_result: true`
   结果直接掉落 / 发放到世界或玩家侧。
2. `drop_result: false` 且结果可安全回写槽位
   第一项输出会回写到原槽位，并把进度归零。

### 当前最容易误解的点

1. 蒸锅本体打开 GUI 时就会检查热源，不是 GUI 打开后才发现不能烧。
2. 加燃料 / 加水分的入口在蒸锅下方热源块，不是 GUI 内按钮。
3. 当前同一口蒸锅只允许一个玩家会话；已被占用时会提示 `in_use`。

## 当前推荐的排查顺序

1. 工位方块来源是否匹配 `block_source`
2. 玩家是否潜行
3. 玩家是否有工位权限
4. 主手物品是否能被 `/ecooking inspect hand` 识别
5. 配方文件是否放在正确的 `recipes/<station>/` 子目录
6. 改完配置后是否执行了 `/ecooking reload`

## 相关页面

- [EmakiCooking-Commands-and-Permissions](./EmakiCooking-Commands-and-Permissions.md)
- [EmakiCooking-Recipes-and-Data](./EmakiCooking-Recipes-and-Data.md)
- [EmakiCooking-Legacy-Import](./EmakiCooking-Legacy-Import.md)
