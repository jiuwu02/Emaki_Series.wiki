# EmakiForge Materials and Blueprints

本页讲 Forge 的两类输入资源：蓝图和材料。

## 蓝图的职责

蓝图主要解决“这份锻造是否有资格开始”的问题。

### 当前蓝图结构

| 字段 | 说明 |
| --- | --- |
| `id` | 蓝图 ID |
| `display_name` | 名称 |
| `description` | Lore |
| `item` | 物品来源 |
| `tags` | 标签 |
| `forge_capacity` | 图纸提供或声明的容量 |

### 当前选择方式

蓝图当前支持按以下方式被配方匹配：

- 按 `id`
- 按 `tag`

## 材料的职责

材料不仅决定能不能锻造，还决定成品会发生什么变化。

## 当前材料结构

| 字段 | 说明 |
| --- | --- |
| `id` / `display_name` | 材料标识和名称 |
| `description` | Lore |
| `item` | 物品来源 |
| `capacity_cost` | 容量消耗 |
| `priority` | 应用顺序优先级 |
| `effects` | 材料效果集合 |

## 当前支持的材料效果类型

### `stat_contribution`

给成品增加数值贡献。

### `name_modify`

修改成品名称。

### `lore_action`

向成品 Lore 插入或追加文本。

### `quality_modify`

干预品质结果，当前支持强制或最低品质模式。

### 容量增益类

`forge_capacity_bonus`、`capacity_bonus`、`capacity_expand`、`forge_capacity` 都会被识别为容量扩展类效果。

## 容量行为

材料既可能消耗容量，也可能扩展容量：

- 普通材料通常消耗容量
- 容量核心类材料可以扩展容量
- 扩展容量的材料其有效容量消耗会被处理为 `0`

## 当前示例材料展示了什么

`flame_crystal` 示例展示了：

- 固定数值贡献
- 名称后缀修改
- Lore 插入

这基本覆盖了最典型的“材料影响结果物品”的写法。

## 设计建议

- 蓝图优先承担资格验证职责
- 材料优先承担结果塑形职责
- 如果一种资源既要做资格门槛又要做结果塑形，优先拆成“蓝图 + 材料”两类对象
