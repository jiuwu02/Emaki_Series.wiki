# Emaki Attribute - 伤害系统

## 概述

伤害系统是 Emaki Attribute 的核心计算模块，负责处理所有伤害相关的逻辑。该系统采用可配置的阶段化计算流程，并把“伤害类型”当作战斗协议层来使用，因此不仅支持数值计算，还支持吸血回复、战斗消息与原版伤害源接管。

***

## 核心概念

### 伤害类型（DamageTypeDefinition）

伤害类型定义了一类伤害的计算流程：

```java
public record DamageTypeDefinition(
    String id,                          // 伤害类型ID
    String displayName,                 // 显示名称
    List<String> aliases,               // 别名列表
    Set<String> allowedEvents,          // 允许的触发事件
    boolean hardLock,                   // 是否硬锁定
    List<DamageStageDefinition> stages, // 伤害阶段列表
    RecoveryDefinition recovery,        // 吸血/回复定义
    String description,                 // 描述
    String attackerMessage,             // 攻击者消息
    String targetMessage                // 目标消息
)
```

### 伤害阶段（DamageStageDefinition）

每个伤害类型包含多个阶段，按顺序执行：

```java
public record DamageStageDefinition(
    String id,                      // 阶段ID
    DamageStageKind kind,           // 阶段类型
    DamageStageSource source,       // 属性来源
    DamageStageMode mode,           // 计算模式
    List<String> flatAttributes,    // 固定值属性
    List<String> percentAttributes, // 百分比属性
    List<String> chanceAttributes,  // 几率属性
    List<String> multiplierAttributes, // 倍率属性
    String expression,              // 自定义表达式
    Double minResult,               // 最小结果
    Double maxResult,               // 最大结果
    Double minChance,               // 最小几率
    Double maxChance,               // 最大几率
    Double minMultiplier,           // 最小倍率
    Double maxMultiplier            // 最大倍率
)
```

***

## 伤害阶段类型

`DamageStageKind` 定义了阶段的计算方式：

| 类型           | 说明          | 计算公式                             |
| -------------- | ------------- | ------------------------------------ |
| `FLAT_PERCENT` | 固定值+百分比 | `(input ± flat) × (1 ± percent/100)` |
| `CUSTOM`       | 自定义表达式  | 由 `expression` 指定                 |

***

## 属性来源

`DamageStageSource` 定义了从哪里获取属性值：

| 来源       | 说明             |
| ---------- | ---------------- |
| `ATTACKER` | 从攻击者快照获取 |
| `TARGET`   | 从目标快照获取   |
| `CONTEXT`  | 从上下文获取     |

***

## 计算模式

`DamageStageMode` 定义了计算方向：

| 模式       | 说明             | 公式                                 |
| ---------- | ---------------- | ------------------------------------ |
| `ADD`      | 加法（伤害增加） | `(input + flat) × (1 + percent/100)` |
| `SUBTRACT` | 减法（伤害减免） | `(input - flat) × (1 - percent/100)` |

***

## 上下文变量

`DamageContextVariables` 是当前伤害链路使用的上下文包装对象，内部会把键统一规范化为小写下划线格式。

它主要用于：

- `DamageRequest`
- `DamageResult`
- `DamageContext`
- 自定义表达式
- 伤害来源规则
- MythicMobs 参数透传

这样可以逐步避免在伤害链路里到处传递松散的 `Map<String, Object>`。

***

## 伤害类型职责

伤害类型现在负责三类事情：

1. 计算：由 `stages` 顺序计算最终伤害
2. 回复：由 `recovery` 决定是否触发吸血或其它回复
3. 反馈：由 `attacker_message` 和 `target_message` 决定是否发送消息

如果消息键为空，插件不会发送对应消息。

---

### 回复定义（RecoveryDefinition）

```java
public record RecoveryDefinition(
    DamageStageSource source,              // 回复来源
    DamageStageSource resistanceSource,    // 回复抗性来源
    List<String> flatAttributes,           // 固定回复属性
    List<String> percentAttributes,        // 百分比回复属性
    List<String> resistanceAttributes,     // 抗性属性
    String expression,                    // 自定义表达式
    Double minResult,                     // 最小结果
    Double maxResult                      // 最大结果
)
```

当前默认语义里：

- `lifesteal` 表示百分比吸血
- `percentage_lifesteal` 表示固定吸血
- `lifesteal_resistance` 表示吸血抗性

---

### 允许伤害来源（allowed_damage_causes）

`allowed_damage_causes` 用来接管原版伤害来源。例如玩家受到窒息伤害时，可以把 `SUFFOCATION` 绑定成物理伤害，并指定固定伤害值。

示例：

```yaml
allowed_damage_causes:
  - cause: SUFFOCATION
    damage_type: physical
    damage: 1
```

也可以使用简写字符串：

```yaml
allowed_damage_causes:
  - SUFFOCATION
```

字符串写法只表示“允许该伤害源并使用默认伤害类型”；完整写法则可以同时覆盖 `damage_type`、`damage`、`enabled` 和 `context`。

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

## 伤害类型配置

### 物理伤害配置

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
      percent_attributes: [final_physical_damage]
    - id: crit
      kind: CUSTOM
      source: ATTACKER
      chance_attributes: [physical_crit_chance]
      multiplier_attributes: [physical_crit_multiplier]
      expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"
    - id: defense
      kind: FLAT_PERCENT
      source: TARGET
      mode: SUBTRACT
      flat_attributes: [physical_armor]
  recovery:
    source: ATTACKER
    resistance_source: TARGET
    flat_attributes: [flat_lifesteal]
    percent_attributes: [percent_lifesteal]
    resistance_attributes: [lifesteal_resistance]
  attacker_message: "<gray>[<gold>{damage_type}</gold>]</gray> <green>你对 <white>{target}</white> 造成了 <yellow>{final_damage}</yellow> 点伤害</green>{critical_suffix}"
  target_message: "<gray>[<gold>{damage_type}</gold>]</gray> <red>{attacker}</red> 对你造成了 <yellow>{final_damage}</yellow> 点伤害{critical_suffix}"
  description: "Physical damage resolved entirely through Emaki attributes."
  ```

### 远程伤害配置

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
      chance_attributes: [projectile_crit_chance]
      multiplier_attributes: [projectile_crit_multiplier]
      expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"
    - id: defense
      kind: FLAT_PERCENT
      source: TARGET
      mode: SUBTRACT
      flat_attributes: [projectile_armor]
  recovery:
    source: ATTACKER
    resistance_source: TARGET
    flat_attributes: [flat_lifesteal]
    percent_attributes: [percent_lifesteal]
    resistance_attributes: [lifesteal_resistance]
  attacker_message: "<gray>[<gold>{damage_type}</gold>]</gray> <green>你对 <white>{target}</white> 造成了 <yellow>{final_damage}</yellow> 点伤害</green>{critical_suffix}"
  target_message: "<gray>[<gold>{damage_type}</gold>]</gray> <red>{attacker}</red> 对你造成了 <yellow>{final_damage}</yellow> 点伤害{critical_suffix}"
  ```

### 法术伤害配置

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
    flat_attributes: [flat_lifesteal]
    percent_attributes: [percent_lifesteal]
    resistance_attributes: [lifesteal_resistance]
  attacker_message: "<gray>[<gold>{damage_type}</gold>]</gray> <green>你对 <white>{target}</white> 造成了 <yellow>{final_damage}</yellow> 点伤害</green>{critical_suffix}"
  target_message: "<gray>[<gold>{damage_type}</gold>]</gray> <red>{attacker}</red> 对你造成了 <yellow>{final_damage}</yellow> 点伤害{critical_suffix}"
  ```

***

## 配置项详解

### 伤害类型配置

| 配置项           | 类型    | 必填 | 说明                           |
| ---------------- | ------- | ---- | ------------------------------ |
| `id`             | String  | 是   | 伤害类型唯一标识               |
| `display_name`   | String  | 否   | 显示名称                       |
| `aliases`        | List    | 否   | 别名列表                       |
| `allowed_events` | Set     | 否   | 允许的触发事件，空表示全部允许 |
| `hard_lock`      | boolean | 否   | 是否硬锁定（取消原版伤害）     |
| `stages`         | List    | 否   | 伤害阶段列表                   |
| `recovery`       | Object  | 否   | 吸血/回复定义                  |
| `description`    | String  | 否   | 描述                           |
| `attacker_message` | String | 否   | 攻击者看到的战斗消息           |
| `target_message`    | String | 否   | 受击者看到的战斗消息           |

### 阶段配置

| 配置项                  | 类型   | 必填 | 说明                         |
| ----------------------- | ------ | ---- | ---------------------------- |
| `id`                    | String | 是   | 阶段标识                     |
| `kind`                  | Enum   | 否   | 阶段类型，默认 FLAT_PERCENT  |
| `source`                | Enum   | 否   | 属性来源，默认 ATTACKER      |
| `mode`                  | Enum   | 否   | 计算模式，默认 ADD           |
| `flat_attributes`       | List   | 否   | 固定值属性ID列表             |
| `percent_attributes`    | List   | 否   | 百分比属性ID列表             |
| `chance_attributes`     | List   | 否   | 几率属性ID列表（CUSTOM类型） |
| `multiplier_attributes` | List   | 否   | 倍率属性ID列表（CUSTOM类型） |
| `expression`            | String | 否   | 自定义表达式（CUSTOM类型）   |
| `min_result`            | Double | 否   | 结果最小值                   |
| `max_result`            | Double | 否   | 结果最大值                   |
| `min_chance`            | Double | 否   | 几率最小值（0-100）          |
| `max_chance`            | Double | 否   | 几率最大值（0-100）          |
| `min_multiplier`        | Double | 否   | 倍率最小值                   |
| `max_multiplier`        | Double | 否   | 倍率最大值                   |

***

## 自定义表达式

### 可用变量

| 变量           | 说明             |
| -------------- | ---------------- |
| `{input}`      | 当前输入值       |
| `{base}`       | 基础伤害         |
| `{flat}`       | 固定值总和       |
| `{percent}`    | 百分比总和       |
| `{chance}`     | 几率值           |
| `{multiplier}` | 倍率值           |
| `{roll}`       | 随机值（0-100）  |
| `{crit}`       | 是否暴击（0或1） |

### 表达式示例

```yaml
# 标准暴击公式
expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"

# 带几率触发的额外伤害
expression: "{input} + ({roll} <= {chance} ? {flat} : 0)"

# 复杂公式
expression: "{input} * (1 + {percent}/100) * (1 + {crit} * {multiplier}/100)"
```

***

## 伤害事件

### EmakiAttributeDamageEvent

当伤害计算完成时触发此事件：

```java
public final class EmakiAttributeDamageEvent extends Event implements Cancellable {
    
    LivingEntity getAttacker();      // 攻击者
    LivingEntity getTarget();        // 目标
    Projectile getProjectile();      // 投射物（如果有）
    String getDamageTypeId();        // 伤害类型ID
    double getBaseDamage();          // 基础伤害
    boolean isCritical();            // 是否暴击
    double getRoll();                // 随机值
    Map<String, Object> getContext(); // 上下文
    DamageResult getDamageResult();  // 伤害结果
    double getFinalDamage();         // 最终伤害
    void setFinalDamage(double);     // 修改最终伤害
}
```

### 监听事件

```java
@EventHandler(priority = EventPriority.NORMAL)
public void onEmakiDamage(EmakiAttributeDamageEvent event) {
    if (event.isCritical()) {
        event.getTarget().sendMessage("§c你受到了暴击伤害！");
    }
    
    // 修改最终伤害
    if (event.getTarget().hasPermission("damage.reduction")) {
        event.setFinalDamage(event.getFinalDamage() * 0.8);
    }
}
```

***

## 投射物伤害

### 投射物快照

当投射物发射时，系统会保存发射者的属性快照：

```java
attributeService.snapshotProjectile(projectile, shooter);
```

### 投射物伤害计算

```java
attributeService.applyProjectileDamage(projectile, target, baseDamage, context);
```

### 投射物上下文

投射物伤害会自动包含发射者的属性快照。

***

## 与 MythicMobs 集成

### 技能伤害类型

在 MythicMobs 技能中使用自定义伤害类型：

```yaml
Skills:
  - damage{amount=100;damageType=spell} @target
  - damage{amount=50;damageType=skill} @EntitiesInRadius{r=5}
```

### 自定义伤害类型

创建 `damage_types/mythic_fire.yml`：

```yaml
id: mythic_fire
display_name: "神话火焰"
allowed_events: []
hard_lock: false
stages:
  - id: base
    kind: FLAT_PERCENT
    source: CONTEXT
    mode: ADD
    flat_attributes: []
  - id: fire_bonus
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [fire_damage]
    percent_attributes: [fire_damage_bonus]
```

***

## 调试技巧

### 查看伤害计算过程

启用调试模式：

```yaml
debug: true
```

日志输出：
```
[Emaki_Attribute] Damage calculation for physical:
[Emaki_Attribute]   Stage attack: 10 -> 72
[Emaki_Attribute]   Stage crit: 72 -> 180 (CRITICAL!)
[Emaki_Attribute]   Stage defense: 180 -> 150
[Emaki_Attribute]   Final damage: 150
```

### 使用命令调试

```
/emakiattribute dump <player>
```

查看玩家当前属性快照，验证伤害相关属性值。

***

## 最佳实践

### 1. 合理设计伤害阶段

- 攻击阶段放在前面
- 暴击阶段在攻击后
- 防御阶段在最后

### 2. 使用 min/max 限制

```yaml
stages:
  - id: crit
    kind: CUSTOM
    chance_attributes: [physical_crit_rate]
    min_chance: 0
    max_chance: 100
    multiplier_attributes: [physical_crit_damage]
    min_multiplier: 100
    max_multiplier: 500
```

### 3. 避免负值问题

```yaml
stages:
  - id: defense
    kind: FLAT_PERCENT
    mode: SUBTRACT
    min_result: 0
```

***

## 下一步

- [资源系统](Emaki_Attribute-资源系统) - 生命值与法力值管理
- [API 接口文档](Emaki_Attribute-API接口文档) - 开发者接口参考
- [常见问题](Emaki_Attribute-常见问题) - 问题解答
