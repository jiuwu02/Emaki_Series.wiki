# 伤害类型

本文档介绍伤害类型系统的配置与使用。

## 伤害类型文件位置

伤害类型定义文件位于 `plugins/EmakiAttribute/damage_types/` 目录下。

```
damage_types/
├── physical.yml
├── projectile.yml
├── spell.yml
└── skill.yml
```

## 伤害类型结构

### 完整示例

```yaml
id: physical
display_name: "物理伤害"
aliases: [physical_damage, phys]
allowed_events:
  - ENTITY_ATTACK
  - ENTITY_SWEEP_ATTACK
hard_lock: true

stages:
  - id: attack
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [physical_attack]
    percent_attributes: [physical_damage_bonus]
    
  - id: crit
    kind: CUSTOM
    source: ATTACKER
    chance_attributes: [physical_crit_rate]
    multiplier_attributes: [physical_crit_damage]
    expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"
    
  - id: defense
    kind: CUSTOM
    source: TARGET
    flat_attributes: [physical_defense]
    expression: "max(0, {input} - {flat})"

recovery:
  source: ATTACKER
  resistance_source: TARGET
  flat_attributes: [percentage_lifesteal]
  percent_attributes: [lifesteal]
  resistance_attributes: [lifesteal_resistance]

attacker_message: "<gray>[<gold>{damage_type}</gold>]</gray> <green>你对 <white>{target}</white> 造成了 <yellow>{final_damage}</yellow> 点伤害</green>{critical_suffix}"
target_message: "<gray>[<gold>{damage_type}</gold>]</gray> <red>{attacker}</red> 对你造成了 <yellow>{final_damage}</yellow> 点伤害{critical_suffix}"

description: "Physical damage resolved entirely through Emaki attributes."
```

## 配置项详解

### 基础配置

#### id

| 属性 | 值                   |
| ---- | -------------------- |
| 类型 | String               |
| 必需 | 是                   |
| 说明 | 伤害类型的唯一标识符 |

---

#### display_name

| 属性 | 值                 |
| ---- | ------------------ |
| 类型 | String             |
| 必需 | 是                 |
| 说明 | 伤害类型的显示名称 |

---

#### aliases

| 属性 | 值                 |
| ---- | ------------------ |
| 类型 | List               |
| 必需 | 否                 |
| 说明 | 伤害类型的别名列表 |

用于API调用时的灵活匹配。

---

#### allowed_events

| 属性 | 值                       |
| ---- | ------------------------ |
| 类型 | List                     |
| 必需 | 否                       |
| 说明 | 触发此伤害类型的原版事件 |

**支持的事件**：

| 事件                  | 说明       |
| --------------------- | ---------- |
| `ENTITY_ATTACK`       | 近战攻击   |
| `ENTITY_SWEEP_ATTACK` | 横扫攻击   |
| `PROJECTILE_HIT`      | 投掷物命中 |

---

#### hard_lock

| 属性   | 值                     |
| ------ | ---------------------- |
| 类型   | Boolean                |
| 默认值 | true                   |
| 说明   | 是否强制使用此伤害类型 |

设为 `true` 时，完全接管伤害计算，忽略原版伤害值。

### 伤害阶段 (stages)

伤害阶段定义了伤害计算的流程。每个阶段按顺序执行。

#### 阶段类型 (kind)

| 类型           | 说明                |
| -------------- | ------------------- |
| `FLAT_PERCENT` | 固定值 + 百分比加成 |
| `CUSTOM`       | 自定义表达式计算    |

#### 阶段来源 (source)

| 来源       | 说明             |
| ---------- | ---------------- |
| `ATTACKER` | 从攻击者获取属性 |
| `TARGET`   | 从目标获取属性   |

#### FLAT_PERCENT 阶段

```yaml
- id: attack
  kind: FLAT_PERCENT
  source: ATTACKER
  mode: ADD
  flat_attributes: [physical_attack]
  percent_attributes: [physical_damage_bonus]
```

**参数说明**：

| 参数                 | 说明                                         |
| -------------------- | -------------------------------------------- |
| `mode`               | 计算模式：`ADD`（加法）或 `MULTIPLY`（乘法） |
| `flat_attributes`    | 固定值属性列表                               |
| `percent_attributes` | 百分比属性列表                               |

**计算公式**：
```
结果 = 基础值 + sum(flat属性) * (1 + sum(percent属性) / 100)
```

#### CUSTOM 阶段

```yaml
- id: crit
  kind: CUSTOM
  source: ATTACKER
  chance_attributes: [physical_crit_rate]
  multiplier_attributes: [physical_crit_damage]
  expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"
```

**参数说明**：

| 参数                    | 说明                     |
| ----------------------- | ------------------------ |
| `expression`            | 自定义计算表达式         |
| `chance_attributes`     | 几率属性列表（用于判定） |
| `multiplier_attributes` | 倍率属性列表             |

**表达式变量**：

| 变量           | 说明             |
| -------------- | ---------------- |
| `{input}`      | 上阶段的输出值   |
| `{flat}`       | flat属性总和     |
| `{percent}`    | percent属性总和  |
| `{chance}`     | chance属性值     |
| `{multiplier}` | multiplier属性值 |

### 恢复配置 (recovery)

定义生命偷取等恢复机制。

```yaml
recovery:
  source: ATTACKER
  resistance_source: TARGET
  flat_attributes: [percentage_lifesteal]
  percent_attributes: [lifesteal]
  resistance_attributes: [lifesteal_resistance]
```

**参数说明**：

| 参数                    | 说明           |
| ----------------------- | -------------- |
| `source`                | 恢复来源       |
| `resistance_source`     | 抗性来源       |
| `flat_attributes`       | 固定恢复属性   |
| `percent_attributes`    | 百分比恢复属性 |
| `resistance_attributes` | 抗性属性       |

### 消息配置

```yaml
attacker_message: "<green>你对 {target} 造成了 {final_damage} 点伤害</green>"
target_message: "<red>{attacker} 对你造成了 {final_damage} 点伤害</red>"
```

**占位符**：

| 占位符              | 说明         |
| ------------------- | ------------ |
| `{damage_type}`     | 伤害类型名称 |
| `{attacker}`        | 攻击者名称   |
| `{target}`          | 目标名称     |
| `{final_damage}`    | 最终伤害     |
| `{base_damage}`     | 基础伤害     |
| `{critical_suffix}` | 暴击后缀     |

## 内置伤害类型

### physical（物理伤害）

```yaml
id: physical
display_name: "物理伤害"
allowed_events:
  - ENTITY_ATTACK
  - ENTITY_SWEEP_ATTACK
```

处理近战攻击伤害。

### projectile（远程伤害）

```yaml
id: projectile
display_name: "远程伤害"
allowed_events:
  - PROJECTILE_HIT
```

处理弓箭、三叉戟等远程攻击伤害。

### spell（法术伤害）

```yaml
id: spell
display_name: "法术伤害"
```

处理法术类伤害，通常由插件API触发。

### skill（技能伤害）

```yaml
id: skill
display_name: "技能伤害"
```

处理技能类伤害。

## 创建自定义伤害类型

### 步骤1：创建文件

在 `damage_types/` 目录下创建新的YAML文件，如 `fire.yml`。

### 步骤2：编写配置

```yaml
id: fire
display_name: "火焰伤害"
aliases: [fire_damage, flame]
hard_lock: true

stages:
  - id: attack
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [fire_attack]
    percent_attributes: [fire_damage_bonus]
    
  - id: defense
    kind: CUSTOM
    source: TARGET
    flat_attributes: [fire_resistance]
    expression: "max(0, {input} * (1 - {flat} / 100))"

attacker_message: "<gold>你的火焰攻击对 {target} 造成了 {final_damage} 点伤害</gold>"
target_message: "<red>{attacker} 的火焰攻击对你造成了 {final_damage} 点伤害</red>"
```

### 步骤3：创建关联属性

在 `attributes/` 目录下创建关联的属性定义。

### 步骤4：重启服务器

伤害类型配置需要重启服务器才能生效。

## 伤害计算流程

```
┌─────────────────────────────────────────────────────────────┐
│                      伤害计算流程                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 确定伤害类型                                            │
│     └─ 根据事件类型或API调用确定                             │
│                                                             │
│  2. 收集属性快照                                            │
│     ├─ 攻击者属性                                           │
│     └─ 目标属性                                             │
│                                                             │
│  3. 执行伤害阶段                                            │
│     ├─ Stage 1: attack (基础伤害)                           │
│     ├─ Stage 2: crit (暴击判定)                             │
│     └─ Stage 3: defense (防御减免)                          │
│                                                             │
│  4. 计算恢复                                                │
│     └─ 生命偷取等                                           │
│                                                             │
│  5. 应用伤害                                                │
│     ├─ 触发 EmakiAttributeDamageEvent                       │
│     └─ 造成最终伤害                                         │
│                                                             │
│  6. 发送消息                                                │
│     ├─ 攻击者消息                                           │
│     └─ 目标消息                                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 最佳实践

### 1. 合理设计阶段顺序

```yaml
stages:
  - id: base       # 基础伤害
  - id: bonus      # 伤害加成
  - id: crit       # 暴击判定
  - id: defense    # 防御减免
  - id: final      # 最终处理
```

### 2. 使用表达式实现复杂逻辑

```yaml
- id: armor_penetration
  kind: CUSTOM
  source: ATTACKER
  flat_attributes: [physical_armor_penetration]
  expression: "max(0, {input} - max(0, {defense} - {flat}))"
```

### 3. 配置清晰的消息

```yaml
attacker_message: |
  <gray>━━━━━━━━━━━━━━━━━━━━</gray>
  <green>攻击命中!</green>
  <yellow>伤害: {final_damage}</yellow>
  <gray>━━━━━━━━━━━━━━━━━━━━</gray>
```

## 下一步

- [属性定义](EmakiAttribute-Attribute-Definition) - 学习创建自定义属性
- [API参考](EmakiAttribute-API-Reference) - 开发者集成指南
