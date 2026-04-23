# EmakiForge 安装指南

本页面向准备在服务器中正式落地 `EmakiForge 3.2.0` 的服主与配置维护者。重点不是泛泛而谈“把 JAR 扔进 `plugins/`”，而是把当前版本真实的依赖关系、首启资源、命令入口和迁移注意点讲清楚。

## 当前版本基线

| 项目 | 当前要求 | 依据 |
| ---- | ---- | ---- |
| 插件版本 | `3.2.0` | `EmakiForge/pom.xml` |
| Java | `21` | 根 `pom.xml` 的 `maven.compiler.release` |
| 服务端 API | `1.21.11-R0.1-SNAPSHOT` | 根 `pom.xml` 的 `spigot.api.version` |
| 硬依赖 | `EmakiCoreLib` | `plugin.yml -> depend` |
| 软依赖 | `EmakiAttribute`、`PlaceholderAPI` | `plugin.yml -> softdepend` |

## 安装前先理解当前依赖结构

```mermaid
graph LR
    core["EmakiCoreLib<br/>必装"]
    attr["EmakiAttribute<br/>可选"]
    papi["PlaceholderAPI<br/>可选"]
    forge["EmakiForge 3.2.0"]

    core --> forge
    attr -.->|"属性桥接"| forge
    papi -.->|"占位符与条件文本"| forge
```

### 这张图在当前源码里的含义

1. 没有 `EmakiCoreLib`，Forge 不能启动。
2. 没有 `EmakiAttribute`，Forge 仍能工作，但属性写入与属性联动能力会受限。
3. 没有 `PlaceholderAPI`，Forge 仍能工作，但部分条件表达式和文本占位符生态联动会缺失。
4. 外部物品源识别不是 Forge 自己独立实现的一套，而是依赖 CoreLib 的物品源体系。

## 标准安装步骤

### 1. 先确认前置

至少确认：

1. `EmakiCoreLib` 已安装。
2. 服务端使用 Java 21。
3. 你准备放入的 Forge JAR 与当前文档版本线一致。

### 2. 把 JAR 放入 `plugins/`

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
└── EmakiForge-3.2.0.jar
```

如果你需要属性联动，再额外放入：

```text
plugins/
└── EmakiAttribute-3.2.0.jar
```

### 3. 首次启动后核对默认资源

当前源码中会释放的默认资源如下：

```text
plugins/EmakiForge/
├── config.yml
├── gui/
│   ├── editor_gui.yml
│   ├── forge_gui.yml
│   └── recipe_book.yml
├── lang/
│   └── zh_CN.yml
└── recipes/
    └── flame_sword.yml
```

> [!IMPORTANT]
> 当前默认资源里没有 `materials/` 独立材料目录，也没有 `recipe_book_gui.yml` 这个文件名。请以当前源码中的真实文件结构为准。

## 首次启动后先看哪几个文件

### `config.yml`

这是 Forge 的全局行为入口。当前默认配置重点包括：

- `language`
- `release_default_data`
- `quality`
- `number_format`
- `permission`
- `condition`
- `history`

其中最值得先理解的是 `quality`。当前品质系统已经把展示推荐收敛到 `structured_presentation`，而不是继续依赖脆弱的纯文本拼接。

### `gui/forge_gui.yml`

这是玩家锻造主界面模板。当前默认模板是 5 行界面，核心槽位包括：

- `blueprint_inputs`: `10, 19`
- `capacity_display`: `16`
- `required_materials`: `20, 11, 29`
- `optional_materials`: `13, 14, 22, 23, 31, 32`
- `confirm`: `34`

当前默认模板没有单独声明 `target_item` 逻辑槽位；`25` 号位仍在 `core_frame` 区域里。不要再按旧文档把它当成稳定的目标物品槽。

### `gui/recipe_book.yml`

这是配方图鉴 GUI。当前模板为 6 行，关键槽位包括：

- `recipe_list`: `0-44`
- `prev_page`: `45`
- `close`: `49`
- `next_page`: `53`

### `gui/editor_gui.yml`

这是锻造资源编辑器 GUI，当前包含多页面工作流，至少涉及：

- `index`
- `list`
- `document`
- `grid`
- `confirm`

### `recipes/flame_sword.yml`

这是当前源码里唯一默认释放的示例配方，适合拿来确认：

- 配方匹配
- 蓝图要求
- 材料槽位
- 品质系统
- 结果装配

## 当前命令入口

Forge 当前使用 `/emakiforge` 作为根命令，别名为 `/eforge`、`/ef`。真正的功能入口是子命令。

### 玩家常用命令

```text
/emakiforge help
/emakiforge forge
/emakiforge book
```

### 管理与编辑命令

```text
/emakiforge reload
/emakiforge list recipe
/emakiforge editor
/emakiforge edit recipe <id>
/emakiforge create recipe [id]
/emakiforge delete recipe <id>
/emakiforge input <内容|cancel>
```

### 当前权限节点

`plugin.yml` 中明确声明的权限包括：

- `emakiforge.use`
- `emakiforge.book`
- `emakiforge.reload`
- `emakiforge.editor`
- `emakiforge.editor.delete`
- `emakiforge.editor.*`
- `emakiforge.admin`

## 安装成功的最小验证清单

### 启动层面

至少满足：

1. Forge 没有因为缺失 CoreLib 而报依赖错误。
2. 控制台没有持续抛出资源加载异常。
3. `plugins/EmakiForge/` 目录已经生成。

### 命令层面

至少测试：

1. `/emakiforge help`
2. `/emakiforge forge`
3. `/emakiforge book`

如果你是管理员，还应测试：

4. `/emakiforge editor`

### 配方层面

建议直接用默认示例配方验证三件事：

1. 蓝图槽能识别图纸输入。
2. 材料槽能识别必需材料与可选材料。
3. 点击确认后能走完整个锻造流程。

## 当前版本需要注意的地方

## 1. 当前版本不再支持配方里的 `target_item`

当前 Forge 配方只要包含 `target_item` 节点，就会在加载期被直接拒绝。

在现行 DSL 下，配方层面是否仍依赖运行期目标输入，只看：

- `result.output_item` 是否为空

如果 `result.output_item` 已配置，Forge 直接使用它作为输出基底；只有当它为空时，系统才会进入 `requiresTargetInput()` 分支。当前默认 `forge_gui.yml` 本身没有单独声明 `target_item` 逻辑槽位，因此不要再把它表述成“25 号目标槽”。

## 建议的首轮配置顺序

### 如果你只想先跑通流程

按这个顺序做：

1. 不改 `config.yml`
2. 不改 `gui/*.yml`
3. 先让 `flame_sword.yml` 跑通
4. 确认 `/emakiforge forge` 和 `/emakiforge book` 没问题

### 如果你想开始做服内配置

建议顺序：

1. 先改 [EmakiForge-Recipes](./EmakiForge-Recipes.md) 中涉及的配方结构
2. 再改 [EmakiForge-GUI-Templates](./EmakiForge-GUI-Templates.md) 中的槽位与显示模板
3. 最后改 [EmakiForge-Quality-System](./EmakiForge-Quality-System.md) 的品质池与展示

这样更容易把“逻辑错了”与“只是界面不好看”分开排查。

## 下一步建议阅读

1. [EmakiForge](./EmakiForge.md)
2. [EmakiForge-Recipes](./EmakiForge-Recipes.md)
3. [EmakiForge-Materials-and-Blueprints](./EmakiForge-Materials-and-Blueprints.md)
4. [EmakiForge-GUI-Templates](./EmakiForge-GUI-Templates.md)
5. [EmakiForge-Quality-System](./EmakiForge-Quality-System.md)
6. [EmakiForge-Workflow](./EmakiForge-Workflow.md)
