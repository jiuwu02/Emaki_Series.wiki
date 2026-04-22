# EmakiCooking Commands and Permissions

本页只讨论 Cooking 的命令、权限和运维入口。

## 主命令

- `/ecooking`
- 别名：`/ec`

## 子命令一览

| 子命令 | 用法 | 权限 | 发送者 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| `help` | `/ecooking help` | `emakicooking.use` | 玩家 / 控制台 | 查看帮助 |
| `reload` | `/ecooking reload` | `emakicooking.reload` 或 `emakicooking.admin` | 玩家 / 控制台 | 重载配置、语言、配方与运行时 |
| `inspect hand` | `/ecooking inspect hand` | 玩家满足 `emakicooking.inspect`、`emakicooking.admin` 或 `emakicooking.use` 之一 | 仅玩家 | 检查主手物品的 CoreLib 来源标识 |
| `convert old dryrun` | `/ecooking convert old dryrun` | `emakicooking.convert` 或 `emakicooking.admin` | 玩家 / 控制台 | 解析旧版目录并生成报告，不写入新资源 |
| `convert old apply` | `/ecooking convert old apply` | `emakicooking.convert` 或 `emakicooking.admin` | 玩家 / 控制台 | 备份当前数据后导入旧版配置、配方与工位状态 |

## 根命令当前行为

- 直接输入 `/ecooking`
- 或输入 `/ecooking help`

两者当前都会显示帮助，不会打开任何工位 GUI。

> [!IMPORTANT]
> `inspect hand` 这一分支的处理器当前允许 `emakicooking.use` 直接通过，所以即使 `plugin.yml` 里存在 `emakicooking.inspect`，普通玩家只要拥有主命令权限，也能使用手持物品检查。这是当前源码中的真实行为。

## 权限节点

| 权限 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `emakicooking.use` | `true` | 根命令 `/ecooking` 的注册权限 |
| `emakicooking.reload` | `op` | 重载配置、语言、配方与运行时 |
| `emakicooking.inspect` | `op` | 手持物品检查节点 |
| `emakicooking.convert` | `op` | 旧版导入 dryrun / apply |
| `emakicooking.admin` | `op` | 管理员总权限 |
| `emakicooking.station.chopping_board.use` | `true` | 砧板基础交互 |
| `emakicooking.station.chopping_board.cut` | `true` | 砧板切割 |
| `emakicooking.station.wok.use` | `true` | 炒锅基础交互 |
| `emakicooking.station.wok.stir` | `true` | 炒锅翻炒 |
| `emakicooking.station.wok.serve` | `true` | 炒锅出锅 |
| `emakicooking.station.grinder.use` | `true` | 研磨机开工 |
| `emakicooking.station.steamer.use` | `true` | 蒸锅打开与基础使用 |
| `emakicooking.station.steamer.fuel` | `true` | 蒸锅加燃料 |
| `emakicooking.station.steamer.moisture` | `true` | 蒸锅加水分源 |

## 工位权限如何落到真实交互

### 砧板

- `use`：放食材、取回食材、基础交互
- `cut`：手持配置中的刀具进行切割

### 炒锅

- `use`：加料、查看锅内容、基础交互
- `stir`：手持锅铲左键翻炒
- `serve`：拿碗或空手尝试出锅

### 研磨机

- `use`：左键放料并开始计时

### 蒸锅

- `use`：打开蒸锅 GUI、查看蒸锅信息
- `fuel`：向下方热源结构加入燃料
- `moisture`：加入水分源，例如水桶或药水

## 配方权限

除插件级权限外，四类配方当前都还支持单独声明：

```yaml
permission: "emakicooking.recipe.some_id"
```

一旦声明：

- 砧板 / 研磨机在匹配输入时会跳过无权限玩家
- 炒锅在匹配可用菜谱时会跳过无权限玩家
- 蒸锅在按槽位寻找配方时会跳过无权限玩家

也就是说，“工位能用”不代表“所有菜谱都能做”。

## `reload` 的当前行为

当前 `/ecooking reload` 会：

1. 重新检查默认文件与目录
2. 重新加载语言与主配置
3. 重新加载四个配方目录
4. 刷新工位配置读取服务
5. 刷新四类工位运行时

它适合在以下场景使用：

- 你刚改了 `config.yml`
- 你刚往 `recipes/` 里新增或修改了配方
- 你刚调整了蒸锅 GUI 配置资源

## `inspect hand` 适合什么时候用

- 你要写新配方，但不知道物品实际来源写什么
- 你导入旧版数据后，想确认来源是否已转换成新格式
- 你怀疑物品没有被 CoreLib 正确识别

## `convert old dryrun` / `apply` 的区别

### dryrun

- 只读取 `old/` 中的旧版文件
- 只生成转换报告
- 不写入新配置、配方或工位状态

### apply

- 先备份当前 `config.yml`、`recipes/`、`data/stations/`
- 再写入转换后的资源
- 最后自动重载 Cooking 运行时

报告与备份路径会通过消息提示给出，默认分别位于：

- `plugins/EmakiCooking/data/legacy-import-report.yml`
- `plugins/EmakiCooking/backup/pre-import-<timestamp>/`

## Tab 补全

- 第一参数：`help`、`reload`、`inspect`、`convert`
- `inspect` 第二参数：`hand`
- `convert` 第二参数：`old`
- `convert old` 第三参数：`dryrun`、`apply`
