# EmakiCooking 安装指南

本页面向准备在服务器中正式落地 `EmakiCooking 2.0.0` 的服主与配置维护者。重点不是泛泛而谈“把 JAR 丢进 `plugins/`”，而是把当前版本真实的依赖、首启目录、默认示例配方、工位入口与迁移能力说明白。

## 当前版本基线

| 项目 | 当前要求 | 依据 |
| ---- | ---- | ---- |
| 插件版本 | `2.0.0` | `EmakiCooking/pom.xml` |
| 主配置版本 | `2.1.0` | `EmakiCooking/src/main/resources/config.yml` |
| Java | `21` | 根 `pom.xml` 的 `maven.compiler.release` |
| 服务端 API | `1.21.11-R0.1-SNAPSHOT` | 根 `pom.xml` 的 `spigot.api.version` |
| 硬依赖 | `EmakiCoreLib` | `plugin.yml -> depend` |
| 软依赖 | `CraftEngine` | `plugin.yml -> softdepend` |

## 安装前先理解当前依赖结构

```mermaid
graph LR
    core["EmakiCoreLib<br/>必装"]
    ce["CraftEngine<br/>可选"]
    cooking["EmakiCooking 2.0.0"]

    core --> cooking
    ce -.->|"自定义方块匹配 / 自定义方块事件"| cooking
```

### 这张图在当前源码里的含义

1. 没有 `EmakiCoreLib`，Cooking 不能启动。
2. 没有 `CraftEngine`，Cooking 仍能工作，但只能按原版来源匹配工位，无法接入 CraftEngine 自定义方块事件。
3. `CraftEngine` 的作用主要是扩展工位方块来源，不是替代 CoreLib，也不是奖励分发层。

## 标准安装步骤

### 1. 先确认前置

至少确认：

1. `EmakiCoreLib` 已安装并能正常启动。
2. 服务端使用 Java 21。
3. 你准备放入的 Cooking JAR 与当前文档版本线一致。

### 2. 把 JAR 放入 `plugins/`

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
└── EmakiCooking-2.0.0.jar
```

如果你要让工位方块支持 CraftEngine 自定义方块来源，再额外放入：

```text
plugins/
└── CraftEngine-*.jar
```

### 3. 首次启动后核对默认资源

当前源码的首启结果分成“包内已有文件”和“运行时创建目录”两类：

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
│   └── stations/         # 运行中按坐标写入
├── old/                  # 旧版导入输入目录
└── backup/               # apply 导入时写入备份
```

> [!IMPORTANT]
> 当前默认资源里已经附带 4 份最小示例配方。只要 `config.yml` 中 `release_default_data: true`，首启或重载时就会把这些 bundled recipes 释放到服务器数据目录。

## 首次启动后先看哪几个文件

### `config.yml`

这是 Cooking 的全局行为入口。当前重点配置包括：

- `language`
- `release_default_data`
- `legacy_import.old_directory`
- `display_adjustments.*`
- `stations.chopping_board.*`
- `stations.wok.*`
- `stations.grinder.*`
- `stations.steamer.*`

如果你想先验证玩法触发，优先看每个工位的：

- `block_source`
- `require_sneaking`
- 工具来源 / 热源 / 燃料 / 水分规则

> [!NOTE]
> 当前配置注释已经明确写出推荐来源格式为 `minecraft-iron_axe`、`mc-iron_axe`、`v-iron_axe` 或裸 ID；不要再按旧习惯写 `minecraft:iron_axe`。

### `lang/zh_CN.yml`

当前所有玩家与管理员可见提示都集中在这里，包括：

- 帮助命令
- 重载结果
- 旧版导入报告摘要
- 砧板 / 炒锅 / 研磨机 / 蒸锅的交互提示

### `gui/steamer.yml`

这是蒸锅工作区资源描述文件。要注意两件事：

1. 它描述蒸锅 GUI 的标题、库存类型和槽位数量。
2. 现在蒸锅 GUI 的 `title`、`inventory_type`、`inventory_slots` 直接以这个文件为准，不再通过 `config.yml -> stations.steamer.inventory` 间接定义。

### `recipes/`

当前首启就会带出四份最小样例，分别对应四个工位：

- `recipes/chopping_board/cut_carrot.yml`
- `recipes/wok/simple_stew.yml`
- `recipes/grinder/bone_meal.yml`
- `recipes/steamer/steamed_cod.yml`

它们更适合当“链路验证模板”，不是完整商业化内容库。

### `old/`

如果你是从旧版迁移，首启后就可以把旧文件放进这个目录，再通过 `/ecooking convert old dryrun` 检查转换结果。

## 安装成功的最小验证清单

### 启动层面

至少满足：

1. Cooking 没有因为缺失 CoreLib 而报依赖错误。
2. `plugins/EmakiCooking/` 目录已经生成。
3. 控制台没有持续抛出配置读取异常。

### 命令层面

建议至少测试：

```text
/ecooking help
/ecooking inspect hand
```

如果你是管理员，再测试：

```text
/ecooking reload
/ecooking convert old dryrun
```

### 工位层面

建议先用默认配置逐项确认触发入口：

1. 砧板：潜行左键 `minecraft-oak_log`，能放上食材或用刀切割。
2. 炒锅：潜行与 `minecraft-iron_block` 交互，下方热源默认支持 `minecraft-campfire`、`minecraft-magma_block`、`minecraft-lava`。
3. 研磨机：潜行左键 `minecraft-grindstone`，能在匹配配方时开始计时。
4. 蒸锅：潜行右键 `minecraft-barrel`，且其下方为 `minecraft-furnace` 或 `minecraft-smoker` 时能打开 GUI。

## 当前版本需要注意的地方

### 1. Cooking 已附带四工位最小示例配方

这意味着：

- 功能入口和工位状态持久化已经存在
- 首次落服后可以直接基于 bundled recipes 做最小功能验证
- 如果你不想自动释放这些示例配方，可以把 `release_default_data` 设为 `false`

如果你只是想先确认功能链路是否正常，可以先：

1. 用 `/ecooking inspect hand` 检查物品来源
2. 直接使用 bundled 的最小配方做链路测试
3. 再按服内需求替换成正式配方

### 2. 当前文档以源码为准，仍建议做一次服内实测

当前源码层面，四工位运行时和命令入口都已经实现；但如果你要正式上线，仍建议按“砧板 -> 炒锅 -> 研磨机 -> 蒸锅”的顺序做一轮落服验证，尤其是：

- 工位方块匹配
- 奖励掉落位置
- 工位破坏后的掉落与清理
- 重载后状态恢复

## 建议的首轮配置顺序

### 如果你只想先跑通系统

按这个顺序做：

1. 不改 `config.yml`
2. 先直接使用 bundled 默认配方做最小测试
3. 用默认工位方块逐个测试
4. 再考虑是否切换到 CraftEngine 自定义方块

### 如果你是从旧版迁移

建议顺序：

1. 把旧文件放进 `old/`
2. 先执行 `/ecooking convert old dryrun`
3. 看完 `data/legacy-import-report.yml`
4. 再执行 `/ecooking convert old apply`

## 下一步建议阅读

1. [EmakiCooking](./EmakiCooking.md)
2. [EmakiCooking-Commands-and-Permissions](./EmakiCooking-Commands-and-Permissions.md)
3. [EmakiCooking-Stations-and-Workflow](./EmakiCooking-Stations-and-Workflow.md)
4. [EmakiCooking-Recipes-and-Data](./EmakiCooking-Recipes-and-Data.md)
5. [EmakiCooking-Legacy-Import](./EmakiCooking-Legacy-Import.md)
