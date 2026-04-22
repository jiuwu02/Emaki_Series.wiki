# CoreLib 物品装配与分层回退

本页说明当前 `EmakiCoreLib` 的物品装配实现，它是 Forge、Strengthen、Gem 三个业务模块可以稳定叠加、预览、重建、清理层状态的关键基础设施。当前版本的理解重点只有一句话：

> 当前装配系统的核心对象是“基础物品 + 层快照 + 移除列表”，不是“最终名称与 Lore 的字符串补丁链”。

## 为什么这一页是整套 Wiki 的核心

如果你正在处理下列问题，这一页基本都是根因所在：

- 为什么升级宝石后不应该只在名称尾部继续拼接文本
- 为什么清理强化层时应该重建整件物品
- 为什么 Forge 品质前缀、Strengthen 星级徽记、Gem 宝石展示能共存
- 为什么某一层删掉之后，其他层应该保持原样

## 当前参与装配的核心类

| 类 | 作用 |
| ---- | ---- |
| `EmakiItemAssemblyRequest` | 描述一次装配 / 预览请求的输入 |
| `EmakiItemLayerSnapshot` | 描述单个命名空间层的快照 |
| `EmakiStructuredPresentation` | 描述结构化展示数据 |
| `StructuredPresentationRenderer` | 负责按顺序渲染名称与 Lore |
| `EmakiItemAssemblyService` | 对外提供 `preview`、`rebuild`、`removeLayer` 等入口 |

## 一次装配请求实际包含什么

当前装配请求模型为 `EmakiItemAssemblyRequest`，主要字段如下：

| 字段 | 说明 |
| ---- | ---- |
| `baseSource` | 基础物品源 |
| `amount` | 结果数量 |
| `existingItem` | 已存在物品，用于从旧物品读取原有层、基础源、数量 |
| `layerSnapshots` | 本次要追加或覆盖的层快照列表 |
| `removedNamespaceIds` | 本次要显式移除的命名空间列表 |
| `feedbackPlayerId` | 给玩家做反馈时使用的玩家 ID |

### 当前请求对象的两个关键能力

`EmakiItemAssemblyRequest` 现在内置了两个非常重要的辅助方法：

- `withoutLayer(String namespaceId)`
- `withoutLayers(Collection<String> namespaceIds)`

这两个方法不是“语法糖”而已，而是现在实现回滚的核心入口之一。业务模块不需要再自己去改最终名称或 Lore，只需要把对应层加入删除列表再重建即可。

### `removedNamespaceIds` 的当前语义

装配请求会在内部把命名空间：

- 去空白
- 转小写
- 空格转下划线
- 去重

因此你在配置和代码里应把命名空间视为稳定 ID，例如：

- `forge`
- `strengthen`
- `gem`

## 层快照里到底存了什么

当前 `EmakiItemLayerSnapshot` 包含六块数据：

| 字段 | 说明 |
| ---- | ---- |
| `namespaceId` | 层所属命名空间 |
| `schemaVersion` | 当前快照结构版本 |
| `audit` | 审计数据，记录配方、星级、宝石实例等业务信息 |
| `stats` | 数值贡献列表 |
| `presentation` | 展示入口 |
| `structuredPresentation` | 推荐的结构化展示入口 |

### 序列化到物品时的字段名

层快照写入 / 读回时，当前使用的核心键名是：

```yaml
namespace_id: "strengthen"
schema_version: 1
audit: {}
stats: []
structured_presentation: {}
```

如果你在调试 PDC 或快照编码器，这几个名字就是你应该重点关注的结构。

## 装配服务如何合并旧物品与新层

当前 `EmakiItemAssemblyService` 的合并逻辑可以概括为：

```mermaid
flowchart TD
    request["Assembly Request"] --> existing{"existingItem 是 Emaki 物品?"}
    existing -->|"是"| read["读取 baseSource / amount / activeLayers / snapshots"]
    existing -->|"否"| direct["使用请求中的 baseSource / amount"]
    read --> merge["合并层快照"]
    direct --> merge
    request --> remove["先移除 removedNamespaceIds"]
    remove --> merge
    merge --> order["按命名空间注册顺序排序"]
    order --> render["创建基础物品并渲染展示"]
    render --> persist["写回 assembly 数据与层快照"]
```

### 当前合并规则的实际含义

1. 如果 `existingItem` 已经是 Emaki 物品，装配器会先把旧物品里的基础源、数量、活跃层、层快照读出来。
2. 再把 `removedNamespaceIds` 中的层先删掉。
3. 再把请求里新的 `layerSnapshots` 覆盖或追加进去。
4. 最后按命名空间顺序重新排序并渲染。

这意味着：

- “改某一层”本质上是覆盖该命名空间的快照
- “删某一层”本质上是把该命名空间从合并结果里移除
- “刷新物品”本质上是从旧物品数据重建，而不是局部字符串替换

## 当前对外可用的主要装配入口

| 方法 | 作用 |
| ---- | ---- |
| `preview(request)` | 同步预览装配结果 |
| `previewAsync(request)` | 异步预览装配结果 |
| `rebuild(itemStack)` | 直接把已有 Emaki 物品重建一次 |
| `removeLayer(itemStack, namespaceId)` | 删除单层并重建 |
| `removeLayers(itemStack, namespaceIds)` | 删除多层并重建 |
| `give(player, request)` | 预览后直接发给玩家 |
| `giveAsync(player, request)` | 异步预览后发给玩家 |

### `preview` 与 `rebuild` 的区别

- `preview` 面向“基于请求生成一个新结果”
- `rebuild` 面向“把已有 Emaki 物品按当前存储状态重新渲染一次”

### `removeLayer` / `removeLayers` 的现实用途

这些方法是当前“清理某层状态”的标准做法，例如：

- 清理 `strengthen` 层
- 清理 `gem` 层
- 测试从锻造层回退后的展示

## 当前推荐的展示结构

结构化展示使用 `EmakiStructuredPresentation`，主要字段如下：

| 字段 | 作用 |
| ---- | ---- |
| `base_name_policy` | 基础名称策略 |
| `base_name_template` | 显式模板时的基础名称 |
| `name_contributions` | 名称贡献列表 |
| `lore_sections` | Lore 分区列表 |

### `base_name_policy`

当前支持三个枚举值：

| 值 | 含义 |
| ---- | ---- |
| `SOURCE_EFFECTIVE_NAME` | 使用基础物品当前有效名称 |
| `SOURCE_TRANSLATABLE` | 使用基础物品可翻译名称语义 |
| `EXPLICIT_TEMPLATE` | 直接使用 `base_name_template` |

实际代码中，如果你不给合法值，会回退到 `SOURCE_EFFECTIVE_NAME`。

### `name_contributions`

名称贡献由 `EmakiNameContribution` 表示，关键字段如下：

| 字段 | 作用 |
| ---- | ---- |
| `slot_id` | 唯一槽位 ID |
| `position` | `PREFIX` 或 `POSTFIX` |
| `order` | 同位置内的排序权重 |
| `content_template` | 实际显示模板 |
| `source_namespace` | 来源命名空间 |

#### 当前名称位置

当前只支持：

- `PREFIX`
- `POSTFIX`

没有中间插入位，也没有“按文本替换目标区域”的结构化语义。

### `lore_sections`

Lore 分区由 `EmakiLoreSectionContribution` 表示，关键字段如下：

| 字段 | 作用 |
| ---- | ---- |
| `section_id` | 分区唯一 ID |
| `order` | 排序权重 |
| `lines` | 分区中的 Lore 行 |
| `source_namespace` | 来源命名空间 |

## 当前渲染顺序到底怎么决定

`StructuredPresentationRenderer` 现在会做三层排序：

### 1. 先按命名空间顺序排序层

层会按 `EmakiNamespaceRegistry` 中注册的顺序排序，而不是按你写入快照的先后顺序。

### 2. 名称贡献再按位置与局部顺序排序

名称贡献排序规则是：

1. `PREFIX` 先于 `POSTFIX`
2. 再按 `order`
3. 再按命名空间顺序
4. 再按 `slot_id`

### 3. Lore 分区按 `order` 排序

Lore 分区排序规则是：

1. `order`
2. 命名空间顺序
3. `section_id`

这就是为什么建议你始终给：

- 名称贡献写稳定的 `slot_id`
- Lore 分区写稳定的 `section_id`
- 同时显式给 `order`

## 当前名称是如何被拼出来的

当前 `StructuredPresentationRenderer` 的名称生成逻辑是：

1. 先尝试寻找第一个 `EXPLICIT_TEMPLATE` 且带 `base_name_template` 的层
2. 若找到，则以该模板作为基础名
3. 若未找到，则回退到 `fallbackBaseName`
4. 再不行则回退到基础物品当前有效名称
5. 最后拼接 `PREFIX + baseName + POSTFIX`

### 这条规则带来的直接结论

- 只要有一层使用 `EXPLICIT_TEMPLATE`，它就可能决定基础名
- 其他层不应该再依赖旧式“全名替换”来和它抢基础名
- 多系统共用时，最好明确谁负责基础名，谁只负责前后缀与 Lore

## 模板变量当前如何替换

结构化展示里的模板变量来自聚合后的 `stats` 映射。渲染时会把数值按格式化后的字符串注入模板，例如：

- `{physical_attack}`
- `{fire_damage}`
- `{star}`

如果模板为空，或当前没有聚合数值，则会按原字符串保留。

## 一个当前推荐的结构化展示例子

```yaml
structured_presentation:
  base_name_policy: "EXPLICIT_TEMPLATE"
  base_name_template: "<gold>烈焰锻剑</gold>"
  name_contributions:
    - slot_id: "forge.quality.prefix"
      position: "PREFIX"
      order: 100
      content_template: "<color:#FFD700>[完美]</color>"
    - slot_id: "strengthen.badge"
      position: "POSTFIX"
      order: 200
      content_template: " [+{star}]"
  lore_sections:
    - section_id: "forge.result.summary"
      order: 100
      lines:
        - "<gray>锻造属性:</gray>"
    - section_id: "strengthen.header.primary"
      order: 200
      lines:
        - "<gradient:#F2C46D:#C9703D>强化等级 +{star}</gradient>"
```

这个例子说明的不是语法本身，而是职责分离：

- Forge 决定基础名和品质前缀
- Strengthen 只追加自己的星级徽记和强化头部
- 双方都不需要碰对方已经生成好的最终文本

## 常见误区

### 误区 1：回滚 = 删除几行 Lore

当前不是。

### 误区 2：多个系统都可以随意改最终名称

当前不推荐。应该通过层与贡献项协作。

### 误区 3：`structured_presentation` 只是“更高级的 Lore 模板”

它不只是模板，而是当前分层回退的展示基础。

## 下一步

- [EmakiForge-Recipes](./EmakiForge-Recipes.md)
- [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)
- [EmakiGem-Gem-System](./EmakiGem-Gem-System.md)
- [EmakiGem-Upgrade-System](./EmakiGem-Upgrade-System.md)
