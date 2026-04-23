# EmakiCoreLib

`EmakiCoreLib` 是整套 Emaki 仓库的基础设施模块。它不直接面向玩家提供“玩法系统”，但几乎所有可见功能都建立在它之上，包括：

- GUI 模板与会话框架
- YAML 动作链
- 多来源物品识别与创建
- 经济与占位符桥接
- 物品分层装配、结构化展示、回退重建

如果你只看一个模块就想搞懂 Forge / Strengthen / Gem 为什么能稳定叠加，优先看 CoreLib。

## 模块定位

| 项目 | 当前值 |
| ---- | ---- |
| 插件名 | `EmakiCoreLib` |
| 版本 | `3.2.0` |
| 主类 | `emaki.jiuwu.craft.corelib.EmakiCoreLibPlugin` |
| `api-version` | `1.21` |
| 软依赖 | `Vault`、`CoinsEngine`、`PlaceholderAPI`、`MMOItems`、`ItemsAdder`、`Nexo`、`NeigeItems`、`CraftEngine` |
| 直接面向玩家命令 | 无 |

## CoreLib 在整套系统中的作用

```mermaid
graph TD
    subgraph inputs["输入"]
        yaml["YAML 配置"]
        item["ItemStack / 物品源"]
        gui["GUI 模板"]
    end

    subgraph core["EmakiCoreLib"]
        action["Action System"]
        source["Item Source Service"]
        assembly["Item Assembly Service"]
        guiCore["GUI Framework"]
        economy["Economy / Placeholder / Expression"]
    end

    subgraph business["业务模块"]
        forge["Forge"]
        strengthen["Strengthen"]
        gem["Gem"]
        attr["Attribute"]
    end

    yaml --> action
    yaml --> guiCore
    item --> source
    source --> assembly
    gui --> guiCore

    action --> forge
    action --> strengthen
    action --> gem
    guiCore --> forge
    guiCore --> strengthen
    guiCore --> gem
    assembly --> forge
    assembly --> strengthen
    assembly --> gem
    economy --> forge
    economy --> strengthen
    economy --> gem
    economy --> attr
```

## CoreLib 当前最值得先理解的四块能力

### 1. Action System

Action System 负责把 YAML 中的动作串编译成可执行行为。常见场景包括：

- 锻造前置提示
- 强化成功 / 失败反馈
- 宝石升级广播
- 成本不足提示

详细见 [EmakiCoreLib-Action-System](./EmakiCoreLib-Action-System.md)。

### 2. GUI Framework

GUI Framework 负责：

- 读取 GUI 模板
- 维护玩家会话
- 把逻辑槽位映射到实际物理槽位
- 触发点击交互控制器

业务模块几乎都把玩家入口收敛到 GUI，因此这部分不是“可选知识”，而是排查交互问题的基础。详细见 [EmakiCoreLib-GUI-System](./EmakiCoreLib-GUI-System.md)。

### 3. Item Source System

CoreLib 提供统一的物品源服务，使不同模块都能用相同 shorthand 处理物品：

| 物品源 | 示例 |
| ---- | ---- |
| 原版 | `diamond_sword` / `minecraft-diamond_sword` |
| MMOItems | `mi-...` / `mmoitems-...` |
| ItemsAdder | `ia-...` / `itemsadder-...` |
| Nexo | `no-...` / `nexo-...` |
| NeigeItems | `ni-...` / `neigeitems-...` |
| CraftEngine | `ce-...` / `craftengine-...` |

详细见 [EmakiCoreLib-Item-Sources](./EmakiCoreLib-Item-Sources.md)。

### 4. Item Assembly

这是当前整套架构最关键的一块。它决定：

- 多模块展示如何叠加
- 为什么可以移除某一层后重建物品
- 为什么 `structured_presentation` 已经成为推荐主路径
- 为什么新功能不应继续依赖“对最终 Lore 做字符串回滚”

详细见 [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)。

## 当前模块内的能力分层

| 层级 | 主要能力 | 典型被谁调用 |
| ---- | ---- | ---- |
| 文本与占位符层 | MiniMessage、占位符替换、表达式 | 所有模块 |
| 外部桥接层 | Vault、CoinsEngine、PlaceholderAPI、外部物品源 | Forge / Strengthen / Gem / Attribute |
| 运行时基础设施层 | 异步调度、缓存、性能监控 | CoreLib 自身与业务模块 |
| 物品基础设施层 | ItemSource、ItemFactory、ItemTextBridge | Forge / Strengthen / Gem |
| 展示与装配层 | Assembly Data、Structured Presentation、Layer Snapshot | Forge / Strengthen / Gem |
| 行为与交互层 | Action、GUI Template、Session、Renderer | Forge / Strengthen / Gem |

## CoreLib 当前最重要的设计结论

### 结构化展示优先于旧式文本操作

CoreLib 当前以 `structured_presentation` 作为唯一受支持的分层展示路径，旧展示字段已从运行时移除：

- `structured_presentation.base_name_policy`
- `structured_presentation.base_name_template`
- `structured_presentation.name_contributions`
- `structured_presentation.lore_sections`

原因不是“新语法更潮”，而是它更适合：

- 跨模块叠加
- 分层排序
- 局部移除
- 审计数据持久化

### 装配器面向“层数据”，不是面向“最终文本”

当前业务模块真正写入的是层快照，不是最后那几行 Lore 文本。最终展示由装配器统一渲染。这意味着：

- 清理强化层时，不该只删 `[+12]`
- 清理宝石层时，不该只删几行宝石说明
- 重建锻造结果时，不该靠多段 `replace` 互相抢写

### CoreLib 是“通用能力收口点”

如果一个能力是多模块都要用的，优先看它有没有已经在 CoreLib 里存在，而不是每个模块各自再做一遍。例如：

- 物品源识别
- 文本桥接
- GUI 占位物品
- 动作执行
- 占位符和表达式
- 层装配

## 插件目录与默认文件

`plugins/EmakiCoreLib/` 当前默认会生成：

```text
plugins/EmakiCoreLib/
├── config.yml
└── lang/
    └── zh_CN.yml
```

### 这些文件在整套系统中的意义

- `config.yml` 当前主要提供 `action.templates` 示例，GUI / 物品源 / 装配行为应以源码和各业务模块资源文件为准
- `lang/` 负责 CoreLib 层的公共消息
- 业务模块虽然有各自的资源目录，但大量基础显示与运行时能力仍会走 CoreLib

## 什么时候你应该先回来看 CoreLib

遇到以下问题时，优先回到 CoreLib 文档，而不是只盯某个业务模块：

- 多系统叠加后名称或 Lore 顺序异常
- 删除某一层后物品没有按预期恢复
- GUI 模板与逻辑槽位映射不一致
- 外部物品源识别失败
- 经济 / Placeholder / 表达式行为与预期不一致

## 推荐阅读顺序

1. [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
2. [EmakiCoreLib-GUI-System](./EmakiCoreLib-GUI-System.md)
3. [EmakiCoreLib-Action-System](./EmakiCoreLib-Action-System.md)
4. [EmakiCoreLib-Item-Sources](./EmakiCoreLib-Item-Sources.md)
5. [EmakiCoreLib-Economy-and-Placeholders](./EmakiCoreLib-Economy-and-Placeholders.md)
6. [EmakiCoreLib-API](./EmakiCoreLib-API.md)

## 文档导航

- [安装说明](./EmakiCoreLib-Installation.md)
- [动作系统](./EmakiCoreLib-Action-System.md)
- [GUI 系统](./EmakiCoreLib-GUI-System.md)
- [物品源系统](./EmakiCoreLib-Item-Sources.md)
- [物品装配](./EmakiCoreLib-Item-Assembly.md)
- [经济与占位符](./EmakiCoreLib-Economy-and-Placeholders.md)
- [表达式引擎](./EmakiCoreLib-Expression.md)
- [异步与监控](./EmakiCoreLib-Async-and-Monitoring.md)
- [内置占位符](./EmakiCoreLib-Placeholders.md)
- [API 文档](./EmakiCoreLib-API.md)
- [常见问题](./EmakiCoreLib-FAQ.md)
