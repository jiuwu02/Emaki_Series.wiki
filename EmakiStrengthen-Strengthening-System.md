# Strengthen 强化系统 v3.0.0

EmakiStrengthen 的**强化系统**是核心功能，允许玩家通过消耗材料和货币来提升装备属性。它支持多级强化、成功率递减、失败惩罚、保底机制等完整 RPG 强化体验。

## 系统架构

```mermaid
graph TB
    subgraph 输入["输入层"]
        ITEM["装备物品"]
        MATERIALS["强化材料"]
        CURRENCY["游戏币/点券"]
        EXP["经验值"]
    end
    
    subgraph 验证["验证系统"]
        LEVEL_CHECK["等级检查"]
        REQ_CHECK["需求检查"]
        LIMIT_CHECK["上限检查"]
        COOLDOWN["冷却检查"]
    end
    
    subgraph 核心["强化引擎"]
        CALC["成功率计算"]
        ROLL["随机判定"]
        SUCCESS["成功处理"]
        FAIL["失败处理"]
    end
    
    subgraph 结果["结果处理"]
        ATTR_UP["属性提升"]
        LEVEL_UP["等级+1"]
        PENALTY["失败惩罚"]
        DOWNGRADE["降级"]
        BREAK["损坏"]
    end
    
    subgraph 保底["保底系统"]
        TRACKER["连续失败追踪"]
        PITY["保底触发"]
        COMPENSATE["补偿奖励"]
    end
    
    ITEM & MATERIALS & CURRENCY & EXP --> LEVEL_CHECK & REQ_CHECK & LIMIT_CHECK & COOLDOWN
    LEVEL_CHECK & REQ_CHECK & LIMIT_CHECK & COOLDOWN --> CALC
    CALC --> ROLL
    ROLL --> |"成功"| SUCCESS
    ROLL --> |"失败"| FAIL
    SUCCESS --> ATTR_UP & LEVEL_UP
    FAIL --> PENALTY
    PENALTY --> |"可能降级"| DOWNGRADE
    PENALTY --> |"可能损坏"| BREAK
    FAIL --> TRACKER
    TRACKER --> PITY
    PITY --> COMPENSATE
```

### 核心特性

- **多级强化** - 支持最高 20 级（可配置）
- **递减成功率** - 等级越高，成功率越低（经典 RPG 模式）
- **失败惩罚** - 可配置降级、损坏、材料损失等
- **保底机制** - 连续失败后提高成功率或必定成功
- **属性成长曲线** - 每级属性提升量可自定义
- **安全锁** - 可锁定装备防止意外强化
- **强化历史** - 记录每次强化的详细日志

---

## 配置结构

### 主配置文件 (config.yml)

```yaml
# EmakiStrengthen/config.yml

# === 基础设置 ===
strengthen:
  # 是否启用强化功能
  enabled: true
  
  # 最大强化等级
  max_level: 20
  
  # 初始等级（新装备的默认等级）
  initial_level: 0
  
  # 是否显示强化等级在物品名前缀
  show_level_prefix: true
  
  # 前缀格式（%level% = 当前等级）
  level_prefix_format: "<gold>[+%level%]</gold> "

# === 成功率配置 ===
success_rate:
  # 基础成功率（1级时的成功率）
  base_rate: 95.0                    # 95%
  
  # 递减模式：LINEAR / EXPONENTIAL / CUSTOM
  decay_mode: LINEAR                 # 线性递减
  
  # 线性模式参数
  linear:
    decay_per_level: 3.5             # 每级降低 3.5%
    
  # 指数模式参数（如果使用指数）
  exponential:
    base: 0.95                        # 每级乘以 0.95
    
  # 自定义模式（直接指定每级的成功率）
  custom_rates:
    0: 100.0                          # +0 → +1: 100%
    1: 95.0                           # +1 → +2: 95%
    2: 90.0                           # +2 → +3: 90%
    3: 85.0                           # +3 → +4: 85%
    4: 80.0                           # +4 → +5: 80%
    5: 72.0                           # +5 → +6: 72%
    6: 64.0                           # +6 → +7: 64%
    7: 55.0                           # +7 → +8: 55%
    8: 45.0                           # +8 → +9: 45%
    9: 35.0                           # +9 → +10: 35%
    10: 25.0                          # +10 → +11: 25%
    11: 18.0                          # +11 → +12: 18%
    12: 12.0                          # +12 → +13: 12%
    13: 8.0                           # +13 → +14: 8%
    14: 5.0                           # +14 → +15: 5%
    15: 3.0                           # +15 → +16: 3%
    16: 2.0                           # +16 → +17: 2%
    17: 1.0                           # +17 → +18: 1%
    18: 0.5                           # +18 → +19: 0.5%
    19: 0.25                          # +19 → +20: 0.25%

# === 失败惩罚配置 ===
failure:
  # 失败时是否消耗材料
  consume_materials_on_fail: true     # 是
  
  # 失败时是否消耗货币
  consume_currency_on_fail: true      # 是
  
  # 降级概率（0 = 不降级）
  downgrade_chance: 30.0              # 30% 概率降 1 级
  
  # 最大降级数
  max_downgrade_levels: 1            # 最多降 1 级
  
  # 损坏概率（0 = 不损坏）
  break_chance: 0.0                   # 默认不损坏
  
  # 损坏后的处理
  on_break:
    mode: RESET_TO_0                  # RESET_TO_0 / DESTROY_ITEM / DROP_TO_LEVEL_1
    return_materials: false           # 是否返还部分材料
    
  # 安全保护等级（低于此等级不会触发严重惩罚）
  safe_threshold: 5                   # +5 以下安全

# === 保底系统 ===
pity_system:
  enabled: true
  
  # 追踪连续失败次数
  track_consecutive_fails: true
  
  # 保底规则
  rules:
    # 规则1：连续 3 次失败后，下次成功率 +10%
    - id: "pity_boost"
      trigger:
        consecutive_fails: 3
      effect:
        type: RATE_BOOST
        value: 10.0                   # 提升 10%
        reset_on_success: true
        
    # 规则2：连续 5 次失败后，下次必定成功
    - id: "pity_guarantee"
      trigger:
        consecutive_fails: 5
      effect:
        type: GUARANTEE_SUCCESS       # 必定成功
        reset_on_success: true
        
    # 规则3：累计失败 10 次，发放补偿
    - id: "pity_compensation"
      trigger:
        total_fails: 10
      effect:
        type: GIVE_COMPENSATION
        compensation:
          item: "minecraft:NETHER_STAR"
          amount: 1
          message: "<yellow>✦ 连续强化失败补偿已发送到您的邮箱 ✦</yellow>"

# === 属性成长配置 ===
attribute_growth:
  # 成长模式：FIXED / PERCENTAGE / CURVE
  mode: CURVE                         # 使用成长曲线
  
  # 固定值模式（每级增加固定数值）
  fixed:
    ATK: 5                            # 每级 +5 攻击力
    DEF: 3                            # 每级 +3 防御力
    MATK: 4                           # 每级 +4 魔攻
    
  # 百分比模式（基于基础属性的百分比）
  percentage:
    base_percentage: 5.0              # 每级 +5% 基础属性
    
  # 曲线模式（更灵活的成长配置）
  curve:
    # 不同等级段的成长倍率
    segments:
      - min_level: 0
        max_level: 5
        multiplier: 1.0               # 低等级段正常成长
      - min_level: 6
        max_level: 10
        multiplier: 1.2               # 中等级段加速成长
      - min_level: 11
        max_level: 15
        multiplier: 1.5               # 高等级段更快成长
      - min_level: 16
        max_level: 20
        multiplier: 2.0               # 顶级段最大成长
      
    # 各属性的基础成长值
    base_growth:
      ATK: 4.0
      DEF: 2.5
      MATK: 3.5
      MDEF: 2.5
      HP: 50.0
      CRIT_CHANCE: 0.005              # 0.5%/级
      CRIT_DMG: 0.02                  # 2%/级

# === 材料与费用配置 ===
costs:
  # 货币消耗
  currency:
    enabled: true
    type: VAULT                       # VAULT / PLAYERPOINTS / CUSTOM
    formula: "%level% * 1000"         # 公式：等级 x 1000
    
  # 经验消耗
  experience:
    enabled: false
    levels_per_strengthen: 1          # 每次消耗 1 等级
    
  # 材料消耗（从配方读取或使用默认）
  materials:
    use_recipe: true                  # 优先使用配方定义的材料
    
    # 如果没有配方，使用默认材料
    default_materials:
      - item: "minecraft:IRON_INGOT"
        amount_formula: "%level% * 2 + 1"   # 等级x2+1 个
      - item: "minecraft:LAPIS_LAZULI"
        amount_formula: "%level% + 1"

# === 显示与通知 ===
display:
  # 物品名称显示
  name_format: "%prefix%%original_name%"
  
  # Lore 显示强化信息
  lore_format:
    - ""
    - "<gray>强化等级: <gold>+%level%</gold></gray>"
    - "<gray>下一级成功率: <yellow>%next_success_rate%%</yellow></gray>"
    - "<gray>下级属性提升:</gray>"
    - "  <green>+ATK %atk_growth%</green>"
    - "  <green>+DEF %def_growth%</green>"
    
  # 动画效果
  animations:
    success:
      sound: "entity.player.levelup"
      particle: TOTEM_OF_UNDYING
      message: "<green><bold>✓ 强化成功! (+%new_level%)</bold></green>"
      
    fail:
      sound: "entity.villager.no"
      message: "<red><bold>✗ 强化失败...</bold></red>"
      
    downgrade:
      sound: "item.shield.break"
      message: "<red><bold>↓ 装备降级至 +%new_level%</bold></red>"
      
    pity_trigger:
      sound: "block.bell.use"
      message: "<gold><bold>✦ 保底触发! 下次强化必定成功 ✦</bold></gold>"

# === 限制与权限 ===
restrictions:
  # 等级限制
  player_level_requirement:
    enabled: false
    formula: "%strengthen_target_level% * 2"  # 目标等级 x 2 的玩家等级
    
  # 权限要求
  permissions:
    use: "emakistrengthen.use"        # 基础使用权限
    bypass_limits: "emakistrengthen.admin"  # 绕过所有限制
    
  # 世界限制
  worlds:
    blacklist:
      - "world_creative"
      - "world_pvp_arena"
      
  # 冷却时间
  cooldown:
    per_item_seconds: 0               # 单物品冷却（秒）
    global_seconds: 0                 # 全局冷却
```

---

## 强化流程详解

### 完整流程图

```mermaid
flowchart TD
    START(["玩家开始强化"]) --> CHECK{检查前置条件}
    
    CHECK --> |"不满足"| FAIL_PRE["<red>提示缺少条件</red>"]
    CHECK --> |"满足"| VALIDATE{验证输入}
    
    VALIDATE --> |"无效"| FAIL_VAL["<red>无效输入</red>"]
    VALIDATE --> |"有效"| CALC_RATE["计算成功率"]
    
    CALC_RATE --> APPLY_MODIFIERS["应用修正"]
    APPLY_MODIFIERS --> ROLL{"随机判定<br/>成功率: X%"}
    
    ROLL --> |"成功 ✓"| SUCCESS["执行成功逻辑"]
    ROLL --> |"失败 ✗"| FAIL_HANDLE["执行失败逻辑"]
    
    SUCCESS --> UPDATE_ATTR["更新属性"]
    UPDATE_ATTR --> LEVEL_UP["等级 +1"]
    LEVEL_UP --> EFFECTS["播放特效"]
    EFFECTS --> LOG["记录日志"]
    LOG --> NOTIFY["通知玩家"]
    NOTIFY --> END_SUCCESS(["<green>完成</green>"])
    
    FAIL_HANDLE --> CHECK_PITY{检查保底}
    CHECK_PITY --> |"触发保底"| PITY_EFFECT["应用保底效果"]
    CHECK_PITY --> |"未触发"| NORMAL_FAIL["正常失败"]
    
    PITY_EFFECT --> CHECK_PENALTY{失败惩罚?}
    NORMAL_FAIL --> CHECK_PENALTY
    
    CHECK_PENALTY --> |"降级"| DOWNGRADE["降低等级"]
    CHECK_PENALTY --> |"损坏"| BREAK_ITEM["装备损坏"]
    CHECK_PENALTY --> |"无"| SIMPLE_FAIL["仅消耗材料"]
    
    DOWNGRADE --> CONSUME["消耗资源"]
    BREAK_ITEM --> CONSUME
    SIMPLE_FAIL --> CONSUME
    
    CONSUME --> TRACK_FAIL["记录失败次数"]
    TRACK_FAIL --> END_FAIL(["<red>完成</red>"])
    
    style START fill:#2d5a27,color:#fff
    style END_SUCCESS fill:#2d5a27,color:#fff
    style END_FAIL fill:#5a2d2d,color:#fff
    style FAIL_PRE fill:#5a2d2d,color:#fff
    style FAIL_VAL fill:#5a2d2d,color:#fff
```

### 关键步骤说明

#### 1. 前置条件检查

```java
public ValidationResult validateStrengthen(Player player, ItemStack item, int targetLevel) {
    List<String> errors = new ArrayList<>();
    
    // 检查物品是否可强化
    if (!isStrengthenable(item)) {
        errors.add("此物品无法被强化");
    }
    
    // 检查当前等级
    int currentLevel = getLevel(item);
    if (currentLevel >= config.getMaxLevel()) {
        errors.add("已达最高强化等级");
    }
    
    // 检查目标等级是否合法
    if (targetLevel != currentLevel + 1) {
        errors.add("只能逐级强化");
    }
    
    // 检查材料
    MaterialResult materials = checkMaterials(player, targetLevel);
    if (!materials.hasEnough()) {
        errors.add("材料不足: " + materials.getMissing());
    }
    
    // 检查货币
    CurrencyResult currency = checkCurrency(player, targetLevel);
    if (!currency.hasEnough()) {
        errors.add("货币不足: 需要 " + currency.getRequired());
    }
    
    // 检查权限
    if (!player.hasPermission(config.getUsePermission())) {
        errors.add("没有强化权限");
    }
    
    // 检查冷却
    if (isOnCooldown(player, item)) {
        errors.add("冷却中");
    }
    
    return errors.isEmpty() 
        ? ValidationResult.success()
        : ValidationResult.fail(errors);
}
```

#### 2. 成功率计算

```java
public double calculateSuccessRate(int currentLevel) {
    double rate;
    
    switch (config.getDecayMode()) {
        case LINEAR:
            rate = config.getBaseRate() - (currentLevel * config.getDecayPerLevel());
            break;
            
        case EXPONENTIAL:
            rate = config.getBaseRate() * Math.pow(config.getExponentialBase(), currentLevel);
            break;
            
        case CUSTOM:
            rate = config.getCustomRate(currentLevel);
            break;
            
        default:
            rate = config.getBaseRate();
    }
    
    // 应用保底加成
    rate = applyPityBoost(player, rate);
    
    // 应用 VIP 加成（如果有）
    rate = applyVipBonus(player, rate);
    
    // 限制范围 [0%, 100%]
    return Math.max(0, Math.min(100, rate));
}
```

#### 3. 属性更新

```java
public void applyAttributeGrowth(ItemStack item, int oldLevel, int newLevel) {
    for (int level = oldLevel; level < newLevel; level++) {
        Map<String, Double> growth = calculateGrowthForLevel(level);
        
        growth.forEach((attrKey, growthValue) -> {
            double currentValue = attributeApi.getAttribute(item, attrKey);
            double newValue = currentValue + growthValue;
            
            attributeApi.setAttribute(item, attrKey, newValue);
        });
    }
    
    // 更新强化等级标记
    setLevel(item, newLevel);
    
    // 更新物品名称和 Lore
    updateItemDisplay(item);
}
```

---

## API 使用

### 执行强化

```java
// 获取 API
StrengthenApi api = EmakiStrengthenApi.getInstance();

// 方式1：简单强化（自动检测并消耗资源）
StrengthenResult result = api.strengthen(
    player,           // 玩家
    swordItem,        // 要强化的物品
    null              // 使用默认配方（可选指定特定配方）
);

if (result.isSuccess()) {
    player.sendMessage("<green>强化成功! 当前等级: +" + result.getNewLevel() + "</green>");
} else {
    player.sendMessage("<red>强化失败: " + result.getFailReason() + "</red>");
}

// 方式2：预览强化结果（不实际执行）
PreviewResult preview = api.previewStrengthen(swordItem, player);
player.sendMessage(String.format(
    "下一级成功率: %.1f%% | 属性提升: %s",
    preview.getSuccessRate(),
    preview.getAttributeGrowthSummary()
));
```

### 监听事件

```java
@EventHandler(priority = EventPriority.HIGH)
public void onStrengthenStart(EmakiStrengthenStartEvent event) {
    Player player = event.getPlayer();
    int targetLevel = event.getTargetLevel();
    
    // 可以取消或修改
    if (targetLevel > 15 && !player.hasPermission("admin.strengthen")) {
        event.setCancelled(true);
        player.sendMessage("<red>普通玩家最多强化到 +15!</red>");
    }
}

@EventHandler
public void onStrengthenComplete(EmakiStrengthenCompleteEvent event) {
    boolean success = event.isSuccess();
    int oldLevel = event.getOldLevel();
    int newLevel = event.getNewLevel();
    
    if (success) {
        // 触发成就
        AchievementManager.checkAchievement(
            event.getPlayer(), 
            "strengthen_" + newLevel
        );
        
        // 广播高等级强化
        if (newLevel >= 15) {
            Bukkit.broadcast(MiniMessage.miniMessage().deserialize(
                "<gold>✦ <player> 将装备强化到了 +" + newLevel + "! ✦</gold>",
                TagResolver.resolver("player", event.getPlayer().name())
            ));
        }
    } else {
        // 处理失败惩罚
        handleFailurePenalty(event);
    }
}

@EventHandler
public void onPityTrigger(EmakiPityTriggerEvent event) {
    Player player = event.getPlayer();
    PityRule rule = event.getRule();
    
    player.sendMessage(MiniMessage.miniMessage().deserialize(
        "<gradient:#FFD700:#FFA500>✦ 保底触发! " + rule.getDescription() + " ✦</gradient>"
    ));
}
```

### 自定义强化规则

```java
// 创建自定义强化规则
StrengthenRule rule = StrengthenRule.builder()
    .id("weapon_rule")
    .name(Component.text("武器强化规则"))
    
    // 适用范围
    .itemFilter(ItemFilter.type(Sword.class))
    
    // 等级设置
    .maxLevel(25)
    
    // 成功率配置
    .successRate(SuccessRateConfig.custom()
        .set(0, 100)
        .set(5, 80)
        .set(10, 50)
        .set(15, 20)
        .set(20, 5)
        .build())
    
    // 失败惩罚
    .failureConfig(FailureConfig.builder()
        .downgradeChance(40)
        .maxDowngrade(2)
        .breakChance(5)
        .safeThreshold(7)
        .build())
    
    // 属性成长
    .growth(AttributeGrowth.curve()
        .segment(0, 5, 1.0)
        .segment(6, 10, 1.3)
        .segment(11, 20, 1.8)
        .segment(21, 25, 2.5)
        .base(ATK, 5.0)
        .base(CRIT_DMG, 0.03)
        .build())
    
    // 费用
    .cost(CostConfig.builder()
        .currency(level -> level * level * 500)
        .material("minecraft:DIAMOND", level -> level)
        .build())
    
    .build();

// 注册规则
api.registerRule(rule);
```

---

## 最佳实践

### 1. 平衡性设计建议

```yaml
# 推荐的成功率曲线设计原则：
# 
# 1. 前 5 级：高成功率（90%-100%），让新手容易上手
# 2. 6-10 级：中等成功率（50%-89%），开始有挑战性
# 3. 11-15 级：较低成功率（20%-49%），需要运气或大量投入
# 4. 16-20 级：极低成功率（1%-19%），顶级玩家的追求
#
# 失败惩罚：
# - 低等级（1-5）：仅消耗材料，不降级
# - 中等级（6-10）：小概率降级
# - 高等级（11+）：较高概率降级，极低概率损坏
```

### 2. 经济平衡

```yaml
# 费用公式建议：
# 
# 费用应该呈指数增长，以控制服务器内的高等级装备数量
# 
# 示例公式：
# - 线性: level * 1000          （太便宜）
# - 平方: level^2 * 500          （推荐）
# - 立方: level^3 * 100          （适合硬核服务器）
# 
# 同时配合：
# - 材料消耗随等级增加
# - 经验消耗作为额外门槛
# - 每日/每周强化次数限制
```

### 3. 数据监控

```java
// 定期收集强化数据用于平衡调整
@EventHandler
public void onStrengthenComplete(EmakiStrengthenCompleteEvent event) {
    // 记录到数据库
    Database.logStrengthenAttempt(
        event.getPlayer().getUniqueId(),
        event.getItemType(),
        event.getOldLevel(),
        event.getNewLevel(),
        event.isSuccess(),
        event.getSuccessRate()
    );
}

// 后台统计命令
/emakistrengthen stats [days]       # 查看 N 天内的统计数据
/emakistrengthen stats top          # 查看强化排行榜
/emakistrengthen stats economy      # 查看经济消耗统计
```

---

## 相关文档

- [Strengthen 配方](./EmakiStrengthen-Recipes.md)
- [Strengthen 工作流](./EmakiStrengthen-Workflow.md)
- [Attribute 属性系统](./EmakiAttribute-Attribute-System.md)
