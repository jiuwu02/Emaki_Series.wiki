# Emaki Attribute - 伤害系统

## 概述

伤害系统是 Emaki Attribute 的核心计算模块，负责处理所有伤害相关的逻辑。该系统采用可配置的阶段化计算流程，并把"伤害类型"当作战斗协议层来使用，因此不仅支持数值计算，还支持吸血回复、战斗消息与原版伤害源接管。

***

## 快速上手

### 创建第一个伤害类型

在 `plugins/Emaki_Attribute/damage_types/` 目录下创建 `my_damage.yml`：

```yaml
id: my_damage
display_name: "自定义伤害"
hard_lock: true
stages:
  - id: attack
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [my_attack]
    percent_attributes: [my_damage_bonus]
  - id: defense
    kind: FLAT_PERCENT
    source: TARGET
    mode: SUBTRACT
    flat_attributes: [my_defense]
attacker_message: "<green>你对 {target} 造成了 {final_damage} 点伤害</green>"
target_message: "<red>{attacker} 对你造成了 {final_damage} 点伤害</red>"
```

重载插件后，该伤害类型即可生效。

***

## 核心概念

### 伤害类型

伤害类型定义了一类伤害的完整计算流程，包含以下核心要素：

| 要素                | 说明                                       |
| ------------------- | ------------------------------------------ |
| 基础信息            | ID、显示名称、别名、描述                   |
| 触发控制            | 允许的事件类型、是否硬锁定                 |
| 计算阶段            | 按顺序执行的伤害计算步骤                   |
| 回复机制            | 吸血、回复等效果                           |
| 战斗消息            | 攻击者和受击者看到的提示信息               |

### 伤害阶段

每个伤害类型包含多个阶段，按顺序执行。每个阶段负责一次数值转换：

| 阶段类型       | 说明             | 计算公式                              |
| -------------- | ---------------- | ------------------------------------- |
| `FLAT_PERCENT` | 固定值+百分比    | `(input ± flat) × (1 ± percent/100)`  |
| `CUSTOM`       | 自定义表达式计算 | 由 `expression` 字段指定              |

### 属性来源

| 来源       | 说明               |
| ---------- | ------------------ |
| `ATTACKER` | 从攻击者快照获取   |
| `TARGET`   | 从目标快照获取     |
| `CONTEXT`  | 从上下文变量获取   |

### 计算模式

| 模式       | 说明               | 公式                                 |
| ---------- | ------------------ | ------------------------------------ |
| `ADD`      | 加法（伤害增加）   | `(input + flat) × (1 + percent/100)` |
| `SUBTRACT` | 减法（伤害减免）   | `(input - flat) × (1 - percent/100)` |

***

## 伤害计算流程

### 流程图

```
DamageRequest (基础伤害)
    │
    ▼
┌─────────────────────────────┐
│ Stage 1: attack (攻击阶段)   │
│ source: ATTACKER            │
│ mode: ADD                   │
│ flat: physical_attack       │
│ percent: physical_damage_bonus │
└─────────────────────────────┘
    │
    ▼
┌─────────────────────────────┐
│ Stage 2: crit (暴击阶段)     │
│ kind: CUSTOM                │
│ chance: physical_crit_rate  │
│ multiplier: physical_crit_damage │
└─────────────────────────────┘
    │
    ▼
┌─────────────────────────────┐
│ Stage 3: defense (防御阶段)  │
│ source: TARGET              │
│ mode: SUBTRACT              │
│ flat: physical_defense      │
└─────────────────────────────┘
    │
    ▼
DamageResult (最终伤害)
```

### 计算示例

假设：
- 基础伤害：10
- 攻击者：physical_attack = 50, physical_damage_bonus = 20%, physical_crit_rate = 10%, physical_crit_damage = 150%
- 目标：physical_defense = 30
- 随机值：5（小于10%，触发暴击）

计算过程：

```
Stage 1 (attack):
  input = 10
  flat = 50
  percent = 20
  result = (10 + 50) × (1 + 20/100) = 60 × 1.2 = 72

Stage 2 (crit):
  input = 72
  chance = 10
  multiplier = 150
  roll = 5 (≤ 10, 暴击!)
  crit = 1
  result = 72 × (1 + 1 × (150/100)) = 72 × 2.5 = 180

Stage 3 (defense):
  input = 180
  flat = 30
  result = max(0, (180 - 30) × 1) = 150

最终伤害: 150 (暴击)
```

***

## 配置详解

### 伤害类型配置

| 配置项             | 类型     | 必填 | 说明                             |
| ------------------ | -------- | ---- | -------------------------------- |
| `id`               | String   | 是   | 伤害类型唯一标识                 |
| `display_name`     | String   | 否   | 显示名称，用于消息显示           |
| `aliases`          | List     | 否   | 别名列表，用于命令或API调用      |
| `allowed_events`   | Set      | 否   | 允许的触发事件，空表示全部允许   |
| `hard_lock`        | boolean  | 否   | 是否硬锁定（取消原版伤害计算）   |
| `stages`           | List     | 否   | 伤害阶段列表                     |
| `recovery`         | Object   | 否   | 吸血/回复定义                    |
| `description`      | String   | 否   | 描述文本                         |
| `attacker_message` | String   | 否   | 攻击者看到的战斗消息             |
| `target_message`   | String   | 否   | 受击者看到的战斗消息             |
| `message`          | String   | 否   | 通用消息模板（同时设置两者）     |

### 阶段配置

| 配置项                  | 类型   | 必填 | 说明                             |
| ----------------------- | ------ | ---- | --------------------------------- |
| `id`                    | String | 是   | 阶段标识                         |
| `kind`                  | Enum   | 否   | 阶段类型，默认 `FLAT_PERCENT`    |
| `source`                | Enum   | 否   | 属性来源，默认 `ATTACKER`        |
| `mode`                  | Enum   | 否   | 计算模式，默认 `ADD`             |
| `flat_attributes`       | List   | 否   | 固定值属性ID列表                 |
| `percent_attributes`    | List   | 否   | 百分比属性ID列表                 |
| `chance_attributes`     | List   | 否   | 几率属性ID列表（CUSTOM类型）     |
| `multiplier_attributes` | List   | 否   | 倍率属性ID列表（CUSTOM类型）     |
| `expression`            | String | 否   | 自定义表达式（CUSTOM类型）       |
| `min_result`            | Double | 否   | 结果最小值                       |
| `max_result`            | Double | 否   | 结果最大值                       |
| `min_chance`            | Double | 否   | 几率最小值（0-100）              |
| `max_chance`            | Double | 否   | 几率最大值（0-100）              |
| `min_multiplier`        | Double | 否   | 倍率最小值                       |
| `max_multiplier`        | Double | 否   | 倍率最大值                       |

### 回复配置

| 配置项                | 类型   | 必填 | 说明                       |
| --------------------- | ------ | ---- | -------------------------- |
| `source`              | Enum   | 否   | 回复属性来源，默认ATTACKER |
| `resistance_source`   | Enum   | 否   | 抗性属性来源，默认TARGET   |
| `flat_attributes`     | List   | 否   | 固定回复属性ID列表         |
| `percent_attributes`  | List   | 否   | 百分比回复属性ID列表       |
| `resistance_attributes` | List | 否   | 抗性属性ID列表             |
| `expression`          | String | 否   | 自定义回复表达式           |
| `min_result`          | Double | 否   | 回复最小值                 |
| `max_result`          | Double | 否   | 回复最大值                 |

***

## 配置示例

### 物理伤害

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
    multiplier_attributes: [physical_crit_multiplier]
    expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"
  - id: defense
    kind: FLAT_PERCENT
    source: TARGET
    mode: SUBTRACT
    flat_attributes: [physical_defense]
recovery:
  source: ATTACKER
  resistance_source: TARGET
  flat_attributes: [lifesteal]
  percent_attributes: [percentage_lifesteal]
  resistance_attributes: [lifesteal_resistance]
attacker_message: "<gray>[<gold>{damage_type}</gold>]</gray> <green>你对 <white>{target}</white> 造成了 <yellow>{final_damage}</yellow> 点伤害</green>{critical_suffix}"
target_message: "<gray>[<gold>{damage_type}</gold>]</gray> <red>{attacker}</red> 对你造成了 <yellow>{final_damage}</yellow> 点伤害{critical_suffix}"
description: "物理伤害，通过近战攻击触发"
```

### 远程伤害

```yaml
id: projectile
display_name: "远程伤害"
aliases: [projectile_damage, ranged]
allowed_events:
  - PROJECTILE_HIT
hard_lock: true
stages:
  - id: attack
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [projectile_attack]
    percent_attributes: [projectile_damage_bonus]
  - id: crit
    kind: CUSTOM
    source: ATTACKER
    chance_attributes: [projectile_crit_rate]
    multiplier_attributes: [projectile_crit_multiplier]
    expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"
  - id: defense
    kind: FLAT_PERCENT
    source: TARGET
    mode: SUBTRACT
    flat_attributes: [projectile_defense]
recovery:
  source: ATTACKER
  resistance_source: TARGET
  flat_attributes: [lifesteal]
  percent_attributes: [percentage_lifesteal]
  resistance_attributes: [lifesteal_resistance]
attacker_message: "<gray>[<gold>{damage_type}</gold>]</gray> <green>你对 <white>{target}</white> 造成了 <yellow>{final_damage}</yellow> 点伤害</green>{critical_suffix}"
target_message: "<gray>[<gold>{damage_type}</gold>]</gray> <red>{attacker}</red> 对你造成了 <yellow>{final_damage}</yellow> 点伤害{critical_suffix}"
description: "远程伤害，通过弓箭等投射物触发"
```

### 法术伤害

```yaml
id: spell
display_name: "法术伤害"
aliases: [magic, spell_damage]
allowed_events: []
hard_lock: false
stages:
  - id: attack
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [spell_attack]
    percent_attributes: [spell_damage_bonus]
  - id: crit
    kind: CUSTOM
    source: ATTACKER
    chance_attributes: [magic_crit_rate]
    multiplier_attributes: [magic_crit_damage]
    expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"
  - id: defense
    kind: FLAT_PERCENT
    source: TARGET
    mode: SUBTRACT
    flat_attributes: [spell_defense]
recovery:
  source: ATTACKER
  resistance_source: TARGET
  flat_attributes: [lifesteal]
  percent_attributes: [percentage_lifesteal]
  resistance_attributes: [lifesteal_resistance]
attacker_message: "<gray>[<gold>{damage_type}</gold>]</gray> <green>你对 <white>{target}</white> 造成了 <yellow>{final_damage}</yellow> 点法术伤害</green>{critical_suffix}"
target_message: "<gray>[<gold>{damage_type}</gold>]</gray> <red>{attacker}</red> 对你造成了 <yellow>{final_damage}</yellow> 点法术伤害{critical_suffix}"
description: "法术伤害，由技能或特殊效果触发"
```

### 技能伤害

```yaml
id: skill
display_name: "技能伤害"
aliases: [skill_damage]
allowed_events: []
hard_lock: false
stages:
  - id: attack
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [skill_damage_bonus]
    percent_attributes: [skill_damage_percent]
  - id: crit
    kind: CUSTOM
    source: ATTACKER
    chance_attributes: [skill_crit_rate]
    multiplier_attributes: [skill_crit_damage]
    expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"
description: "技能伤害，由MythicMobs或其他技能插件触发"
```

***

## 自定义表达式

### 可用变量

| 变量           | 说明               |
| -------------- | ------------------ |
| `{input}`      | 当前输入值         |
| `{base}`       | 基础伤害           |
| `{flat}`       | 固定值总和         |
| `{percent}`    | 百分比总和         |
| `{chance}`     | 几率值             |
| `{multiplier}` | 倍率值             |
| `{roll}`       | 随机值（0-100）    |
| `{crit}`       | 是否暴击（0或1）   |

### 表达式示例

```yaml
# 标准暴击公式
expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"

# 带几率触发的额外伤害
expression: "{input} + ({roll} <= {chance} ? {flat} : 0)"

# 复杂公式
expression: "{input} * (1 + {percent}/100) * (1 + {crit} * {multiplier}/100)"

# 保底暴击机制
expression: "{input} * (1 + ({crit} * max({multiplier}, 100) / 100))"
```

### 表达式语法

表达式使用 exp4j 库解析，支持：

- 基本运算：`+` `-` `*` `/` `%`
- 数学函数：`sin` `cos` `tan` `sqrt` `abs` `log` `exp`
- 条件运算：`condition ? value_if_true : value_if_false`
- 比较运算：`<` `>` `<=` `>=` `==` `!=`
- 逻辑运算：`&&` `||` `!`

***

## 战斗消息

### 消息占位符

| 占位符             | 说明                   |
| ------------------ | ---------------------- |
| `{damage_type}`    | 伤害类型显示名称       |
| `{attacker}`       | 攻击者名称             |
| `{target}`         | 目标名称               |
| `{base_damage}`    | 基础伤害               |
| `{final_damage}`   | 最终伤害               |
| `{critical_suffix}`| 暴击后缀（如"！"）     |
| `{roll}`           | 随机值                 |

### 消息格式

消息支持 MiniMessage 富文本格式：

```yaml
attacker_message: "<gray>[<gold>{damage_type}</gold>]</gray> <green>你对 <white>{target}</white> 造成了 <yellow>{final_damage}</yellow> 点伤害</green>{critical_suffix}"
target_message: "<gray>[<gold>{damage_type}</gold>]</gray> <red>{attacker}</red> 对你造成了 <yellow>{final_damage}</yellow> 点伤害{critical_suffix}"
```

### 禁用消息

将消息字段留空或省略即可禁用：

```yaml
attacker_message: ""
target_message: ""
```

***

## 原版伤害接管

### 配置方式

在 `config.yml` 中配置 `allowed_damage_causes`：

```yaml
allowed_damage_causes:
  # 完整写法：指定伤害类型和伤害值
  - cause: SUFFOCATION
    damage_type: physical
    damage: 1
    enabled: true
  
  # 简写：仅允许该伤害源
  - DROWNING
  
  # 带上下文
  - cause: FALL
    damage_type: physical
    context:
      environment: natural
```

### 可用伤害源

| 伤害源            | 说明         |
| ----------------- | ------------ |
| `ENTITY_ATTACK`   | 实体近战攻击 |
| `PROJECTILE`      | 投射物伤害   |
| `SUFFOCATION`     | 窒息伤害     |
| `FALL`            | 摔落伤害     |
| `FIRE`            | 火焰伤害     |
| `LAVA`            | 岩浆伤害     |
| `DROWNING`        | 溺水伤害     |
| `BLOCK_EXPLOSION` | 方块爆炸     |
| `ENTITY_EXPLOSION`| 实体爆炸     |
| `LIGHTNING`       | 闪电伤害     |
| `POISON`          | 中毒伤害     |
| `MAGIC`           | 魔法伤害     |
| `WITHER`          | 凋零伤害     |
| `THORNS`          | 荆棘伤害     |

***

## 进阶用法

### 多阶段伤害计算

创建复杂的伤害计算流程：

```yaml
stages:
  # 第一阶段：基础伤害加成
  - id: base_attack
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [physical_attack]
    percent_attributes: [physical_damage_bonus]
  
  # 第二阶段：穿透计算
  - id: penetration
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [physical_penetration]
  
  # 第三阶段：暴击判定
  - id: crit
    kind: CUSTOM
    source: ATTACKER
    chance_attributes: [physical_crit_rate]
    multiplier_attributes: [physical_crit_damage]
    expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"
  
  # 第四阶段：防御减免
  - id: defense
    kind: FLAT_PERCENT
    source: TARGET
    mode: SUBTRACT
    flat_attributes: [physical_defense]
    percent_attributes: [physical_damage_reduction]
  
  # 第五阶段：最终修正
  - id: final_adjust
    kind: FLAT_PERCENT
    source: CONTEXT
    mode: ADD
    percent_attributes: [global_damage_modifier]
    min_result: 1
    max_result: 99999
```

### 条件性伤害阶段

使用上下文变量控制阶段行为：

```yaml
stages:
  - id: conditional_boost
    kind: CUSTOM
    source: ATTACKER
    expression: "{input} * (1 + ({backstab} * 0.5))"
```

在触发伤害时传入上下文：

```yaml
# MythicMobs 技能示例
Skills:
  - damage{amount=100;damageType=physical;context.backstab=1} @target
```

***

## 故障排查

### 伤害不生效

**可能原因：**
1. `hard_lock` 设置为 `true` 但原版事件被其他插件取消
2. `allowed_events` 未包含对应的事件类型
3. 属性ID配置错误，无法找到对应属性

**解决方案：**
1. 检查其他插件的事件优先级
2. 确认 `allowed_events` 配置正确
3. 在控制台启用调试模式查看详细日志

### 暴击不触发

**可能原因：**
1. 暴击率属性值过低
2. `chance_attributes` 配置错误
3. 随机值范围配置不当

**解决方案：**
1. 检查 `physical_crit_rate` 等属性值
2. 确认阶段配置中 `chance_attributes` 正确
3. 使用 `min_chance` 和 `max_chance` 限制范围

### 吸血不生效

**可能原因：**
1. `recovery` 配置缺失
2. 吸血属性值为0
3. 目标有吸血抗性

**解决方案：**
1. 确认伤害类型包含 `recovery` 配置
2. 检查 `lifesteal` 等属性值
3. 检查目标的 `lifesteal_resistance` 属性

***

## 相关链接

- [属性系统](Emaki_Attribute-属性系统)
- [属性平衡](Emaki_Attribute-属性平衡)
- [资源系统](Emaki_Attribute-资源系统)
- [MythicMobs 集成](Emaki_Attribute-MythicMobs集成)
- [API 接口文档](Emaki_Attribute-API接口文档)
