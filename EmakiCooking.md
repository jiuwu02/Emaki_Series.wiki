# EmakiCooking

`EmakiCooking` 是当前仓库中的烹饪模块，负责把“世界方块工位 + CoreLib 物品来源识别 + 配方匹配 + 工位状态持久化 + 成品发放”串成一条完整的做菜流程。它不是单一 GUI 插件，而是以世界交互为主、蒸锅 GUI 为辅的四工位烹饪系统。

## 模块定位

| 项目 | 当前值 |
| ---- | ---- |
| 插件名 | `EmakiCooking` |
| 插件版本 | `2.0.0` |
| 主类 | `emaki.jiuwu.craft.cooking.EmakiCookingPlugin` |
| 主命令 | `/ecooking` |
| 命令别名 | `/ec` |
| 硬依赖 | `EmakiCoreLib` |
| 软依赖 | `CraftEngine` |
| 当前主配置版本 | `config.yml -> config_version = 2.1.0` |

> [!IMPORTANT]
> 当前源码里，`/ecooking` 只是管理与排错入口，不会直接打开任意烹饪界面。真正的玩家玩法入口是与配置好的工位方块交互，其中只有蒸锅会打开 GUI。

## 当前 Cooking 的六个核心概念

### 1. 工位是第一入口，不是命令或总 GUI

EmakiCooking 当前围绕四种工位工作：

- `chopping_board` 砧板
- `wok` 炒锅
- `grinder` 研磨机
- `steamer` 蒸锅

玩家是否能触发某个工位，不是看固定方块类型写死在代码里，而是看 `config.yml -> stations.<type>.block_source` 的配置结果。

### 2. 配方匹配完全依赖 CoreLib 的物品来源

Cooking 不靠原版 `Material` 名直接硬编码配方，而是通过 CoreLib 的物品来源体系识别输入物：

- `/ecooking inspect hand` 可查看当前主手物品来源
- `input.source`、`ingredients[].source` 等字段都按来源匹配
- 如果物品没有被 CoreLib 正确识别，工位就无法命中预期配方

当前默认配置注释明确给出的推荐来源写法是：

- `minecraft-carrot`
- `mc-carrot`
- `v-carrot`
- `carrot`

当前不再推荐写 `minecraft:carrot` 这一类冒号格式。

### 3. 四类工位都有独立状态文件

当前运行时会把工位中的中间状态写入：

```text
plugins/EmakiCooking/data/stations/<world>/<x>_<y>_<z>.yml
```

这里保存的不是“全服统一列表”，而是每个世界坐标一个文件。也就是说：

- 砧板会保存当前输入和切割次数
- 炒锅会保存食材列表和翻炒次数
- 研磨机会保存开始时间和所属玩家上下文
- 蒸锅会保存 GUI 槽位、水分、蒸汽与每槽进度

### 4. 默认资源现在已经自带四份最小示例配方

当前 `src/main/resources/recipes/` 中已经内置：

- `recipes/chopping_board/cut_carrot.yml`
- `recipes/wok/simple_stew.yml`
- `recipes/grinder/bone_meal.yml`
- `recipes/steamer/steamed_cod.yml`

只要 `config.yml` 中 `release_default_data: true`，首启或重载时就会把这些 bundled 示例同步到服务器数据目录。

### 5. 旧版数据迁移是正式能力的一部分

`config.yml` 当前内置了：

```yaml
legacy_import:
  old_directory: old
```

配套命令为：

- `/ecooking convert old dryrun`
- `/ecooking convert old apply`

这意味着 EmakiCooking 已经把“旧版配方和工位状态导入”纳入正式运维入口，而不是留在临时脚本里。

### 6. 蒸锅是当前唯一的 GUI 工位

砧板、炒锅、研磨机都以世界方块左键 / 右键交互为主；蒸锅则同时包含：

- 右键蒸锅本体打开 GUI
- 右键下方热源块加燃料 / 加水分 / 查看信息
- 后台定时 tick 持续推进蒸汽生产和每槽烹饪

所以当前 Cooking 不是“一个大 GUI 包四个分页”，而是“一个世界工位系统，其中蒸锅额外带 GUI”。

## 玩家可见入口

| 工位 / 入口 | 默认工位方块来源 | 当前主要交互 |
| ---- | ---- | ---- |
| 砧板 | `minecraft-oak_log` | 左键放入食材、左键持刀切割、空手取回、右键取回 |
| 炒锅 | `minecraft-iron_block` | 左键加食材、持锅铲左键翻炒、持锅铲右键查看内容、拿碗出锅 |
| 研磨机 | `minecraft-grindstone` | 左键放入食材并开始计时 |
| 蒸锅 | `minecraft-barrel` | 右键本体开 GUI，右键下方热源块加燃料 / 加水分 / 看状态 |
| 管理入口 | `/ecooking` | 帮助、重载、物品检查、旧版导入 |

命令与权限详见 [EmakiCooking-Commands-and-Permissions](./EmakiCooking-Commands-and-Permissions.md)。

## 默认资源目录

```text
plugins/EmakiCooking/
├── config.yml
├── gui/
│   └── steamer.yml
├── lang/
│   └── zh_CN.yml
├── recipes/
│   ├── chopping_board/
│   │   └── cut_carrot.yml
│   ├── grinder/
│   │   └── bone_meal.yml
│   ├── steamer/
│   │   └── steamed_cod.yml
│   └── wok/
│       └── simple_stew.yml
├── data/
│   └── stations/
├── old/
└── backup/
```

## 运行时架构

```mermaid
graph TD
    player["玩家交互"] --> listener["CookingStationListener"]
    custom["CraftEngine 自定义方块事件<br/>可选"] --> listener
    listener --> matcher["CookingBlockMatcher"]
    matcher --> runtime["工位运行时服务"]
    runtime --> settings["CookingSettingsService"]
    runtime --> recipes["四类 Recipe Loader"]
    runtime --> state["StationStateStore"]
    runtime --> reward["CookingRewardService"]
    reward --> result["掉落 / 发放结果"]
```

### 这张图在当前源码里的含义

1. 方块匹配既支持原版来源，也支持安装了 `CraftEngine` 后的自定义方块来源。
2. 配方、工位配置、语言和状态存储是分层的，不是把所有逻辑揉进一个监听器里。
3. 玩家拿到的结果统一走 `CookingRewardService`，所以不同工位的奖励分发口径是一致的。

## 当前版本已经覆盖到什么程度

- 砧板：支持放料、切割进度、完成出料、刀具耐久、切手伤害、破坏掉落、状态恢复。
- 炒锅：支持加料、翻炒、查看内容、拿碗出锅、空手退回最后一个食材、超时烧糊、破坏掉落、状态恢复。
- 研磨机：支持开工、后台定时检查完成、记录操作者上下文、破坏掉落、状态恢复。
- 蒸锅：支持打开 GUI、单人占用控制、燃料与水分输入、蒸汽生产、按槽位推进烹饪、完成后掉落或回写槽位、破坏清理与恢复。

## EmakiCooking 适合处理什么

- 基于世界工位的沉浸式料理玩法
- 与 CoreLib 物品来源体系联动的料理配方
- 旧版料理配置向新版目录结构的迁移
- 需要持久化半成品、进度或工位库存的烹饪场景

## 文档导航

- [安装说明](./EmakiCooking-Installation.md)
- [命令与权限](./EmakiCooking-Commands-and-Permissions.md)
- [工位与流程](./EmakiCooking-Stations-and-Workflow.md)
- [配方与数据目录](./EmakiCooking-Recipes-and-Data.md)
- [旧版导入](./EmakiCooking-Legacy-Import.md)
- [常见问题](./EmakiCooking-FAQ.md)
