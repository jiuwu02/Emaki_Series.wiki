# Emaki Attribute - 属性平衡

## 概述

属性平衡表用于定义每个属性在战斗数值体系中的语义、类别与默认权重。它的目标不是替代属性定义本身，而是给 `attribute_power`、默认数值调参、战斗力展示和后续平衡维护提供统一基线。

***

## 文件位置

- 默认文件：`defaults/attribute_balance.yml`
- 加载器：`AttributeBalanceRegistry`
- 语义模型：`AttributeSemanticDefinition`

***

## 文件结构

```yaml
schema_version: 1

attributes:
  physical_attack:
    group: offense.physical
    role: primary_damage
    summary: "直接提升物理伤害。"
    weight: 1.0

weights:
  physical_attack: 1.0
  physical_damage_bonus: 0.8
```

***

## 字段说明

### attributes

每个属性项可以包含以下语义字段：

| 字段 | 说明 |
| --- | --- |
| `group` | 所属分组，例如 `offense.physical`、`defense.spell` |
| `role` | 战斗角色，例如 `primary_damage`、`crit_rate`、`mitigation` |
| `summary` | 人类可读说明 |
| `weight` | 默认权重，供 `attribute_power` 计算使用 |

### weights

`weights` 是真正参与权重覆盖的值表：

- 如果这里写了值，就优先采用
- 如果没有写，就回退到 `attributes.<id>.weight`
- 再没有时，回退到属性定义里的 `attribute_power`

***

## 推荐分组

### offense

- `offense.physical`
- `offense.projectile`
- `offense.spell`
- `offense.skill`
- `offense.true`

### defense

- `defense.physical`
- `defense.projectile`
- `defense.spell`
- `defense.sustain`
- `defense.evasion`

### resource

- `resource.health`
- `resource.mana`

### mobility

- `mobility.speed`

### sustain

- `sustain.lifesteal`

### utility

- `utility.combat`
- `utility.visual`
- `utility.reach`

### meta

- `meta.balance`
- `meta.debug`

***

## 默认权重思路

一版比较适合 RPG 服务器的默认经验值大致是：

- `1.0`：核心输出或直接伤害类属性
- `0.7 ~ 0.9`：重要的二级输出、穿透、冷却、吸血
- `0.4 ~ 0.6`：防御、暴击、闪避、移速加成
- `0.0`：调试属性、纯派生属性、战斗力本体

这不是硬规则，但它能帮助 `attribute_power` 在不同属性之间保持一个较稳定的相对尺度。

***

## 调参建议

- 先确定“输出类属性”和“防御类属性”的量级，再调 `attribute_power`。
- 如果某个属性只是视觉或调试用途，权重建议设为 `0.0`。
- 如果一个属性会显著改变战斗节奏，例如 `attack_speed`、`movement_speed`、`skill_cdr`，权重不要太低。
- 如果后续新增属性，优先补到 `attribute_balance.yml`，不要只写进属性定义里。

***

## 相关页面

- [Emaki Attribute / 属性系统](Emaki_Attribute-属性系统)
- [Emaki Attribute / 伤害系统](Emaki_Attribute-伤害系统)
- [Emaki Attribute / 项目概述](Emaki_Attribute-项目概述)
