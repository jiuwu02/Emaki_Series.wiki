# EmakiForge

`EmakiForge` 是当前仓库中的锻造模块，负责把“图纸 + 目标物品来源 + 材料贡献 + 品质结果 + 动作反馈”组合成一条完整的锻造流程。它不是简单的“自定义合成台”，而是围绕配方、容量、品质和分层展示构建的装备生成系统。

## 模块定位

| 项目 | 当前值 |
| ---- | ---- |
| 插件名 | `EmakiForge` |
| 版本 | `3.2.0` |
| 主类 | `emaki.jiuwu.craft.forge.EmakiForgePlugin` |
| 主命令 | `/emakiforge` |
| 命令别名 | `/eforge`、`/ef` |
| 硬依赖 | `EmakiCoreLib` |
| 软依赖 | `EmakiAttribute`、`PlaceholderAPI` |

> [!IMPORTANT]
> 当前源码中，直接执行 `/emakiforge` 会显示帮助，不会直接打开锻造台。真正打开玩家锻造 GUI 的子命令是 `/emakiforge forge`。

## 当前 Forge 的五个核心概念

### 1. 配方是当前唯一的业务中心

当前默认数据里，材料和蓝图都不是单独的资源目录，而是**直接写在配方里**：

- `target_item`
- `blueprint_requirements`
- `materials`
- `quality`
- `result`
- `action`

这意味着你在排查锻造行为时，第一落点不是“材料总表”，而是具体某个 `recipes/*.yml`。

### 2. 目标物品来源不只看 `target_item`

当前配方可以通过两种方式直接确定结果基础物品：

- `target_item.item`
- `result.output_item`

只有这两个都没给时，系统才要求玩家在锻造 GUI 的目标槽里放入一件物品。详细判定见 [EmakiForge-Recipes](./EmakiForge-Recipes.md)。

### 3. 容量不是装饰字段，而是可选材料上限体系的一部分

当前锻造容量由三部分共同影响：

- `target_item.forge_capacity`
- 材料的 `capacity_cost`
- 扩容材料提供的 `capacity_bonus`

当可选材料总容量超限时，确认按钮会切换成 `confirm_blocked` 虚拟物品。

### 4. 品质系统已经接入结构化展示

全局 `config.yml` 的 `quality.item_meta.tiers.*` 当前可以直接写：

- `structured_presentation`
- `action`

### 5. 最终结果依然交给 CoreLib 装配

Forge 不是自己拼最终文本。它负责构造锻造层数据，再交给 CoreLib：

- 聚合材料数值
- 追加品质展示
- 合并结果展示
- 写入层快照与审计信息

## 玩家可见入口

### 玩家入口

| 子命令 | 作用 |
| ---- | ---- |
| `/emakiforge forge` | 打开锻造台 |
| `/emakiforge book` | 打开配方图鉴 |

### 管理入口

| 子命令 | 作用 |
| ---- | ---- |
| `/emakiforge reload` | 重载配置、配方与 GUI |
| `/emakiforge editor` | 打开资源编辑器 |
| `/emakiforge list recipe` | 列出当前已加载配方 |
| `/emakiforge edit recipe <id>` | 编辑指定配方 |
| `/emakiforge create recipe [id]` | 创建新配方草稿 |
| `/emakiforge delete recipe <id>` | 删除配方 |

命令与权限详见 [EmakiForge-Commands-and-Permissions](./EmakiForge-Commands-and-Permissions.md)。

## 默认资源目录

```text
plugins/EmakiForge/
├── config.yml
├── recipes/
│   └── flame_sword.yml
├── gui/
│   ├── forge_gui.yml
│   ├── recipe_book.yml
│   └── editor_gui.yml
└── lang/
    └── zh_CN.yml
```

## 运行时架构

```mermaid
graph TD
    player["玩家"] --> gui["Forge GUI"]
    gui --> match["Recipe Matching"]
    match --> validate["材料 / 条件 / 容量校验"]
    validate --> quality["Quality Calculation"]
    quality --> snapshot["Forge Layer Snapshot Builder"]
    snapshot --> assembly["CoreLib Item Assembly"]
    assembly --> result["最终成品"]
    result --> actions["Result / Success / Failure Actions"]
```

## 当前默认示例配方能说明什么

默认的 `flame_sword.yml` 其实已经覆盖了当前 Forge 的大部分关键能力：

- 固定目标物品源：`minecraft:diamond_sword`
- 图纸需求：`minecraft:enchanted_book`
- 必需材料与可选材料混合
- 结构化材料展示
- 容量扩展材料
- 品质保底
- 结果层 `structured_presentation`
- `action.pre` 和 `action.failure`

如果你只想先看一个真实样例，优先读 [EmakiForge-Recipes](./EmakiForge-Recipes.md)。

## Forge 适合处理什么

- 固定成品类装备生成
- 通过可选材料形成流派差异
- 通过品质制造随机梯度
- 与 Strengthen / Gem 形成“锻造 -> 强化 -> 镶嵌”的装备成长起点

## 文档导航

- [安装说明](./EmakiForge-Installation.md)
- [命令与权限](./EmakiForge-Commands-and-Permissions.md)
- [配方系统](./EmakiForge-Recipes.md)
- [材料与蓝图](./EmakiForge-Materials-and-Blueprints.md)
- [品质系统](./EmakiForge-Quality-System.md)
- [GUI 模板](./EmakiForge-GUI-Templates.md)
- [工作流](./EmakiForge-Workflow.md)
- [上下文占位符](./EmakiForge-Placeholders.md)
- [API 文档](./EmakiForge-API.md)
- [常见问题](./EmakiForge-FAQ.md)
