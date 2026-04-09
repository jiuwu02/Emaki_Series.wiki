# EmakiStrengthen Commands and Permissions

本页只讨论 Strengthen 的命令、权限和运维入口。

## 主命令

- `/emakistrengthen`
- 别名：`/estrengthen`、`/es`

## 子命令一览

| 子命令                              | 用法                                                  | 权限                                 | 说明            |
| ----------------------------------- | ---------------------------------------------------- | ------------------------------------ | --------------- |
| `help`                              | `/emakistrengthen help`                             | `emakistrengthen.use`              | 查看帮助          |
| `open`                              | `/emakistrengthen open`                             | `emakistrengthen.use`              | 打开强化界面        |
| `reload`                            | `/emakistrengthen reload`                           | `emakistrengthen.reload` 或 `admin` | 重载配置与在线强化层    |
| `inspect [player]`                  | `/emakistrengthen inspect`                          | `emakistrengthen.use` 或 `admin`    | 查看自己或目标玩家主手状态 |
| `refresh [player]`                  | `/emakistrengthen refresh [player]`                 | `emakistrengthen.admin`            | 刷新自己或目标玩家背包强化层 |
| `setstar <star> [recipe]`           | `/emakistrengthen setstar 8 weapon_physical`        | `emakistrengthen.admin`            | 直接设置主手物品星级    |
| `clearcrack`                        | `/emakistrengthen clearcrack`                       | `emakistrengthen.admin`            | 清空主手物品锻印      |
| `givecatalyst <id> [amount] [player]` | `/emakistrengthen givecatalyst copper_ingot 16 Bob` | `emakistrengthen.admin`            | 发放强化材料物品      |

## 权限节点

| 权限                       | 默认值    | 说明       |
| ------------------------ | ------ | -------- |
| `emakistrengthen.use`    | `true` | 基础使用与查看  |
| `emakistrengthen.reload` | `op`   | 重载资源     |
| `emakistrengthen.admin`  | `op`   | 管理员运维与修改 |

## 控制台 / 玩家限制

### 只能由玩家执行

- `open`
- `setstar`
- `clearcrack`

这些命令直接读取或修改执行者主手物品，因此控制台无法使用。

### 控制台也可执行

- `help`
- `reload`
- `inspect <player>`
- `refresh <player>`
- `givecatalyst <id> [amount] <player>`

## `reload` 的当前行为

当前 `/emakistrengthen reload` 会：

1. 关闭当前在线玩家已打开的强化 GUI
2. 重新加载语言与主配置
3. 重新加载 `recipes/`、`gui/`
4. 刷新在线玩家背包中的强化层显示

如果你刚改过强化配方或 GUI 配置，这是最直接的运维入口。

## `inspect` 会显示什么

`inspect` 读取目标玩家主手物品的强化状态，并输出：

- `eligible` - 当前物品是否可强化
- `reason` - 不可强化时的原因键
- `recipe` - 命中的强化配方 ID
- `source` - 识别到的底层物品来源
- `star` - 当前星级
- `crack` - 当前锻印层数
- `first_reach` - 已记录的首次达成里程碑

## `setstar` 与 `clearcrack` 的用途

- `setstar` 适合在服主调试、活动补偿或测试配方时直接写入星级
- `clearcrack` 适合修复异常锻印状态或手工清理测试物品

这两者都会重建主手物品的 `strengthen` 层，而不是只改一段 Lore。

## `givecatalyst` 的当前来源

`givecatalyst` 会从配方加载器的材料目录中按 ID 读取材料定义，再通过 CoreLib 物品源工厂创建并发放到玩家背包。

如果背包满了，多余物品会掉落在玩家脚边。

## Tab 补全

- 第一参数：`help`、`open`、`reload`、`inspect`、`refresh`、`setstar`、`clearcrack`、`givecatalyst`
- `inspect` / `refresh` 第二参数：在线玩家名
- `setstar` 第二参数：`0` 到 `max_star`
- `setstar` 第三参数：已加载的配方 ID
- `givecatalyst` 第二参数：已加载的材料 ID
- `givecatalyst` 第三参数：常用数量提示
