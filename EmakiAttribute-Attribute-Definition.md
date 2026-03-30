# 属性定义

本文档介绍如何创建和配置自定义属性。

## 属性文件位置

属性定义文件位于 `plugins/EmakiAttribute/attributes/` 目录下，每个属性一个YAML文件。

```
attributes/
├── physical_attack.yml
├── physical_defense.yml
├── health.yml
└── ...
```

## 属性定义结构

### 完整示例

```yaml
id: physical_attack
display_name: "物理伤害"
value_kind: FLAT
target_type: DAMAGE
target_id: physical
default_value: 0.0
min_value: -999999.0
max_value: 999999.0
allow_negative: true
priority: 100
lore_format_id: default_flat
attribute_power: 1.0
description: "Adds flat physical damage."
```

### 配置项详解

#### id

| 属性 | 值               |
| ---- | ---------------- |
| 类型 | String           |
| 必需 | 是               |
| 说明 | 属性的唯一标识符 |

此ID用于在伤害类型配置和API中引用属性。

---

#### display_name

| 属性 | 值             |
| ---- | -------------- |
| 类型 | String         |
| 必需 | 是             |
| 说明 | 属性的显示名称 |

用于消息显示和GUI展示。

---

#### value_kind

| 属性 | 值         |
| ---- | ---------- |
| 类型 | Enum       |
| 必需 | 是         |
| 说明 | 属性值类型 |

**可选值**：

| 值         | 说明     | 示例           |
| ---------- | -------- | -------------- |
| `FLAT`     | 固定数值 | 物理攻击 +100  |
| `PERCENT`  | 百分比   | 伤害加成 +10%  |
| `RESOURCE` | 资源值   | 生命值 100/100 |
| `REGEN`    | 恢复值   | 每秒恢复 5 HP  |

---

#### target_type

| 属性 | 值           |
| ---- | ------------ |
| 类型 | Enum         |
| 必需 | 是           |
| 说明 | 属性目标类型 |

**可选值**：

| 值         | 说明         |
| ---------- | ------------ |
| `DAMAGE`   | 伤害相关属性 |
| `DEFENSE`  | 防御相关属性 |
| `RESOURCE` | 资源相关属性 |
| `UTILITY`  | 功能性属性   |

---

#### target_id

| 属性 | 值         |
| ---- | ---------- |
| 类型 | String     |
| 必需 | 否         |
| 说明 | 目标标识符 |

对于 `DAMAGE` 类型，指定关联的伤害类型ID。

---

#### default_value

| 属性   | 值         |
| ------ | ---------- |
| 类型   | Double     |
| 默认值 | 0.0        |
| 说明   | 默认属性值 |

---

#### min_value / max_value

| 属性   | 值                   |
| ------ | -------------------- |
| 类型   | Double               |
| 默认值 | -999999.0 / 999999.0 |
| 说明   | 属性值范围限制       |

---

#### allow_negative

| 属性   | 值           |
| ------ | ------------ |
| 类型   | Boolean      |
| 默认值 | true         |
| 说明   | 是否允许负值 |

---

#### priority

| 属性   | 值             |
| ------ | -------------- |
| 类型   | Int            |
| 默认值 | 100            |
| 说明   | 属性计算优先级 |

数值越大越先计算。

---

#### lore_format_id

| 属性 | 值         |
| ---- | ---------- |
| 类型 | String     |
| 必需 | 否         |
| 说明 | Lore格式ID |

指定用于解析物品Lore的格式定义。

---

#### attribute_power

| 属性   | 值           |
| ------ | ------------ |
| 类型   | Double       |
| 默认值 | 1.0          |
| 说明   | 属性效力系数 |

用于全局平衡调整。

---

#### description

| 属性 | 值       |
| ---- | -------- |
| 类型 | String   |
| 必需 | 否       |
| 说明 | 属性描述 |

## 属性类型示例

### 固定数值属性 (FLAT)

```yaml
id: physical_attack
display_name: "物理攻击"
value_kind: FLAT
target_type: DAMAGE
target_id: physical
default_value: 0.0
lore_format_id: default_flat
```

### 百分比属性 (PERCENT)

```yaml
id: physical_damage_bonus
display_name: "物理伤害加成"
value_kind: PERCENT
target_type: DAMAGE
target_id: physical
default_value: 0.0
lore_format_id: default_percent
```

### 资源属性 (RESOURCE)

```yaml
id: health
display_name: "生命值"
value_kind: RESOURCE
target_type: RESOURCE
default_value: 100.0
min_value: 0.0
max_value: 999999.0
lore_format_id: default_resource
```

### 恢复属性 (REGEN)

```yaml
id: health_regen
display_name: "生命恢复"
value_kind: REGEN
target_type: RESOURCE
target_id: health
default_value: 0.0
lore_format_id: default_regen
```

## 内置属性列表

### 攻击类属性

| ID                        | 显示名称     | 类型    |
| ------------------------- | ------------ | ------- |
| `physical_attack`         | 物理攻击     | FLAT    |
| `projectile_attack`       | 远程攻击     | FLAT    |
| `spell_attack`            | 法术攻击     | FLAT    |
| `physical_damage_bonus`   | 物理伤害加成 | PERCENT |
| `projectile_damage_bonus` | 远程伤害加成 | PERCENT |
| `skill_damage_bonus`      | 技能伤害加成 | PERCENT |
| `spell_damage_bonus`      | 法术伤害加成 | PERCENT |
| `real_damage`             | 真实伤害     | FLAT    |

### 防御类属性

| ID                   | 显示名称 | 类型 |
| -------------------- | -------- | ---- |
| `physical_defense`   | 物理防御 | FLAT |
| `projectile_defense` | 远程防御 | FLAT |
| `spell_defense`      | 法术防御 | FLAT |

### 暴击类属性

| ID                       | 显示名称     | 类型    |
| ------------------------ | ------------ | ------- |
| `physical_crit_rate`     | 物理暴击率   | PERCENT |
| `physical_crit_damage`   | 物理暴击伤害 | PERCENT |
| `physical_crit_evasion`  | 暴击闪避     | PERCENT |
| `projectile_crit_rate`   | 远程暴击率   | PERCENT |
| `projectile_crit_damage` | 远程暴击伤害 | PERCENT |
| `spell_crit_rate`        | 法术暴击率   | PERCENT |
| `spell_crit_damage`      | 法术暴击伤害 | PERCENT |

### 资源类属性

| ID             | 显示名称 | 类型     |
| -------------- | -------- | -------- |
| `health`       | 生命值   | RESOURCE |
| `mana`         | 法力值   | RESOURCE |
| `health_regen` | 生命恢复 | REGEN    |
| `mana_regen`   | 法力恢复 | REGEN    |

### 功能类属性

| ID                     | 显示名称       | 类型    |
| ---------------------- | -------------- | ------- |
| `lifesteal`            | 生命偷取       | PERCENT |
| `percentage_lifesteal` | 百分比生命偷取 | PERCENT |
| `lifesteal_resistance` | 生命偷取抗性   | PERCENT |
| `dodge_chance`         | 闪避几率       | PERCENT |
| `movement_speed`       | 移动速度       | PERCENT |
| `attack_speed`         | 攻击速度       | PERCENT |

## 创建自定义属性

### 步骤1：创建文件

在 `attributes/` 目录下创建新的YAML文件，如 `custom_attribute.yml`。

### 步骤2：编写配置

```yaml
id: fire_damage
display_name: "火焰伤害"
value_kind: FLAT
target_type: DAMAGE
target_id: fire
default_value: 0.0
min_value: 0.0
max_value: 10000.0
allow_negative: false
priority: 100
lore_format_id: default_flat
description: "Adds flat fire damage."
```

### 步骤3：创建关联的伤害类型

如果属性关联新的伤害类型，需要在 `damage_types/` 目录下创建对应的伤害类型定义。

### 步骤4：创建Lore格式（可选）

如果需要从物品Lore解析属性，创建对应的Lore格式：

```yaml
id: fire_damage_format
patterns:
  - regex: "火焰伤害: ([+-]?\\d+\\.?\\d*)"
    attribute: fire_damage
    group: 1
```

### 步骤5：重载或重启

使用 `/eattr reload` 重载配置，或重启服务器。

## 最佳实践

### 1. 合理命名

使用清晰、一致的命名规范：

```yaml
id: physical_attack        # 推荐
id: PhysicalAttack         # 不推荐
id: phys_atk               # 不推荐
```

### 2. 设置合理的范围

根据属性用途设置合理的值范围：

```yaml
min_value: 0.0
max_value: 1000.0
```

### 3. 使用优先级

对于相互影响的属性，设置合理的优先级：

```yaml
priority: 100  # 基础属性
priority: 200  # 加成属性（后计算）
```

## 下一步

- [伤害类型](EmakiAttribute-Damage-Types) - 了解伤害计算系统
- [API参考](EmakiAttribute-API-Reference) - 开发者集成指南
