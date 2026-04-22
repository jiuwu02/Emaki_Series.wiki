# Attribute 伤害引擎 (Damage Engine) v3.2.0

伤害引擎是 EmakiAttribute v3.2.0 的**核心战斗系统组件**，负责基于属性计算最终伤害值。它采用**阶段式流水线架构**，每个伤害类型通过 YAML 配置定义独立的计算阶段。

## 系统架构

```mermaid
graph TB
    subgraph 输入["输入"]
        REQ["DamageRequest<br/>基础伤害 + 属性快照"]
        DEF["DamageTypeDefinition<br/>伤害类型配置"]
    end

    subgraph 引擎["DamageEngine"]
        CACHE["DamageCalculationCache<br/>结果缓存"]
        CALC["StageCalculator<br/>阶段计算器"]
    end

    subgraph 流水线["阶段流水线 stages"]
        S1["Stage 1: attack<br/>攻击力计算"]
        S2["Stage 2: crit<br/>暴击判定"]
        S3["Stage 3: defense<br/>防御减伤"]
        SN["... 更多自定义阶段"]
    end

    subgraph 吸血["RecoveryDefinition<br/>吸血回复"]
        FLAT["flat_attributes<br/>固定吸血"]
        PCT["percent_attributes<br/>百分比吸血"]
        RES["resistance_attributes<br/>吸血抗性"]
    end

    subgraph 输出["输出"]
        RESULT["DamageResult<br/>最终伤害 + 暴击标记 + 阶段值"]
    end

    REQ & DEF --> ENGINE
    ENGINE --> CACHE
    CACHE --> |"缓存未命中"| CALC
    CALC --> S1 --> S2 --> S3 --> SN
    SN --> RESULT
    RESULT --> FLAT & PCT & RES
```

### 核心特性

- **YAML 驱动流水线** - 每个伤害类型的计算阶段完全通过 YAML 配置
- **两种阶段类型** - `FLAT_PERCENT`（固定/百分比叠加）和 `CUSTOM`（表达式计算）
- **双端属性取值** - 每个阶段可从 `ATTACKER` 或 `TARGET` 取属性值
- **可选闪避判定** - 通过上下文变量控制是否在进入 stages 前执行目标闪避
- **内置吸血系统** - 通过 `RecoveryDefinition` 配置吸血回复逻辑
- **结果缓存** - `DamageCalculationCache` 避免重复计算
- **3 种内置伤害类型** - physical / spell / projectile

---

## 伤害前置判定：目标闪避

在真正进入 `stages` 流水线之前，`DamageCalculationService` 会先解析几个上下文开关：

- `allow_critical` / `critical`
- `allow_target_dodge` / `target_dodge` / `allow_dodge` / `dodge`
- `calculate_target_defense` / `target_defense` / `calculate_defense` / `defense`

当 `allow_target_dodge` 为 `true` 时，引擎会读取目标快照中的 `dodge_chance`，再额外掷一次 `dodge_roll`：

| 变量 | 含义 |
|------|------|
| `dodge_chance` | 目标当前闪避率，取值会被钳制到 `0~100` |
| `dodge_roll` | 本次闪避判定的随机值 |
| `dodged` | `dodge_roll < dodge_chance` 时为 `true` |

如果闪避成功：

1. 本次伤害上下文的 `baseDamage` 会被重置为 `0`
2. 引擎返回一个空的伤害类型计划，不再进入后续 `stages`
3. 若战斗调试开启，会额外输出一次 `DODGE_TRIGGERED` 调试日志

也就是说，闪避不是某个普通 stage，而是一个位于整条伤害流水线之前的**前置短路判定**。

---

## 内置伤害类型

EmakiAttribute 默认提供 **3 种伤害类型**，每种定义在 `damage_types/` 目录下：

| 伤害类型 ID | 显示名称 | 触发事件 |
|------------|---------|---------|
| `physical` | 物理伤害 | ENTITY_ATTACK, ENTITY_SWEEP_ATTACK |
| `spell` | 法术伤害 | 自定义触发 |
| `projectile` | 投射物伤害 | ENTITY_DAMAGE_BY_ENTITY_EVENT (PROJECTILE) |

---

## 伤害流水线详解

以 **物理伤害 (physical)** 为例，展示完整的流水线结构：

```yaml
# damage_types/physical.yml
id: physical
display_name: "物理伤害"
aliases: [physical_damage, phys]

# 允许触发的 Bukkit DamageCause 事件
allowed_events:
  - ENTITY_ATTACK
  - ENTITY_SWEEP_ATTACK

# 硬锁模式：true = 完全接管原版伤害结算
hard_lock: true

# === 伤害结算阶段（按顺序执行）===
stages:

  # ── 阶段 1：攻击力计算 ──
  - id: attack
    kind: FLAT_PERCENT          # 固定值 + 百分比叠加模式
    source: ATTACKER            # 从攻击者快照取值
    mode: ADD                   # 叠加到当前伤害值
    flat_attributes: [physical_attack]         # 固定攻击力直接相加
    percent_attributes: [physical_damage_bonus] # 百分比增伤

  # ── 阶段 2：暴击判定 ──
  - id: crit
    kind: CUSTOM                # 使用表达式计算
    source: ATTACKER
    chance_attributes: [physical_crit_rate]       # 暴击率属性
    multiplier_attributes: [physical_crit_damage]  # 暴击倍率属性
    expression: "{input} * (1 + ({crit} * ({multiplier} / 100)))"
    # {input}=当前伤害 {chance}=概率值(0-100) {crit}=是否暴击(暴击=1，否则=0) {multiplier}=暴击倍率

  # ── 阶段 3：防御减伤 ──
  - id: defense
    kind: CUSTOM
    source: TARGET              # 从目标（被攻击者）快照取值
    flat_attributes: [physical_defense]           # 防御值
    expression: "max(0, {input} - {flat})"        # 伤害减去防御，最低为 0

# === 吸血回复配置 ===
recovery:
  source: ATTACKER               # 吸血数值来源
  resistance_source: TARGET      # 吸血抗性来源
  flat_attributes: [percentage_lifesteal]   # 固定吸血
  percent_attributes: [lifesteal]           # 百分比吸血（按造成伤害比例）
  resistance_attributes: [lifesteal_resistance]  # 降低敌方吸血效果

# === 消息模板 ===
attacker_message: "<gray>[<gold>{damage_type}</gold>]</gray> <green>你对 <white>{target}</white> 造成了 <yellow>{final_damage}</yellow> 点伤害</green>{critical_suffix}"
target_message: "<gray>[<gold>{damage_type}</gold>]</gray> <red>{attacker}</red> 对你造成了 <yellow>{final_damage}</yellow> 点伤害{critical_suffix}"
```

### 计算流程图

```mermaid
sequenceDiagram
    participant Event as 攻击事件
    participant Engine as DamageEngine
    participant Stage as StageCalculator
    participant Cache as CalculationCache

    Event->>Engine: resolve(request, definition)
    Engine->>Cache: 查找缓存
    
    alt 缓存命中
        Cache-->>Engine: 返回缓存的 DamageResult
    else 缓存未命中
        Engine->>Stage: 初始化 current = baseDamage
        
        loop 每个 DamageStageDefinition
            Stage->>Stage: 根据 kind 计算
            
            alt FLAT_PERCENT
                Stage->>Stage: sum(flat_attrs) + input * (1 + sum(pct_attrs)/100)
            else CUSTOM
                Stage->>Stage: 解析 expression 替换变量
                Note right of Stage: 可用变量:<br/>{input} {chance} {crit} {multiplier}<br/>{flat} {percent}
            end
            
            Stage->>Stage: 应用 min/max 范围限制
            Stage-->>Engine: 更新 current 值
        end
        
        Engine->>Engine: 构建 DamageResult(finalDamage, critical, stageValues)
        Engine->>Cache: 写入缓存
    end
    
    Engine-->>Event: 返回 DamageResult
```

---

## 阶段定义模型 (DamageStageDefinition)

每个阶段由以下字段组成：

```java
public record DamageStageDefinition(
    String id,                          // 阶段唯一标识
    DamageStageKind kind,               // 阶段类型: FLAT_PERCENT / CUSTOM
    DamageStageSource source,           // 属性来源: ATTACKER / TARGET
    DamageStageMode mode,               // 叠加模式: ADD / SUBTRACT
    List<String> flatAttributes,        // 固定值属性列表
    List<String> percentAttributes,     // 百分比属性列表
    List<String> chanceAttributes,      // 概率属性列表（CUSTOM 类型）
    List<String> multiplierAttributes,  // 倍率属性列表（CUSTOM 类型）
    String expression,                  // 自定义表达式（CUSTOM 类型）
    Double minResult,                   // 结果下限
    Double maxResult,                   // 结果上限
    Double minChance,                   // 概率下限
    Double maxChance,                   // 概率上限
    Double minMultiplier,               // 倍率下限
    Double maxMultiplier                // 倍率上限
)
```

### DamageStageKind（阶段类型）

| 枚举值 | 行为 | 适用场景 |
|-------|------|---------|
| `FLAT_PERCENT` | 将 `flat_attributes` 求和 + `percent_attributes` 求和后作为倍率叠加 | 基础攻击力、防御减伤 |
| `CUSTOM` | 使用 `expression` 表达式计算，支持 `{input}`/`{chance}`/`{crit}`/`{multiplier}`/`{flat}` 等变量 | 暴击判定、特殊公式 |

### DamageStageMode（叠加模式）

| 枚举值 | 行为 | 计算公式 |
|-------|------|---------|
| `ADD` | 叠加到当前伤害值 | `(input + flat) * (1 + percent/100)`；若触发融合计算则为 `(input * fusionFactor) + flat` |
| `SUBTRACT` | 从当前伤害值中扣除 | `max(0, (input - flat) * max(0, 1 - percent/100))` |

### DamageStageSource（属性来源）

| 枚举值 | 含义 |
|-------|------|
| `ATTACKER` | 从攻击者的属性快照中读取属性值 |
| `TARGET` | 从目标（被攻击者）的属性快照中读取属性值 |
| `CONTEXT` | 从上下文中读取（当前保留，暂未使用快照） |

### 表达式变量（CUSTOM 类型可用）

| 变量 | 类型 | 说明 |
|-----|------|------|
| `{input}` | Double | 上一阶段的输出值（当前伤害） |
| `{chance}` | Double | `chance_attributes` 求和值（概率，0-100） |
| `{crit}` | Double | 是否触发暴击；暴击时为 `1`，否则为 `0` |
| `{multiplier}` | Double | `multiplier_attributes` 求和值（倍率） |
| `{flat}` | Double | `flat_attributes` 求和值 |
| `{percent}` | Double | `percent_attributes` 求和值 |

---

## 吸血回复 (RecoveryDefinition)

每个伤害类型可配置独立的吸血回复规则：

```yaml
recovery:
  source: ATTACKER                    # 吸血属性从攻击者读取
  resistance_source: TARGET           # 抗性属性从目标读取
  
  flat_attributes:                    # 固定数值吸血
    - percentage_lifesteal            # 每次攻击固定回复量
  
  percent_attributes:                 # 百分比吸血（按造成伤害的比例）
    - lifesteal                       # 造成伤害的 X% 回复生命
  
  resistance_attributes:              # 吸血抗性（降低敌方吸血效果）
    - lifesteal_resistance
  
  expression: "{flat} + {input} * ({percent} / 100)"  # 自定义吸血公式（可选）
  
  min_result: 0.0                     # 最小回复量
  max_result: null                    # 最大回复量（null = 无限制）
```

---

## 数据流模型

### DamageRequest（请求）

```java
public record DamageRequest(DamageContext damageContext)
// 包含：
//   - damageTypeId:      伤害类型 ID ("physical"/"spell"/"projectile")
//   - baseDamage:        基础伤害值
//   - attackerSnapshot:  攻击者属性快照 (AttributeSnapshot)
//   - targetSnapshot:    目标属性快照 (AttributeSnapshot)
//   - variables:         上下文变量 (DamageContextVariables)
```

### DamageResult（结果）

```java
public record DamageResult(
    String damageTypeId,              // 伤害类型 ID
    double finalDamage,               // 最终伤害值
    boolean critical,                 // 是否暴击
    double roll,                      // 随机种子（用于确定性计算）
    Map<String, Double> stageValues,  // 每个阶段的输出值
    DamageContext damageContext       // 完整上下文
)
```

### DamageEngine.resolve() 核心流程

```java
public DamageResult resolve(DamageRequest request, DamageTypeDefinition definition) {
    // 1. 尝试从缓存获取
    DamageResult cached = calculationCache.getResult(request, definition, seededRoll);
    if (cached != null) return cached;

    // 2. 初始化当前伤害值
    double current = Math.max(0D, request.damageContext().baseDamage());
    Map<String, Double> stageValues = new LinkedHashMap<>();
    boolean critical = false;

    // 3. 依次执行每个阶段
    for (DamageStageDefinition stage : definition.stages()) {
        StageCalculator.StageOutcome outcome = stageCalculator.calculate(
            current, request, stage, seededRoll, calculationCache
        );
        current = outcome.value();           // 更新当前伤害
        critical = critical || outcome.critical();  // 追踪暴击状态
        stageValues.put(stage.id(), current);       // 记录阶段输出
    }

    // 4. 构建结果并缓存
    DamageResult result = new DamageResult(
        definition.id(), Math.max(0D, current), 
        critical, seededRoll, stageValues, request.damageContext()
    );
    calculationCache.cacheResult(request, definition, seededRoll, result);
    return result;
}
```

---

## 自定义伤害类型

你可以创建新的伤害类型文件到 `damage_types/` 目录：

```yaml
# damage_types/fire.yml — 元素火焰伤害示例
id: fire
display_name: "火焰伤害"
aliases: [fire_damage, flame]

allowed_events:
  - ENTITY_ATTACK          # 附魔火焰附加等场景
  - ENTITY_EXPLOSION       # 爆炸伤害
  - FIRE_TICK              # 火焰灼烧

hard_lock: true

stages:
  # 阶段 1：法术攻击力基础
  - id: base_damage
    kind: FLAT_PERCENT
    source: ATTACKER
    mode: ADD
    flat_attributes: [spell_attack]
    percent_attributes: [spell_damage_bonus]

  # 阶段 2：元素加成（火焰专精）
  - id: elemental_bonus
    kind: CUSTOM
    source: ATTACKER
    expression: "{input} * 1.2"     # 火焰伤害自带 20% 加成

  # 阶段 3：防御减伤（使用法术防御）
  - id: defense
    kind: CUSTOM
    source: TARGET
    flat_attributes: [spell_defense]
    expression: "max(0, {input} - {flat})"

recovery:
  source: ATTACKER
  resistance_source: TARGET
  flat_attributes: [lifesteal]
  percent_attributes: []
  resistance_attributes: [lifesteal_resistance]

attacker_message: "<red>[火焰]</red> 你对 <white>{target}</white> 造成了 <gold>{final_damage}</gold> 点火焰伤害"
target_message: "<red>[火焰]</red> {attacker} 对你造成了 <gold>{final_damage}</gold> 点火焰伤害"
```

---

## EmakiAttributeDamageEvent 事件

当伤害计算完成时，EmakiAttribute 会触发 Bukkit 事件供其他插件监听：

```java
@EventHandler
public void onEmakiDamage(EmakiAttributeDamageEvent event) {
    // event.getFinalDamage()     — 最终伤害值
    // event.getDamageTypeId()    — 伤害类型 ID ("physical")
    // event.isCritical()         — 是否暴击
    // event.getAttacker()        — 攻击者实体
    // event.getTarget()          — 目标实体
    // event.getStageValues()     — 各阶段输出值
    
    if (event.isCritical()) {
        // 暴击时播放特效
        event.getTarget().getWorld().spawnParticle(
            Particle.TOTEM_OF_UNDYING,
            event.getTarget().getLocation().add(0, 1, 0),
            20, 0.5, 0.5, 0.5, 0.05
        );
    }
}
```

---

## 相关文档

- [属性系统](./EmakiAttribute-Attribute-System.md)
- [资源管理](./EmakiAttribute-Resources.md)
- [API 参考](./EmakiAttribute-API.md)
