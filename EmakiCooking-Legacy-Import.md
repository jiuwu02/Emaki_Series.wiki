# EmakiCooking 旧版导入

本页说明当前源码已经内置的旧版导入流程。重点不是“理论上可以迁移”，而是新版到底从哪里读、会写到哪里、dryrun 和 apply 的差别是什么。

## 当前导入入口

| 命令 | 作用 |
| ---- | ---- |
| `/ecooking convert old dryrun` | 只读取旧版目录、构建转换结果并生成报告，不写入新资源 |
| `/ecooking convert old apply` | 先备份当前资源，再写入新版配置、配方与工位状态 |

## 当前旧版输入目录

`config.yml` 当前内置：

```yaml
legacy_import:
  old_directory: old
```

也就是说，默认输入目录是：

```text
plugins/EmakiCooking/old/
```

当前导入器会尝试读取这些文件：

```text
plugins/EmakiCooking/old/
├── Config.yml
├── Data.yml
└── Recipe/
    ├── ChoppingBoard.yml
    ├── Grinder.yml
    ├── Steamer.yml
    └── Wok.yml
```

## 当前导入流程总览

```mermaid
flowchart TD
    old["读取 old/ 旧版文件"] --> build["构建配置更新 / 配方文件 / 工位状态文件"]
    build --> dryrun["dryrun: 只写报告"]
    build --> apply["apply: 先备份当前资源"]
    apply --> write["写入新版 config / recipes / data/stations"]
    dryrun --> report["写入 data/legacy-import-report.yml"]
    write --> report
```

## dryrun 和 apply 的真实区别

### dryrun

- 会读取旧版配置、配方和工位状态
- 会构建完整转换结果
- 会写出导入报告
- 不会改动当前 `config.yml`
- 不会写入 `recipes/`
- 不会写入 `data/stations/`

### apply

- 会先备份当前运行时资源
- 会把旧版数据转换成新版目录结构
- 会写回新版配置更新
- 会写入配方文件和工位状态文件
- 命令完成后会自动触发一次运行时 reload

## apply 当前会备份什么

执行 `apply` 时，当前源码会备份：

- `config.yml`
- `recipes/`
- `data/stations/`
- `data/legacy-import-report.yml`

备份目录默认是：

```text
plugins/EmakiCooking/backup/pre-import-<timestamp>/
```

## 当前会写出什么

### 1. 导入报告

无论 `dryrun` 还是 `apply`，都会写：

```text
plugins/EmakiCooking/data/legacy-import-report.yml
```

当前命令返回里也会把报告路径发给执行者。

### 2. 配置更新

当前导入器会把旧配置中的一部分映射到新版 `config.yml`，重点集中在：

- `stations.chopping_board.*`
- `stations.wok.*`
- `stations.grinder.*`
- `stations.steamer.*`

例如：

- 工位方块来源
- 工具 / 锅铲来源
- 砧板切手伤害
- 炒锅失败结果与无效结果来源
- 蒸锅热源、燃料和水分来源

### 3. 配方文件

导入后的新版配方会写到：

```text
plugins/EmakiCooking/recipes/chopping_board/*.yml
plugins/EmakiCooking/recipes/wok/*.yml
plugins/EmakiCooking/recipes/grinder/*.yml
plugins/EmakiCooking/recipes/steamer/*.yml
```

### 4. 工位状态文件

旧版 `Data.yml` 中的运行中状态，会被拆成新版坐标文件：

```text
plugins/EmakiCooking/data/stations/<world>/<x>_<y>_<z>.yml
```

## 当前转换后的新版结构

### 砧板

旧版会转换成：

- `input.source`
- `cuts_required`
- `tool_damage`
- `result.outputs`
- `result.actions`
- 可选的 `damage_override`

### 炒锅

旧版会转换成：

- `ingredients[].source`
- `ingredients[].amount`
- `ingredients[].stir_rule`
- `heat_level`
- `stir_total.min/max`
- `fault_tolerance`
- `result.success`
- `result.undercooked`
- `result.overcooked`
- `result.invalid`

### 研磨机

旧版会转换成：

- `input.source`
- `grind_time_seconds`
- `result.outputs`
- `result.actions`

### 蒸锅

旧版会转换成：

- `input.source`
- `required_steam`
- `result.output`

## 冲突、跳过与未知来源当前怎么处理

当前导入器不会“默默吞掉问题”，而是把结果写进报告：

- `skipped`
- `conflicts`
- `unknown_sources`
- `action_context_issues`

### 配方 ID 冲突

如果旧版生成出的配方 ID 重复，当前实现会自动重命名，例如追加 `_2`、`_3`，并把冲突写进报告。

### 未知来源

如果旧版物品或方块来源无法转换成新版 CoreLib 来源：

- 对应配方或状态会被跳过或部分跳过
- 报告里会记录问题位置

### 动作上下文问题

旧版 `command ...` 奖励条目在转换为新版动作链时，如果上下文有歧义，也会被记录到 `action_context_issues`。

## 推荐的迁移步骤

1. 把旧版文件放进 `plugins/EmakiCooking/old/`
2. 先执行 `/ecooking convert old dryrun`
3. 打开 `data/legacy-import-report.yml` 检查跳过、冲突和未知来源
4. 确认无严重问题后执行 `/ecooking convert old apply`
5. 回到 `recipes/` 与 `data/stations/` 目录做一次抽样核对

## 当前最容易忽略的点

1. `dryrun` 也会写报告，所以看不到新配方文件是正常的。
2. `apply` 已经会自动 reload，不需要再手动补一次 `/ecooking reload` 才能生效。
3. 旧版目录名默认是 `old`，但你也可以通过 `legacy_import.old_directory` 改掉。
4. 当前导入器同时支持“旧配置迁移”和“旧工位状态迁移”，不是只转配方。

## 相关页面

- [EmakiCooking-Commands-and-Permissions](./EmakiCooking-Commands-and-Permissions.md)
- [EmakiCooking-Recipes-and-Data](./EmakiCooking-Recipes-and-Data.md)
- [EmakiCooking-Installation](./EmakiCooking-Installation.md)
