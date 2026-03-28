# Emaki Attribute - 属性系统

## 概述

属性系统是 Emaki Attribute 的核心模块，负责属性定义、词条解析、属性收集与缓存管理。该系统支持从物品描述（Lore）自动解析属性值，并提供灵活的属性贡献机制供第三方插件扩展。

***

## 快速上手

### 创建第一个属性

在 `plugins/Emaki_Attribute/attributes/` 目录下创建 `my_attribute.yml`：

```yaml
id: my_attack
display_name: "自定义攻击"
value_kind: FLAT
target_type: DAMAGE
target_id: my_damage
default_value: 0.0
min_value: 0.0
max_value: 10000.0
lore_format_id: default_flat
lore_patterns:
  - '^自定义攻击\s*([+-]?\d+(?:\.\d+)?)$'
```

重载插件后，该属性即可在物品Lore中使用。

***

## 核心概念

### 属性定义要素

属性定义描述了一个属性的所有元信息：

| 要素              | 说明                                   |
| ----------------- | -------------------------------------- |
| 基础信息          | ID、显示名称、别名、描述               |
| 值类型            | 固定值、百分比、几率、回复量等         |
| 目标类型          | 伤害计算、资源系统、技能系统、通用     |
| 数值约束          | 默认值、最小值、最大值、是否允许负值   |
| 词条配置          | 格式ID、匹配正则、优先级               |
| 战斗力权重        | 用于计算属性战斗力评分                 |

### 属性值类型

| 类型        | 说明         | 示例            |
| ----------- | ------------ | --------------- |
| `FLAT`      | 固定数值     | 物理攻击 +50    |
| `PERCENT`   | 百分比加成   | 物理伤害 +15%   |
| `CHANCE`    | 几率值       | 暴击率 10%      |
| `REGEN`     | 每秒回复量   | 生命回复 +5/秒  |
| `RESOURCE`  | 资源上限     | 生命值 +100     |
| `SKILL`     | 技能相关     | 技能冷却缩减    |
| `DERIVED`   | 派生属性     | 由其他属性计算  |

### 属性目标类型

| 类型        | 说明     | 示例               |
| ----------- | -------- | ------------------ |
| `DAMAGE`    | 伤害计算 | 物理攻击、暴击率   |
| `RESOURCE`  | 资源系统 | 生命值、法力值上限 |
| `SKILL`     | 技能系统 | 技能伤害加成       |
| `GENERIC`   | 通用属性 | 无特定目标         |

***

## 配置详解

### 属性配置项

| 配置项            | 类型     | 必填 | 说明                                   |
| ----------------- | -------- | ---- | -------------------------------------- |
| `id`              | String   | 是   | 属性唯一标识，自动转为小写下划线格式   |
| `display_name`    | String   | 否   | 显示名称，默认使用id                   |
| `aliases`         | List     | 否   | 别名列表，用于匹配                     |
| `value_kind`      | Enum     | 否   | 值类型，默认FLAT                       |
| `target_type`     | Enum     | 否   | 目标类型，默认GENERIC                  |
| `target_id`       | String   | 否   | 目标ID，用于关联伤害类型或资源         |
| `default_value`   | double   | 否   | 默认值，默认0.0                        |
| `min_value`       | Double   | 否   | 最小值限制                             |
| `max_value`       | Double   | 否   | 最大值限制                             |
| `allow_negative`  | boolean  | 否   | 是否允许负值，默认false                |
| `priority`        | int      | 否   | 优先级，用于排序                       |
| `lore_format_id`  | String   | 否   | 词条格式ID                             |
| `lore_patterns`   | List     | 否   | 词条匹配正则表达式列表                 |
| `description`     | String   | 否   | 属性描述                               |
| `attribute_power` | double   | 否   | 属性战斗力权重，默认1.0                |

***

## 词条解析

### 解析流程

```
物品 Lore
    │
    ▼
标准化处理（去颜色、去空格）
    │
    ▼
正则匹配属性
    │
    ▼
解析数值
    │
    ▼
数值约束（clamp）
    │
    ▼
生成属性快照
```

### 词条格式定义

在 `lore_formats/` 目录下定义词条显示格式：

```yaml
id: default_flat
format: "{name} {sign}{value}"
precision: 2
```

| 占位符    | 说明                 |
| --------- | -------------------- |
| `{name}`  | 属性显示名称         |
| `{sign}`  | 正负号（+/-）        |
| `{value}` | 数值                 |
| `{id}`    | 属性ID               |
| `{unit}`  | 单位（百分比属性为%）|

### 正则匹配示例

```yaml
lore_patterns:
  - '^物理伤害\s*([+-]?\d+(?:\.\d+)?)$'  # 物理伤害 +50
  - '^攻击力\s*([+-]?\d+(?:\.\d+)?)$'     # 攻击力 +30
  - '^ATK\s*([+-]?\d+(?:\.\d+)?)$'        # ATK +25
```

### 解析示例

物品Lore：

```
物理伤害 +50
暴击率 +10%
生命值 +100
```

解析结果：

| 属性ID               | 数值  |
| -------------------- | ----- |
| `physical_attack`    | 50.0  |
| `physical_crit_rate` | 10.0  |
| `health`             | 100.0 |

***

## 属性快照

### 快照结构

属性快照包含以下信息：

| 字段             | 说明               |
| ---------------- | ------------------ |
| 版本号           | 快照格式版本       |
| 来源签名         | 用于检测变更       |
| 属性值映射       | 所有属性值         |
| 时间戳           | 快照创建时间       |

### 快照收集来源

属性服务从多个来源收集属性值：

```
AttributeSnapshot
    │
    ├── 默认属性值（DefaultProfile）
    │
    ├── 主手武器（Main Hand）
    │
    ├── 副手物品（Off Hand）
    │
    ├── 头盔（Helmet）
    │
    ├── 胸甲（Chestplate）
    │
    ├── 护腿（Leggings）
    │
    ├── 靴子（Boots）
    │
    └── 贡献提供者（Contribution Providers）
```

***

## 属性缓存

### 物品缓存

解析后的物品属性快照会缓存到物品的PDC中：

| 项目     | 说明                       |
| -------- | -------------------------- |
| 分区     | `item`                     |
| 键       | `snapshot`、`source_signature`、`schema_version` |
| 失效条件 | 物品Lore变更（签名不匹配） |

### 战斗快照缓存

玩家战斗属性快照缓存到玩家的PDC中：

| 项目     | 说明                       |
| -------- | -------------------------- |
| 分区     | `combat`                   |
| 键       | `snapshot`、`source_signature` |
| 失效条件 | 装备变更、贡献提供者变更   |

***

## 配置示例

### 物理攻击属性

```yaml
id: physical_attack
display_name: "物理伤害"
aliases: [atk, attack, physical_atk]
value_kind: FLAT
target_type: DAMAGE
target_id: physical
default_value: 0.0
min_value: -999999.0
max_value: 999999.0
allow_negative: true
priority: 100
lore_format_id: default_flat
lore_patterns:
  - '^物理伤害\s*([+-]?\d+(?:\.\d+)?)$'
attribute_power: 1.0
description: "Adds flat physical damage."
```

### 生命值属性

```yaml
id: health
display_name: "生命值"
aliases: [hp, max_health]
value_kind: RESOURCE
target_type: RESOURCE
target_id: health
default_value: 0.0
min_value: 0.0
max_value: 1000000.0
allow_negative: false
priority: 100
lore_format_id: default_resource
lore_patterns:
  - '^生命值\s*([+-]?\d+(?:\.\d+)?)$'
attribute_power: 1.0
description: "Adds maximum health."
```

### 暴击率属性

```yaml
id: physical_crit_rate
display_name: "物理暴击率"
aliases: [crit_rate, crit]
value_kind: CHANCE
target_type: DAMAGE
target_id: physical
default_value: 0.0
min_value: 0.0
max_value: 100.0
allow_negative: false
priority: 100
lore_format_id: default_percent
lore_patterns:
  - '^物理暴击率\s*([+-]?\d+(?:\.\d+)?)%?$'
attribute_power: 1.5
description: "Physical critical hit chance."
```

### 生命回复属性

```yaml
id: health_regen
display_name: "生命回复"
aliases: [hp_regen]
value_kind: REGEN
target_type: RESOURCE
target_id: health
default_value: 0.0
min_value: 0.0
max_value: 1000.0
allow_negative: false
priority: 100
lore_format_id: default_regen
lore_patterns:
  - '^生命回复\s*([+-]?\d+(?:\.\d+)?)$'
attribute_power: 0.8
description: "Health regeneration per second."
```

***

## 内置属性列表

### 伤害类属性

| ID                          | 显示名称     | 值类型   | 目标类型 | 目标ID      |
| --------------------------- | ------------ | -------- | -------- | ----------- |
| `physical_attack`           | 物理伤害     | FLAT     | DAMAGE   | physical    |
| `physical_defense`          | 物理防御     | FLAT     | DAMAGE   | physical    |
| `physical_damage_bonus`     | 物理伤害加成 | PERCENT  | DAMAGE   | physical    |
| `physical_crit_rate`        | 物理暴击率   | CHANCE   | DAMAGE   | physical    |
| `physical_crit_damage`      | 物理暴击伤害 | PERCENT  | DAMAGE   | physical    |
| `physical_armor_penetration`| 物理穿透     | FLAT     | DAMAGE   | physical    |
| `projectile_attack`         | 远程伤害     | FLAT     | DAMAGE   | projectile  |
| `projectile_defense`        | 远程防御     | FLAT     | DAMAGE   | projectile  |
| `projectile_damage_bonus`   | 远程伤害加成 | PERCENT  | DAMAGE   | projectile  |
| `projectile_crit_rate`      | 远程暴击率   | CHANCE   | DAMAGE   | projectile  |
| `projectile_crit_damage`    | 远程暴击伤害 | PERCENT  | DAMAGE   | projectile  |
| `projectile_penetration`    | 远程穿透     | FLAT     | DAMAGE   | projectile  |
| `spell_attack`              | 法术伤害     | FLAT     | DAMAGE   | spell       |
| `spell_defense`             | 法术防御     | FLAT     | DAMAGE   | spell       |
| `spell_damage_bonus`        | 法术伤害加成 | PERCENT  | DAMAGE   | spell       |
| `spell_crit_rate`           | 法术暴击率   | CHANCE   | DAMAGE   | spell       |
| `spell_crit_damage`         | 法术暴击伤害 | PERCENT  | DAMAGE   | spell       |
| `magic_penetration`         | 法术穿透     | FLAT     | DAMAGE   | spell       |
| `skill_damage_bonus`        | 技能伤害加成 | PERCENT  | SKILL    | -           |
| `skill_crit_rate`           | 技能暴击率   | CHANCE   | SKILL    | -           |
| `skill_crit_damage`         | 技能暴击伤害 | PERCENT  | SKILL    | -           |
| `skill_cdr`                 | 技能冷却缩减 | PERCENT  | SKILL    | -           |
| `real_damage`               | 真实伤害     | FLAT     | DAMAGE   | real        |

### 资源类属性

| ID             | 显示名称 | 值类型    | 目标类型   | 目标ID |
| -------------- | -------- | --------- | ---------- | ------ |
| `health`       | 生命值   | RESOURCE  | RESOURCE   | health |
| `mana`         | 法力值   | RESOURCE  | RESOURCE   | mana   |
| `health_regen` | 生命回复 | REGEN     | RESOURCE   | health |
| `mana_regen`   | 法力回复 | REGEN     | RESOURCE   | mana   |

### 通用类属性

| ID                       | 显示名称     | 值类型  | 目标类型 |
| ------------------------ | ------------ | ------- | -------- |
| `movement_speed`         | 移动速度     | PERCENT | GENERIC  |
| `attack_speed`           | 攻击速度     | PERCENT | GENERIC  |
| `dodge_chance`           | 闪避几率     | CHANCE  | GENERIC  |
| `lifesteal`              | 吸血         | PERCENT | GENERIC  |
| `percentage_lifesteal`   | 百分比吸血   | FLAT    | GENERIC  |
| `lifesteal_resistance`   | 吸血抗性     | PERCENT | GENERIC  |
| `attribute_power`        | 属性强度     | PERCENT | GENERIC  |

***

## 自定义属性示例

### 创建火焰伤害属性

在 `attributes/fire_damage.yml` 中：

```yaml
id: fire_damage
display_name: "火焰伤害"
aliases: [fire_atk, flame_damage]
value_kind: FLAT
target_type: DAMAGE
target_id: fire
default_value: 0.0
min_value: 0.0
max_value: 10000.0
allow_negative: false
priority: 100
lore_format_id: default_flat
lore_patterns:
  - '^火焰伤害\s*([+-]?\d+(?:\.\d+)?)$'
  - '^Fire DMG\s*([+-]?\d+(?:\.\d+)?)$'
description: "Adds fire damage to attacks."
```

### 创建对应伤害类型

在 `damage_types/fire.yml` 中：

```yaml
id: fire
display_name: "火焰伤害"
aliases: [flame, burn]
hard_lock: false
stages:
  - id: attack
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [fire_damage]
attacker_message: "<red>你对 {target} 造成了 {final_damage} 点火焰伤害</red>"
target_message: "<red>{attacker} 对你造成了 {final_damage} 点火焰伤害</red>"
description: "Fire damage type."
```

***

## 属性贡献系统

属性贡献系统允许第三方插件向玩家提供额外的属性值。详见 [API接口文档](Emaki_Attribute-API接口文档)。

### 贡献来源示例

| 来源           | 说明                       |
| -------------- | -------------------------- |
| 职业系统       | 根据玩家职业提供加成       |
| 技能系统       | 根据已学习技能提供加成     |
| 成就系统       | 根据已解锁成就提供加成     |
| 公会系统       | 根据公会等级提供加成       |
| VIP系统        | 根据VIP等级提供加成        |

***

## 调试命令

### 预览物品词条

```
/emakiattribute preview hand
```

输出示例：

```
[Emaki_Attribute] 物品: DIAMOND_SWORD
[Emaki_Attribute] 名称: 烈焰之剑
[Emaki_Attribute] 签名: abc123...
[Emaki_Attribute] 值: {physical_attack=50.0, physical_crit_rate=10.0}
```

### 导出玩家快照

```
/emakiattribute dump Steve
```

输出示例：

```
[Emaki_Attribute] 玩家: Steve
[Emaki_Attribute] 快照: def456...
[Emaki_Attribute] 属性: {physical_attack=150.0, physical_defense=80.0, ...}
[Emaki_Attribute] health => default=20.0, bonus=180.0, currentMax=200.0, current=200.0
[Emaki_Attribute] mana => default=100.0, bonus=50.0, currentMax=150.0, current=150.0
```

***

## 故障排查

### 物品词条不生效

**可能原因：**
1. 正则表达式匹配失败
2. 属性ID拼写错误
3. Lore格式不符合要求

**解决方案：**
1. 使用调试命令检查解析结果
2. 确认属性ID与配置一致
3. 检查Lore是否包含颜色代码

### 属性值被限制

**可能原因：**
1. 超过`max_value`限制
2. 低于`min_value`限制
3. `allow_negative`为false

**解决方案：**
1. 调整属性的数值范围配置
2. 检查是否需要允许负值

***

## 相关链接

- [伤害系统](Emaki_Attribute-伤害系统)
- [属性平衡](Emaki_Attribute-属性平衡)
- [资源系统](Emaki_Attribute-资源系统)
- [API接口文档](Emaki_Attribute-API接口文档)
