# Emaki Attribute - MythicMobs 集成

## 概述

Emaki Attribute 提供了与 MythicMobs 的深度集成，允许在 MythicMobs 技能中使用属性系统进行伤害计算和条件判断。本文档详细介绍集成的技能机制和条件。

***

## 前置要求

- MythicMobs 5.0+
- Emaki Attribute 1.1.0+
- Emaki CoreLib 1.4.0+

***

## 技能机制

### emaki_damage

基于 Emaki Attribute 属性系统造成伤害。

**别名**：
- `emakiattribute_damage`
- `attribute_damage`

**语法**：

```yaml
Skills:
  - emaki_damage{damage=100;damage_type=physical} @target
  - emakiattribute_damage{base=50;type=spell} @trigger
  - attribute_damage{damage=<power>;damage_type=skill} @EntitiesInRadius{r=5}
```

---

### 参数说明

| 参数          | 别名   | 类型   | 默认值       | 说明       |
| ------------- | ------ | ------ | ------------ | ---------- |
| `damage`      | `base` | Double | 技能威力     | 基础伤害值 |
| `damage_type` | `type` | String | 默认伤害类型 | 伤害类型ID |

---

### 使用示例

#### 基础用法

```yaml
Skills:
  - emaki_damage{damage=100} @target
```

造成 100 点基础伤害，使用默认伤害类型计算。

---

#### 指定伤害类型

```yaml
Skills:
  - emaki_damage{damage=80;damage_type=spell} @target
```

造成 80 点法术伤害，使用 `spell` 伤害类型的计算流程。

---

#### 使用技能威力

```yaml
Skills:
  - emaki_damage{damage=<power>} @target
```

使用技能威力作为基础伤害值。

---

#### 范围伤害

```yaml
Skills:
  - emaki_damage{damage=50;damage_type=skill} @EntitiesInRadius{r=5;target=players}
```

对半径 5 格内的玩家造成 50 点技能伤害。

---

#### 连击技能

```yaml
ComboStrike:
  Cooldown: 10
  Skills:
    - effect:particles{particle=sweep_attack;amount=10} @target
    - emaki_damage{damage=30;damage_type=physical} @target
    - delay 5
    - effect:particles{particle=sweep_attack;amount=10} @target
    - emaki_damage{damage=40;damage_type=physical} @target
    - delay 5
    - effect:particles{particle=sweep_attack;amount=10} @target
    - emaki_damage{damage=60;damage_type=physical} @target
```

三连击技能，每次伤害递增。

---

### 上下文信息

技能执行时会自动传递以下上下文：

| 键名             | 说明        |
| ---------------- | ----------- |
| `mythic_skill`   | 技能名称    |
| `mythic_power`   | 技能威力    |
| `mythic_trigger` | 触发者 UUID |
| `mythic_cause`   | 触发原因    |
| `damage_type`    | 伤害类型    |

可在伤害阶段表达式中使用这些上下文值。

这些参数会被收敛到 `DamageContextVariables` 中，并统一规范化为小写下划线键名。

***

## 条件

### emaki_attribute

检查实体的属性值或资源状态。

**别名**：
- `emakiattribute_attribute`
- `attribute_value`
- `attribute_resource`

**语法**：

```yaml
Conditions:
  - emaki_attribute{attribute=physical_attack;value=50} true
  - attribute_value{id=health;operator=>=;value=100} true
  - attribute_resource{resource=mana;field=current_value;operator=>=;value=20} true
```

---

### 参数说明

| 参数        | 别名      | 类型   | 默认值  | 说明                    |
| ----------- | --------- | ------ | ------- | ----------------------- |
| `attribute` | `id`      | String | -       | 属性ID                  |
| `resource`  | -         | String | -       | 资源ID（玩家专用）      |
| `field`     | -         | String | `value` | 资源字段（见下表）      |
| `operator`  | `compare` | String | `>=`    | 比较运算符              |
| `value`     | `min`     | Double | 0       | 比较值                  |
| `value_2`   | `max`     | Double | value   | 第二比较值（between用） |

---

### 资源字段

| 字段名                                | 说明                |
| ------------------------------------- | ------------------- |
| `current_value` / `current` / `value` | 当前值              |
| `current_max` / `max`                 | 当前上限            |
| `default_max` / `default`             | 基础上限            |
| `bonus_max` / `bonus`                 | 加成上限            |
| `percent`                             | 当前百分比（0-100） |

---

### 比较运算符

| 运算符    | 别名       | 说明     |
| --------- | ---------- | -------- |
| `>`       | `gt`       | 大于     |
| `>=`      | `gte`      | 大于等于 |
| `<`       | `lt`       | 小于     |
| `<=`      | `lte`      | 小于等于 |
| `!=`      | `<>`, `ne` | 不等于   |
| `between` | -          | 在范围内 |

---

### 使用示例

#### 检查属性值

```yaml
Conditions:
  - emaki_attribute{attribute=physical_attack;value=100} true
```

检查物理攻击力是否 >= 100。

---

#### 检查生命值

```yaml
Conditions:
  - attribute_resource{resource=health;field=current_value;operator=>=;value=50} true
```

检查当前生命值是否 >= 50。

---

#### 检查法力值百分比

```yaml
Conditions:
  - attribute_resource{resource=mana;field=percent;operator=>=;value=30} true
```

检查法力值是否 >= 30%。

---

#### 范围判断

```yaml
Conditions:
  - emaki_attribute{attribute=physical_defense;operator=between;value=50;value_2=100} true
```

检查物理防御是否在 50-100 之间。

---

#### 完整技能示例

```yaml
PowerStrike:
  Cooldown: 5
  Conditions:
    - attribute_resource{resource=mana;field=current_value;operator=>=;value=20} true
  Skills:
    - attribute_resource{resource=mana;field=current_value;operator=-;value=20} @caster
    - effect:particles{particle=explosion_large;amount=5} @target
    - emaki_damage{damage=150;damage_type=skill} @target
  onCooldown:
    - message{msg="&c法力值不足！需要 20 点法力值"} @trigger
```

消耗 20 点法力值，造成 150 点技能伤害。

---

#### 怪物技能

```yaml
EliteZombie:
  Type: ZOMBIE
  Health: 500
  Damage: 0
  Skills:
    - skill:ZombieAttack @target ~onTimer:20
  Options:
    MovementSpeed: 0.3

ZombieAttack:
  Conditions:
    - lineofsight true
  Skills:
    - effect:particles{particle=crimson_spore;amount=10} @target
    - emaki_damage{damage=30;damage_type=physical} @target
```

精英僵尸每秒攻击一次目标。

---

#### 玩家职业检测

```yaml
WarriorSkill:
  Conditions:
    - emaki_attribute{attribute=physical_attack;operator=>=;value=200} true
  Skills:
    - emaki_damage{damage=300;damage_type=physical} @target
    - effect:particles{particle=sweep_attack;amount=20} @target
```

只有物理攻击力 >= 200 的玩家才能使用此技能。

***

## 高级用法

### 动态伤害类型

通过 PDC 或上下文动态设置伤害类型：

```yaml
Skills:
  - setvariable{var=damage_type;val="spell"} @caster
  - emaki_damage{damage=100;damage_type=<var.damage_type>} @target
```

---

### 条件分支

```yaml
AdaptiveAttack:
  Skills:
    - skill:PhysicalAttack{cond=emaki_attribute{attribute=physical_defense;operator=>;value=100}} @target
    - skill:MagicAttack{cond=!emaki_attribute{attribute=physical_defense;operator=>;value=100}} @target

PhysicalAttack:
  Skills:
    - emaki_damage{damage=80;damage_type=physical} @target

MagicAttack:
  Skills:
    - emaki_damage{damage=120;damage_type=spell} @target
```

根据目标物理防御选择攻击类型。

---

### 连击系统

```yaml
ComboSystem:
  Skills:
    - skill:ComboHit1 @target
    - delay 10
    - skill:ComboHit2 @target
    - delay 10
    - skill:ComboFinish @target

ComboHit1:
  Skills:
    - emaki_damage{damage=30} @target
    - effect:particles{particle=sweep_attack} @target

ComboHit2:
  Skills:
    - emaki_damage{damage=40} @target
    - effect:particles{particle=sweep_attack} @target

ComboFinish:
  Conditions:
    - emaki_attribute{attribute=physical_crit_rate;operator=>=;value=20} @caster
  Skills:
    - emaki_damage{damage=100;damage_type=physical} @target
    - effect:particles{particle=explosion_large} @target
```

三连击系统，最后一击需要暴击率 >= 20%。

***

## 注意事项

### 1. 攻击者快照

技能伤害会尝试获取攻击者的属性快照：
- 如果施法者是玩家，使用玩家的战斗快照
- 如果施法者是怪物，使用默认属性值

### 2. 目标快照

目标快照的获取：
- 玩家目标：使用完整的战斗快照
- 怪物目标：使用默认属性值

### 3. 伤害类型覆盖

可通过 PDC 预设伤害类型：

```java
// 在技能触发前设置
attributeService.setDamageTypeOverride(attacker, "skill");
```

### 4. 性能考虑

- 避免在短时间内对大量目标使用属性条件
- 缓存常用的属性检查结果
- 合理设置技能冷却

***

## 故障排查

### Q: 技能不造成伤害？

1. 检查伤害类型是否正确配置
2. 确认目标在伤害范围内
3. 启用调试模式查看日志

### Q: 条件判断不正确？

1. 检查属性ID和资源ID是否正确
2. 确认比较运算符和值
3. 使用 `/emakiattribute dump <player>` 查看属性值

### Q: 怪物伤害计算异常？

怪物使用默认属性值，可在 `global.yml` 中配置：

```yaml
default_attribute_values:
  physical_attack: 10.0
  physical_defense: 5.0
```

***

## 相关文档

- [属性系统](Emaki_Attribute-属性系统) - 属性定义与解析
- [伤害系统](Emaki_Attribute-伤害系统) - 伤害计算流程
- [API 接口文档](Emaki_Attribute-API接口文档) - 开发者接口
- [常见问题](Emaki_Attribute-常见问题) - 问题解答
