# EmakiAttribute Attribute System

本页讲的是“属性从哪里来、怎么定义、如何聚合”，不讲伤害阶段和 API。

## 属性系统由哪些输入构成

当前一份战斗快照通常来自以下几类输入：

- 默认组里的基础属性
- 装备 Lore 解析出来的属性
- 外部桥接带来的属性贡献
- 运行时同步出来的资源状态

## `attributes/` 目录负责什么

每个属性定义文件通常描述：

| 字段 | 说明 |
| --- | --- |
| `id` | 属性 ID |
| `display_name` | 显示名 |
| `value_kind` | 数值类型 |
| `target_type` / `target_id` | 作用对象 |
| `default_value` | 默认值 |
| `min_value` / `max_value` | 数值边界 |
| `allow_negative` | 是否允许负值 |
| `priority` | 排序优先级 |
| `lore_format_id` | 使用哪种 Lore 格式 |
| `attribute_power` | 战斗力权重 |
| `description` | 说明文本 |

## 当前默认属性覆盖范围

默认属性定义已经覆盖：

- 物理伤害、防御、暴击
- 投射物伤害、防御、暴击
- 法术伤害、防御、暴击
- 技能伤害、暴击、冷却缩减
- 生命、法力、回复、吸血、闪避
- 移速、攻击速度、交互范围、实体缩放

## `lore_formats/` 目录负责什么

Lore 格式用来描述一条属性在 Lore 中应该如何显示和如何被解析。它让属性定义不必每个都重复书写一套格式。

## `profiles/` 目录负责什么

默认组提供：

- 资源定义
- 基础属性默认值
- 初始化行为

当前默认 `global` 组里定义了生命和法力资源。

## `attribute_balance.yml` 负责什么

它不是伤害结算文件，而是属性的“说明与权重文件”。当前主要承担：

- 属性分组
- 属性摘要
- 战斗力权重

## 快照聚合的意义

属性系统不是直接从某一件装备读取数值，而是把多来源输入汇总成统一快照。这样做的好处是：

- 伤害结算阶段只消费快照
- Placeholder 和调试也能读取同一份结果
- 投射物和技能可以复制或继承快照

## 阅读建议

- 要看伤害阶段怎么消费这些属性： [EmakiAttribute Damage Engine](EmakiAttribute-Damage-Engine)
- 要看资源同步： [EmakiAttribute Resources](EmakiAttribute-Resources)
