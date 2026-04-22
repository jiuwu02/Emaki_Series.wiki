# EmakiStrengthen Commands and Permissions

本页说明 Strengthen 当前版本的命令、权限和运维入口。

## 主命令

- `/emakistrengthen`
- 别名：`/estrengthen`、`/es`

> 当前源码中，直接执行 `/emakistrengthen` 会显示帮助，而不是直接打开 GUI。

## 子命令一览

| 子命令 | 用法 | 权限 | 说明 |
| ---- | ---- | ---- | ---- |
| `help` | `/emakistrengthen help` | `emakistrengthen.use` | 查看帮助 |
| `open` | `/emakistrengthen open` | `emakistrengthen.use` | 打开强化界面 |
| `reload` | `/emakistrengthen reload` | `emakistrengthen.reload` 或 `emakistrengthen.admin` | 重载配置与在线状态 |
| `inspect [player]` | `/emakistrengthen inspect` | `emakistrengthen.use` 或 `emakistrengthen.admin` | 查看自己或目标玩家主手状态 |
| `refresh [player]` | `/emakistrengthen refresh [player]` | `emakistrengthen.admin` | 刷新自己或目标玩家背包中的强化层 |
| `setstar <star> [recipe]` | `/emakistrengthen setstar 8 weapon_physical` | `emakistrengthen.admin` | 直接设置主手物品星级 |
| `clearstate` | `/emakistrengthen clearstate` | `emakistrengthen.admin` | 移除主手物品上的强化层并重建 |
| `clearcrack` | `/emakistrengthen clearcrack` | `emakistrengthen.admin` | 清空主手物品锻印并重建 |
| `givecatalyst <id> [amount] [player]` | `/emakistrengthen givecatalyst copper_ingot 16 Bob` | `emakistrengthen.admin` | 发放强化材料物品 |

## 权限节点

| 权限 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `emakistrengthen.use` | `true` | 基础使用、查看帮助与 `inspect` |
| `emakistrengthen.reload` | `op` | 重载资源 |
| `emakistrengthen.admin` | `op` | 管理员运维、修改与发放材料 |

## 玩家 / 控制台限制

### 必须由玩家执行

- `open`
- `setstar`
- `clearstate`
- `clearcrack`

这些命令都需要读取或修改执行者主手物品，因此控制台不能直接使用。

### 控制台可执行

- `help`
- `reload`
- `inspect <player>`
- `refresh <player>`
- `givecatalyst <id> [amount] <player>`

`inspect` 和 `refresh` 如果不给目标玩家，默认只会对执行者生效；因此控制台使用时应显式填写玩家名。

## `reload` 的当前行为

当前 `/emakistrengthen reload` 会：

1. 重新执行插件 bootstrap
2. 重载主配置、语言、配方和 GUI
3. 刷新在线玩家的强化相关状态
4. 输出当前加载到的配方、材料和 GUI 数量摘要

如果你刚改过 `recipes/` 或 `gui/`，这是首选运维入口。

## `inspect` 会显示什么

`inspect` 会读取目标玩家主手物品，并输出当前解析结果：

- `eligible` - 是否可强化
- `reason` - 不可强化时的原因键
- `recipe` - 当前命中的强化配方 ID
- `source` - 解析到的底层物品源
- `star` - 当前星级
- `crack` - 当前锻印值
- `first_reach` - 已记录的首次达成里程碑

这也是排查“为什么这件装备不能强化”的第一入口。

## `clearstate` 与 `clearcrack` 的区别

### `clearstate`

- 要求主手物品上存在强化层
- 调用强化服务清理 `strengthen` 层
- 完成后把重建后的物品写回主手

适合：

- 修复历史异常强化层
- 测试结构化展示迁移后的回退效果
- 手工清理测试物品

### `clearcrack`

- 不移除整个强化层
- 只把锻印值清到 `0`
- 再按当前状态重建物品

适合：

- 修正异常锻印
- 服主调试成功率相关逻辑

## `setstar` 的当前行为

`setstar` 会通过管理员状态写入流程直接修改主手物品的强化状态，然后重建最终物品。  
这不是简单改一个 NBT 数值或一段 Lore，而是完整重算强化层。

## `givecatalyst`

`givecatalyst` 会从已加载配方的材料目录中解析材料 token，然后通过 CoreLib 物品源工厂创建物品并发给玩家。

如果背包已满，多余物品会掉落到玩家脚边。

## Tab 补全

- 第一参数：`help`、`open`、`reload`、`inspect`、`refresh`、`setstar`、`clearstate`、`clearcrack`、`givecatalyst`
- `inspect` / `refresh` 第二参数：在线玩家名
- `setstar` 第二参数：`0` 到当前加载配方中的最大星级
- `setstar` 第三参数：已加载配方 ID
- `givecatalyst` 第二参数：已加载材料 ID
- `givecatalyst` 第三参数：常用数量提示
- `givecatalyst` 第四参数：在线玩家名
