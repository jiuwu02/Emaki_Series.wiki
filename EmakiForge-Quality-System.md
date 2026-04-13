# Forge 品质系统 (Quality System) v3.0.0

品质系统是 EmakiForge v3.0.0 的**核心随机性机制**，为锻造产出提供品质等级划分。不同品质等级决定物品的属性加成倍率、特殊效果和视觉表现。

## 系统架构

```mermaid
graph TB
    subgraph 触发层["锻造触发"]
        FORGE_START["开始锻造"]
        ROLL["品质掷骰"]
    end

    subgraph 品质等级["Quality Tiers (5级)"]
        COMMON["普通<br/>COMMON"]
        UNCOMMON["优秀<br/>UNCOMMON"]
        RARE["稀有<br/>RARE"]
        EPIC["史诗<br/>EPIC"]
        LEGENDARY["传说<br/>LEGENDARY"]
    end

    subgraph 计算层["概率计算"]
        BASE_RATE["基础概率"]
        MODIFIER["概率修正器"]
        PITY["保底系统"]
        LUCK["幸运影响"]
    end

    subgraph 输出层["品质效果"]
        MULTIPLIER["属性倍率"]
        EFFECTS["特殊效果"]
        VISUAL["视觉表现"]
        NAME["名称前缀"]
    end

    FORGE_START --> ROLL
    ROLL --> BASE_RATE & MODIFIER & PITY & LUCK
    BASE_RATE & MODIFIER & PITY & LUCK --> COMMON & UNCOMMON & RARE & EPIC & LEGENDARY
    COMMON & UNCOMMON & RARE & EPIC & LEGENDARY --> MULTIPLIER & EFFECTS & VISUAL & NAME
```

### 核心特性

- **5 级品质体系** - 普通/优秀/稀有/史诗/传说
- **可配置概率** - 每个等级独立配置基础概率
- **保底机制** - 连续低品质后提升高品质概率
- **幸运影响** - 玩家幸运属性影响品质结果
- **品质倍率** - 不同品质对应不同的属性倍率
- **视觉效果** - 品质对应的名称颜色和发光效果

---

## 品质等级定义

### 默认品质配置

```yaml
quality:
  enabled: true
  
  # 品质等级定义
  tiers:
    common:                    # 普通（1级）
      id: 1
      name: "<white>普通</white>"
      name_prefix: ""          # 无前缀
      color: "<white>"
      hex_color: "#FFFFFF"
      chance: 50.0             # 基础概率 50%
      multiplier: 1.0           # 属性倍率 100%
      glow: false               # 不发光
      special_effects: []       # 无特殊效果
      
    uncommon:                  # 优秀（2级）
      id: 2
      name: "<green>优秀</green>"
      name_prefix: "<green>【优秀】</green> "
      color: "<green>"
      hex_color: "#55FF55"
      chance: 25.0             # 基础概率 25%
      multiplier: 1.2           # 属性倍率 120%
      glow: false
      special_effects: []
      
    rare:                      # 稀有（3级）
      id: 3
      name: "<aqua>稀有</aqua>"
      name_prefix: "<aqua>【稀有】</aqua> "
      color: "<aqua>"
      hex_color: "#55FFFF"
      chance: 15.0             # 基础概率 15%
      multiplier: 1.5           # 属性倍率 150%
      glow: true                # 发光
      glow_color: "#55FFFF"
      special_effects:
        - "bonus_attribute"     # 额外属性槽位 +1
        
    epic:                      # 史诗（4级）
      id: 4
      name: "<light_purple>史诗</light_purple>"
      name_prefix: "<light_purple>【史诗】</light_purple> "
      color: "<light_purple>"
      hex_color: "#AA00FF"
      chance: 8.0              # 基础概率 8%
      multiplier: 2.0           # 属性倍率 200%
      glow: true
      glow_color: "#AA00FF"
      special_effects:
        - "bonus_attribute"     # 额外属性槽位 +2
        - "random_enchant"      # 随机附魔
        
    legendary:                 # 传说（5级）
      id: 5
      name: "<gold>传说</gold>"
      name_prefix: "<gold>【✦传说✦】</gold> "
      color: "<gold>"
      hex_color: "#FFAA00"
      chance: 2.0              # 基础概率 2%
      multiplier: 3.0           # 属性倍率 300%
      glow: true
      glow_color: "#FFAA00"
      animation: PULSE          # 脉冲动画
      special_effects:
        - "bonus_attribute"     # 额外属性槽位 +3
        - "random_enchant"      # 随机高级附魔
        - "unique_skill"        # 唯一技能
```

### 品质对比表

| 等级 | 名称 | 颜色 | 基础概率 | 属性倍率 | 发光 | 特殊效果 |
| ---- | ---- | ---- | -------- | -------- | ---- | -------- |
| 1 | 普通 | 白色 | 50.0% | 1.0x | ❌ | 无 |
| 2 | 优秀 | 绿色 | 25.0% | 1.2x | ❌ | 无 |
| 3 | 稀有 | 青色 | 15.0% | 1.5x | ✅ | +1 属性槽 |
| 4 | 史诗 | 紫色 | 8.0% | 2.0x | ✅ | +2 属性槽, 附魔 |
| 5 | 传说 | 金色 | 2.0% | 3.0x | ✅ | +3 属性槽, 高级附魔, 技能 |

---

## 概率计算系统

### 基础概率

每个品质等级有独立的基础概率：

```yaml
quality:
  calculation:
    # 概率模式
    mode: WEIGHTED_RANDOM       # WEIGHTED_RANDOM / CASCADING / FIXED
    
    # 权重随机模式（默认）
    weighted_random:
      # 各品质权重（不需要总和为100）
      weights:
        common: 5000            # 实际概率 = weight / total_weight * 100
        uncommon: 2500
        rare: 1500
        epic: 800
        legendary: 200
        # 总权重 = 12000
        # 实际概率：common = 41.7%, uncommon = 20.8%, ...
        
    # 级联模式（从高到低依次判定）
    cascading:
      order:
        - legendary             # 先判断是否传说 (2%)
        - epic                  # 再判断是否史诗 (8%)
        - rare                  # ...
        - uncommon
        - common                # 最后才是普通
```

### 保底系统 (Pity System)

防止玩家连续获得低品质物品：

```yaml
quality:
  pity_system:
    enabled: true
    
    # 追踪的连续次数
    track_consecutive:
      below_rare: true          # 追踪连续低于稀有的次数
      below_epic: true          # 追踪连续低于史诗的次数
      
    # 保底规则
    rules:
      # 规则1：连续 10 次没有稀有+，下次必定稀有+
      - id: "pity_rare"
        trigger:
          consecutive_below_tier: rare     # 连续低于稀有
          count: 10                         # 10 次
        guarantee:
          min_tier: rare                     # 保证至少稀有
          bonus_chance: 0.2                  # 额外 20% 概率提升到更高品质
          
      # 规则2：连续 25 次没有史诗+，下次必定史诗+
      - id: "pity_epic"
        trigger:
          consecutive_below_tier: epic
          count: 25
        guarantee:
          min_tier: epic
          bonus_chance: 0.15
          
      # 规则3：连续 50 次没有传说，下次必定传说
      - id: "pity_legendary"
        trigger:
          consecutive_below_tier: legendary
          count: 50
        guarantee:
          min_tier: legendary
          
    # 重置条件
    reset_on:
      success: true              # 获得目标品质后重置计数
      tier_upgrade: true         # 获得更高品质也重置
```

### 幸运影响

玩家的幸运属性可以影响品质概率：

```yaml
quality:
  luck_influence:
    enabled: true
    attribute_key: "LUK"        # 使用哪个属性
    
    # 影响方式
    mode: BONUS_WEIGHT           # BONUS_WEIGHT / BONUS_CHANCE / TIER_SHIFT
    
    # 权重加成模式
    bonus_weight:
      per_point: 10              # 每点幸运增加的权重
      max_bonus: 500             # 最大额外权重（上限）
      
      # 只影响高品质
      target_tiers:
        - rare
        - epic
        - legendary
        
    # 概率加成模式
    bonus_chance:
      legendary_per_10_luk: 0.01   # 每 10 点幸运 +1% 传说概率
      epic_per_5_luk: 0.02         # 每 5 点幸运 +2% 史诗概率
      maxLegendaryChance: 15.0     # 最大传说概率上限 15%
```

**示例计算：**

```
玩家幸运值：50
- 传说基础概率：2.0%
- 幸运加成：(50 / 10) * 1% = +5.0%
- 最终传说概率：min(2.0% + 5.0%, 15.0%) = 7.0%

史诗基础概率：8.0%
- 幸运加成：(50 / 5) * 2% = +20.0%（超过上限）
- 最终史诗概率：8.0% + 15.0%(上限) = 23.0%
```

---

## 配置详解

### config.yml 主配置

```yaml
forge:
  quality:
    # 全局开关
    enabled: true
    
    # 是否在物品名中显示品质前缀
    show_name_prefix: true
    
    # 是否应用属性倍率
    apply_multiplier: true
    
    # 品质影响的效果列表
    affects:
      - attributes               # 属性值按倍率调整
      - enchant_level            # 附魔等级调整
      - durability_max           # 耐久度上限调整
      - sell_price               # 出售价格调整
      
    # 品质显示格式
    display_format:
      lore_template: |
        <gray>品质: %quality_name%</gray>
        <gray>属性倍率: <green>x%.1f</green></gray>
        
    # 品质变化时执行的动作
    on_quality_roll:
      actions:
        legendary:
          - 'broadcast text="<gold>✦ ✦ ✦ 玩家 %player_name% 锻造出了传说品质! ✦ ✦ ✦</gold>"'
          - 'playsound sound=entity.dragon.growl volume=1.5 pitch=0.8'
          - 'firework type=STAR colors=FFAA00'
          
        epic:
          - 'sendmessage text="<light_purple>★ 史诗品质!</light_purple>" scope=RADIUS radius=20'
          - 'playsound sound=ui.toast.challenge_complete volume=1.2 pitch=1.3'
          
        rare:
          - 'sendmessage text="<aqua>★ 稀有品质!</aqua>"'
          - 'playsound sound=entity.player.levelup volume=1.0 pitch=1.2'
```

---

## API 使用

### 手动触发品质判定

```java
// 获取 QualityManager
QualityManager qualityManager = EmakiForgeApi.getQualityManager();

// 基本品质判定
Player player = ...;
QualityResult result = qualityManager.roll(player);

QualityTier tier = result.getTier();           // 品质等级
double multiplier = result.getMultiplier();    // 属性倍率
boolean isPity = result.isPityTriggered();     // 是否触发了保底

// 应用品质到物品
ItemStack item = ...;
qualityManager.applyQuality(item, result);

// 带权重的判定（配方可以指定权重修正）
QualityRollContext context = QualityRollContext.builder()
    .player(player)
    .recipeId("epic_sword_forge")
    .baseWeightModifier(1.5)       // 此配方 1.5 倍权重（更容易出好品质）
    .luckBonus(20)                 // 额外 20 点幸运
    .build();
    
QualityResult customResult = qualityManager.roll(context);
```

### 自定义品质规则

```java
// 注册自定义品质规则
qualityManager.registerRule("custom_event_rule", new QualityRule() {
    
    @Override
    public QualityTier modifyRoll(QualityRollContext context, QualityTier original) {
        Player player = context.getPlayer();
        
        // 示例：VIP 玩家有更高概率出高品质
        if (player.hasPermission("emaki.vip")) {
            double random = Math.random();
            
            if (random < 0.1) {  // 10% 概率直接传说
                return QualityTier.LEGENDARY;
            } else if (random < 0.3) {  // 20% 概率至少史诗
                return QualityTier.EPIC;
            }
        }
        
        return original;  // 否则保持原结果
    }
    
    @Override
    public int getPriority() {
        return 100;  // 执行优先级
    }
});
```

### 监听品质事件

```java
@EventHandler
public void onQualityDetermine(EmakiQualityDetermineEvent event) {
    // 品质刚确定但还未应用，可修改
    
    if (event.getPlayer().hasPermission("admin.quality")) {
        // 强制传说品质（管理员测试用）
        event.setTier(QualityTier.LEGENDARY);
    }
}

@EventHandler
public void onQualityApplied(EmakiQualityAppliedEvent event) {
    // 品质已应用到物品
    
    QualityTier tier = event.getTier();
    ItemStack item = event.getItem();
    
    if (tier == QualityTier.LEGENDARY) {
        // 记录传说物品产出日志
        logLegendaryItem(event.getPlayer(), item);
        
        // 发送全服公告
        Bukkit.broadcast(
            Component.text("【锻造】", NamedTextColor.GOLD)
                .append(Component.text(event.getPlayer().getName(), NamedTextColor.YELLOW))
                .append(Component.text(" 锻造出了 ", NamedTextColor.WHITE))
                .append(Component.text("传说", NamedTextColor.GOLD))
                .append(Component.text(" 品质的 ", NamedTextColor.WHITE))
                .append(Component.text(item.displayName(), NamedTextColor.GOLD))
        );
    }
}
```

---

## 高级功能

### 动态品质概率

根据游戏内事件动态调整品质概率：

```yaml
quality:
  dynamic_rates:
    enabled: true
    
    # 活动期间概率翻倍
    events:
      forge_festival:
        enabled: false              # 通过命令启用
        modifier:
          legendary: 2.0            # 传说概率 x2
          epic: 1.5                 # 史诗概率 x1.5
        duration_minutes: 60        # 持续 1 小时
        
    # 根据服务器在线人数调整
    online_players:
      thresholds:
        - min: 50                   # 50 人以上
          modifier:
            legendary: 1.5
            epic: 1.2
            
        - min: 100                  # 100 人以上
          modifier:
            legendary: 2.0
            epic: 1.5
            
    # 特定时间段调整
    time_based:
      weekend_bonus:                # 周末加成
        days: [SATURDAY, SUNDAY]
        start_hour: 12
        end_hour: 23
        modifier:
          all_tiers: 1.2            # 所有品质概率 +20%
```

### 品质继承与升级

当对已有品质的物品再次锻造时：

```yaml
quality:
  inheritance:
    enabled: true
    
    # 继承规则
    rules:
      # 规则1：品质不会降低
      no_downgrade:
        enabled: true
        description: "新品质 >= 旧品质"
        
      # 规则2：有概率升级
      upgrade_chance:
        base_chance: 0.1            # 基础 10% 升级概率
        tier_bonus:
          common_to_uncommon: 0.1   # 普→优 +10%
          uncommon_to_rare: 0.08    # 优→稀 +8%
          rare_to_epic: 0.05        # 稀→史 +5%
          epic_to_legendary: 0.02   # 史→传 +2%
          
      # 规则3：高品质物品再锻造有额外加成
      high_quality_reforge:
        min_tier: epic
        bonus_weight: 1.5           # 1.5 倍权重
        guarantee_same_tier: true   # 至少保持相同品质
```

### 品质统计与分析

```java
// 获取品质统计管理器
QualityStatsManager stats = EmakiForgeApi.getQualityStatsManager();

// 查询某玩家的品质历史
PlayerQualityHistory history = stats.getPlayerHistory(playerUUID);
System.out.println("总锻造次数: " + history.getTotalRolls());
System.out.println("传说次数: " + history.getTierCount(QualityTier.LEGENDARY));
System.out.println("传说概率: " + history.getActualRate(QualityTier.LEGENDARY) + "%");

// 全服统计
ServerQualityStats serverStats = stats.getServerStats(TimeRange.DAY);
System.out.println("今日总锻造: " + serverStats.getTotalRolls());
System.out.println("今日产出传说: " + serverStats.getTierCount(QualityTier.LEGENDARY));

// 品质排行榜
List<QualityLeaderboardEntry> leaderboard = stats.getLeaderboard(
    QualityTier.LEGENDARY,
    10,
    TimeRange.WEEK
);
```

---

## 故障排查

### 常见问题

**1. 品质概率不正确**

```yaml
# 可能原因：
# 1. 权重未归一化或配置错误
# 2. 多个规则冲突
# 3. 缓存了旧的配置

# 排查步骤：
/emakiforge debug quality-probabilities
/emakiforge debug quality-stats <player>
```

**2. 保底未触发**

```yaml
# 可能原因：
# 1. 保底系统未启用
# 2. 追踪的连续次数被重置
# 3. 条件不满足

# 排查命令：
/emakiforge debug pity-status <player>
```

**3. 品质未正确应用到物品**

```yaml
# 可能原因：
# 1. apply_multiplier 未启用
# 2. 物品类型不支持
# 3. 其他插件覆盖了 Lore

# 排查步骤：
/emakiforge debug inspect-item [手持]
```

### 调试命令

```bash
# 模拟品质掷骰（测试用）
/emakiforge debug roll-quality [player] [count]

# 显示当前品质配置
/emakiforge debug quality-config

# 重置某玩家的保底计数
/emakiforge debug reset-pity <player>

# 导出品质统计数据
/emakiforge debug export-quality-stats <file>
```

---

## 相关文档

- [Forge 配方](./EmakiForge-Recipes.md)
- [Forge GUI](./EmakiForge-GUI-System.md)
- [Attribute 属性系统](./EmakiAttribute-Attribute-System.md)
