# Attribute 伤害引擎 (Damage Engine) v3.0.0

伤害引擎是 EmakiAttribute v3.0.0 的**核心战斗系统组件**，负责处理基于属性的完整伤害计算流程。它提供了多阶段、可扩展的伤害计算管线，支持自定义公式、条件判断和事件钩子。

## 系统架构

```mermaid
flowchart TB
    subgraph 触发层["事件触发"]
        ATTACK["攻击事件<br/>EntityDamageByEntityEvent"]
        DEFENSE["防御事件<br/>EntityDamageEvent"]
        CUSTOM["自定义触发<br/>API 调用"]
    end

    subgraph 计算管线["Damage Pipeline (5 Stages)"]
        S1["Stage 1: 收集<br/>Collect Attributes"]
        S2["Stage 2: 过滤<br/>Filter Conditions"]
        S3["Stage 3: 计算<br/>Apply Formula"]
        S4["Stage 4: 修正<br/>Apply Modifiers"]
        S5["Stage 5: 输出<br/>Finalize Damage"]
    end

    subgraph 数据层["属性数据源"]
        PDC["PDC 属性<br/>(ItemStack)"]
        ENTITY["实体属性<br/>(LivingEntity)"]
        EXTERNAL["外部数据<br/>(Database/API)"]
    end

    subgraph 输出层["结果处理"]
        APPLY["应用伤害<br/>Set Final Damage"]
        CANCEL["取消事件<br/>Cancel Event"]
        MODIFY["修改事件<br/>Modify Event"]
    end

    ATTACK & DEFENSE & CUSTOM --> S1
    S1 --> PDC & ENTITY & EXTERNAL
    PDC & ENTITY & EXTERNAL --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> APPLY & CANCEL & MODIFY
```

### 核心特性

- **多阶段计算** - 5 个独立阶段，每个阶段可单独配置和扩展
- **PDC 集成** - 从物品的 PersistentDataContainer 读取属性
- **公式系统** - 支持数学表达式、嵌套函数、变量引用
- **条件过滤** - 基于目标类型、世界、权限等条件过滤属性
- **事件驱动** - 完整的事件系统，支持监听和干预每个阶段
- **性能优化** - 缓存机制、批量处理、异步预计算支持

---

## 伤害计算流程

### Stage 1: 收集属性 (Collect)

从所有可用来源收集参与计算的属性值：

```java
// 收集的数据结构
public class AttributeCollection {
    private Map<String, Double> attackerAttributes;   // 攻击者属性
    private Map<String, Double> defenderAttributes;   // 防御者属性
    private Map<String, Double> environmentFactors;    // 环境因子（距离、角度等）
    private List<ItemStack> attackerEquipment;         // 攻击者装备
    private List<ItemStack> defenderEquipment;         // 防御者装备
}
```

**收集顺序：**

```mermaid
sequenceDiagram
    participant Engine as DamageEngine
    participant Attacker as 攻击者
    participant Defender as 防御者
    
    Engine->>Attacker: 读取基础属性
    Attacker-->>Engine: STR: 10, DEX: 15
    
    Engine->>Attacker: 扫描主手物品 PDC
    Attacker-->>Engine: ATK: +50, CRIT: +20%
    
    Engine->>Attacker: 扫描护甲物品 PDC
    Attacker-->>Engine: HP: +100, DEF: +30
    
    Engine->>Defender: 读取基础属性
    Defender-->>Engine: VIT: 12, DEF: 8
    
    Engine->>Defender: 扫描护甲物品 PDC
    Defender-->>Engine: DEF: +50, RES: +25%
    
    Engine->>Engine: 汇总所有属性
```

### Stage 2: 条件过滤 (Filter)

根据配置的条件决定哪些属性参与计算：

```yaml
damage_engine:
  filters:
    # 世界过滤
    world_filter:
      enabled: true
      whitelist:
        - "world"
        - "world_pvp"
      blacklist:
        - "world_creative"
        
    # 目标类型过滤
    target_type_filter:
      enabled: true
      types:
        PLAYER:
          enabled: true
          modifiers:
            pvp_damage_reduction: 0.8    # PvP 伤害降低 20%
        MOB:
          enabled: true
          modifiers:
            pve_damage_bonus: 1.2        # PvE 伤害提升 20%
        BOSS:
          enabled: true
          modifiers:
            boss_damage_multiplier: 2.0  # Boss 伤害翻倍
            
    # 权限过滤
    permission_filter:
      enabled: true
      rules:
        - permission: "emakiattribute.bypass"
          effect: "bypass_all"
        - permission: "emakiattribute.vip"
          effect: "multiply_base"
          value: 1.5
```

### Stage 3: 公式计算 (Formula)

使用配置的公式进行核心伤害计算：

#### 默认公式

```yaml
damage_engine:
  formula:
    # 物理伤害公式
    physical: |
      base_damage * (1 + ATK / 100) 
      * (1 - DEF / (DEF + 100))
      * critical_multiplier
      * vulnerability_multiplier
      
    # 魔法伤害公式  
    magical: |
      base_damage * (1 + MATK / 100)
      * (1 - MDEF / (MDEF + 100))
      * resistance_multiplier
      
    # 真实伤害公式（无视防御）
    true_damage: |
      base_damage * true_damage_multiplier
```

#### 公式变量说明

| 变量 | 类型 | 来源 | 说明 |
| ---- | ---- | ---- | ---- |
| `base_damage` | Double | 事件原始值 | Bukkit 传递的基础伤害 |
| `ATK` | Double | 攻击者属性 | 物理攻击力 |
| `MATK` | Double | 攻击者属性 | 魔法攻击力 |
| `DEF` | Double | 防御者属性 | 物理防御力 |
| `MDEF` | Double | 防御者属性 | 魔法防御力 |
| `STR` | Double | 攻击者属性 | 力量 |
| `DEX` | Double | 攻击者属性 | 敏捷 |
| `INT` | Double | 攻击者属性 | 智力 |
| `critical_multiplier` | Double | 计算得出 | 暴击倍率（默认 1.5） |
| `vulnerability_multiplier` | Double | 计算得出 | 易伤倍率 |

#### 自定义公式示例

```yaml
damage_engine:
  formula:
    # RPG 风格公式
    rpg_physical: |
      (ATK * weapon_multiplier - DEF * 0.6)
      * (1 + STR * 0.01)
      * crit_bonus
      * element_bonus
      * random_variance
      
    # 元素反应公式
    elemental_reaction: |
      base_damage 
      * (1 + reaction_multiplier)
      * (emblem_level * 0.1 + 1)
      
    # 百分比伤害公式
    percentage_hp: |
      target_max_hp * damage_percentage
      * (1 - resist / 100)
```

### Stage 4: 修正器 (Modifiers)

应用各种修正系数：

```yaml
damage_engine:
  modifiers:
    # 暴击修正
    critical:
      enabled: true
      chance_attribute: "CRIT_CHANCE"     # 暴击率属性
      multiplier_attribute: "CRIT_DMG"    # 暴击伤害属性
      default_chance: 0.05                # 默认暴击率 5%
      default_multiplier: 1.5             # 默认暴击倍率 150%
      cap: 3.0                            # 最大倍率上限 300%
      
    # 闪避修正
    evasion:
      enabled: true
      chance_attribute: "EVADE"
      default_chance: 0.0
      on_evade_action:                    # 闪避成功时执行的动作
        - 'sendmessage text="<yellow>✨ 闪避成功!</yellow>"'
        - 'spawnparticle particle=TOTEM_OF_UNDYING count=10'
        
    # 格挡修正
    block:
      enabled: true
      chance_attribute: "BLOCK_CHANCE"
      reduction_attribute: "BLOCK_REDUCTION"
      default_reduction: 0.3              # 默认减少 30% 伤害
      action_on_block:
        - 'sendmessage text="<gray>🛡 格挡!</gray>"'
        - 'playsound sound=shield.block volume=0.8 pitch=1.0'
        
    # 元素克制
    elemental:
      enabled: true
      matrix:
        fire_to_ice: 2.0                  # 火克冰 200% 伤害
        ice_to_fire: 1.5
        lightning_to_water: 1.8
        water_to_fire: 1.3
        
    # 距离衰减
    distance_decay:
      enabled: false
      formula: "damage * (1 - distance / max_range)"
      max_range: 50
```

### Stage 5: 最终化 (Finalize)

生成最终伤害值并应用：

```java
// 最终化逻辑
public class DamageFinalizer {
    
    public double finalize(DamageContext context, double calculatedDamage) {
        double finalDamage = calculatedDamage;
        
        // 应用下限
        finalDamage = Math.max(finalDamage, context.getMinDamage());
        
        // 应用上限
        finalDamage = Math.min(finalDamage, context.getMaxDamage());
        
        // 四舍五入
        if (context.isRoundDamage()) {
            finalDamage = Math.round(finalDamage);
        }
        
        // 吸血效果
        if (context.hasLifesteal()) {
            double healAmount = finalDamage * context.getLifestealPercent();
            applyHeal(context.getAttacker(), healAmount);
        }
        
        // 反弹伤害
        if (context.hasThorns()) {
            double reflectDamage = finalDamage * context.getThornsPercent();
            applyDamage(context.getAttacker(), reflectDamage);
        }
        
        return finalDamage;
    }
}
```

---

## 配置详解

### config.yml 主配置

```yaml
damage_engine:
  # 是否启用伤害引擎
  enabled: true
  
  # 全局伤害倍率
  global_multiplier: 1.0
  
  # 最小伤害（防止负数或零）
  min_damage: 0.0
  
  # 最大伤害（防止数值溢出）
  max_damage: 999999.0
  
  # 是否四舍五入伤害值
  round_damage: true
  
  # 伤害显示格式
  display_format: "<red>%.1f</red>"
  
  # 公式配置（见上方）
  formula: { ... }
  
  # 修正器配置（见上方）
  modifiers: { ... }
  
  # 过滤器配置（见上方）
  filters: { ... }
  
  # 日志记录
  logging:
    enabled: false                      # 生产环境建议关闭
    log_level: DEBUG                    # DEBUG / INFO / WARN
    log_file: "logs/damage_engine.log"  # 日志文件路径
```

---

## API 使用

### 基本伤害计算

```java
// 获取 DamageEngine 实例
DamageEngine engine = EmakiAttributeApi.getDamageEngine();

// 手动计算伤害
Player attacker = ...;
Entity defender = ...;

DamageContext context = DamageContext.builder()
    .attacker(attacker)
    .defender(defender)
    .baseDamage(10.0)              // 基础伤害
    .damageType(DamageType.PHYSICAL)  // 伤害类型
    .build();
    
double finalDamage = engine.calculate(context);

// 应用到实体
defender.damage(finalDamage);
```

### 自定义计算管线

```java
// 注册自定义 Stage 处理器
engine.registerStageHandler(Stage.FORMULA, new CustomFormulaHandler());

public class CustomFormulaHandler implements StageHandler {
    
    @Override
    public double handle(DamageContext context, double currentValue) {
        // 自定义公式逻辑
        double atk = context.getAttribute("ATK", 0.0);
        double def = context.getAttribute("DEF", 0.0);
        
        // 自定义 RPG 公式
        double damage = (atk * 1.5 - def * 0.7) * context.getBaseDamage();
        
        // 返回计算后的伤害值
        return Math.max(damage, 1.0);  // 最少 1 点伤害
    }
}
```

### 监听伤害事件

```java
@EventHandler(priority = EventPriority.HIGHEST)
public void onEmakiDamageCalculate(EmakiDamageCalculateEvent event) {
    // 在最终伤害确定前可以修改
    
    Player player = event.getAttacker();
    if (player != null && player.hasPermission("admin.nodamage")) {
        event.setCancelled(true);  // 取消伤害
        return;
    }
    
    // 修改最终伤害
    if (event.getDefender() instanceof Boss) {
        event.setFinalDamage(event.getFinalDamage() * 0.5);  // Boss 减伤 50%
    }
}

@EventHandler
public void onEmakiDamageFinalized(EmakiDamageFinalizedEvent event) {
    // 伤害已经计算完成，只能查看或做副作用（如日志、统计）
    
    double damage = event.getFinalDamage();
    logDamage(event.getAttacker(), event.getDefender(), damage);
}
```

### 动态修改公式

```java
// 运行时修改公式
engine.setFormula(DamageType.PHYSICAL, context -> {
    double atk = context.getAttribute("ATK");
    double level = context.getAttackerLevel();
    
    // 新公式：考虑等级加成
    return atk * (1 + level * 0.05);
});

// 重置为默认公式
engine.resetFormula(DamageType.PHYSICAL);
```

---

## 高级功能

### 伤害类型系统

```mermaid
graph LR
    subgraph 伤害类型["Damage Types"]
        PHYSICAL["物理伤害<br/>PHYSICAL"]
        MAGICAL["魔法伤害<br/>MAGICAL"]
        TRUE["真实伤害<br/>TRUE_DAMAGE"]
        ELEMENTAL["元素伤害<br/>ELEMENTAL"]
        DOT["持续伤害<br/>DOT"]
        HEAL["治疗量<br/>HEAL"]
    end
    
    subgraph 子类型["Sub-Types (Elemental)"]
        FIRE["火焰"]
        ICE["冰霜"]
        LIGHTNING["闪电"]
        WATER["水"]
        EARTH["土"]
        WIND["风"]
        HOLY["神圣"]
        DARK["黑暗"]
    end
    
    ELEMENTAL --> FIRE & ICE & LIGHTNING & WATER & EARTH & WIND & HOLY & DARK
```

每种伤害类型可以有不同的公式、抗性和修正：

```yaml
damage_types:
  PHYSICAL:
    formula: "physical_formula"
    defense_stat: DEF
    penetration_stat: ARMOR_PENETRATION
    color: "<red>"
    
  MAGICAL:
    formula: "magical_formula"
    defense_stat: MDEF
    penetration_stat: MAGIC_PENETRATION
    color: "<aqua>"
    
  TRUE_DAMAGE:
    formula: "true_damage_formula"
    defense_stat: null           # 无视防御
    penetration_stat: null
    color: "<dark_red>"
    
  FIRE:
    parent: ELEMENTAL
    formula: "elemental_formula"
    defense_stat: FIRE_RESIST
    effectiveness:
      vs_ice: 2.0               # 克冰
      vs_water: 0.5             # 弱水
```

### 连击与连段系统

```yaml
combo_system:
  enabled: true
  
  # 连击窗口时间（毫秒）
  combo_window_ms: 2000
  
  # 连击等级
  tiers:
    - level: 1
      hits_required: 2
      bonus_damage: 1.1          # 10% 伤害提升
      visual_effect: "COMBO_1"
      
    - level: 2
      hits_required: 4
      bonus_damage: 1.25
      visual_effect: "COMBO_2"
      
    - level: 3
      hits_required: 6
      bonus_damage: 1.5
      visual_effect: "COMBO_3"
      
    - level: MAX
      hits_required: 10
      bonus_damage: 2.0
      visual_effect: "COMBO_MAX"
      
  # 连击重置条件
  reset_conditions:
    - type: timeout
      duration_ms: 2000
      
    - type: hit_by_other
      value: true
      
    - type: switch_target
      value: true
```

### 伤害统计与分析

```java
// 获取伤害统计管理器
DamageStatsManager stats = EmakiAttributeApi.getDamageStatsManager();

// 记录一次伤害
stats.recordDamage(
    attacker.getUniqueId(),
    defender.getUniqueId(),
    finalDamage,
    damageType,
    System.currentTimeMillis()
);

// 获取玩家总输出
PlayerDamageStats playerStats = stats.getPlayerStats(player.getUniqueId());
System.out.println("总伤害: " + playerStats.getTotalDamageDealt());
System.out.println("最大单次: " + playerStats.getMaxSingleHit());
System.out.println("暴击次数: " + playerStats.getCritCount());

// 获取排行榜
List<PlayerDamageStats> leaderboard = stats.getLeaderboard(10, TimeRange.HOUR);
```

---

## 性能优化建议

### 1. 缓存策略

```yaml
damage_engine:
  cache:
    # 属性缓存（避免重复扫描 PDC）
    attribute_cache:
      enabled: true
      ttl_seconds: 60       # 缓存 60 秒
      max_size_per_player: 100
      
    # 公式缓存
    formula_cache:
      enabled: true
      max_cached_formulas: 50
      
    # 结果缓存（相同输入不重复计算）
    result_cache:
      enabled: false        # 默认关闭（伤害变化频繁）
      ttl_seconds: 5
```

### 2. 异步预处理

```java
// 对于预期会发生的战斗（如 Boss 战），可以预计算属性
PrecomputationTask task = engine.precomputeForEntities(boss, attackers);

// 当实际发生战斗时直接使用缓存的结果
task.getResultAsync().thenAccept(cache -> {
    engine.applyPrecomputedCache(cache);
});
```

### 3. 批量处理

```java
// 批量计算多个目标的伤害（如范围技能）
List<Entity> targets = getTargetsInRadius(center, radius);
Map<Entity, Double> damages = engine.batchCalculate(
    attacker,
    targets,
    baseDamage,
    damageType
);
```

---

## 故障排查

### 常见问题

**1. 伤害始终为 0 或 1**

```yaml
# 可能原因：
# 1. min_damage 设置过高
# 2. 公式错误导致负数被截断
# 3. 属性未正确加载

# 排查步骤：
# 1. 检查 /emakiattr debug damage <target>
# 2. 查看 logs/damage_engine.log
# 3. 确认属性是否正确写入 PDC
```

**2. 性能问题导致 TPS 下降**

```yaml
# 可能原因：
# 1. 公式过于复杂
# 2. 未启用缓存
# 3. 大量实体同时战斗

# 解决方案：
# 1. 简化公式或启用公式缓存
# 2. 启用 attribute_cache
# 3. 限制同时计算的实体数量
```

**3. 伤害不正确**

```yaml
# 可能原因：
# 1. 优先级冲突（其他插件也修改伤害）
# 2. 过滤器排除了当前情况
# 3. 修正器叠加异常

# 解决方案：
# 1. 检查 EmakiAttribute 的 EventPriority
# 2. 检查 filter 配置
# 3. 开启日志查看每步计算过程
```

### 调试命令

```bash
# 显示目标详细属性
/emakiattr debug attributes <player>

# 模拟伤害计算
/emakiattr debug simulate-damage <attacker> <defender>

# 显示伤害引擎状态
/emakiattr debug engine-status

# 刷新属性缓存
/emakiattr refresh cache <player>
```

---

## 相关文档

- [属性系统](./EmakiAttribute-Attribute-System.md)
- [资源包](./EmakiAttribute-Resources.md)
- [Forge 品质系统](./EmakiForge-Quality-System.md)
