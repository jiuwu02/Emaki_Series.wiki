# Strengthen 配方系统 (Recipes) v3.0.0

EmakiStrengthen 的**配方系统**定义了不同类型装备的强化规则、材料需求、费用和属性成长。与 Forge 的"替换模型"不同，Strengthen 的配方是在**原物品基础上追加属性**。

## 系统架构

```mermaid
graph TB
    subgraph 定义层["配方定义"]
        YAML["YAML 配置<br/>recipes/*.yml"]
        RULES["强化规则<br/>StrengthenRules"]
    end
    
    subgraph 匹配层["匹配系统"]
        FILTER["物品过滤器"]
        TYPE["装备类型匹配"]
        TIER["品质/等级匹配"]
        CUSTOM["自定义条件"]
    end
    
    subgraph 执行层["强化执行"]
        VALIDATE["验证材料"]
        CALC["计算费用"]
        GROWTH["计算成长"]
        APPLY["应用属性"]
    end
    
    subgraph 输出层["结果处理"]
        UPDATE["更新等级"]
        DISPLAY["更新显示"]
        EFFECT["播放特效"]
        LOG["记录日志"]
    end
    
    YAML --> RULES
    RULES --> FILTER & TYPE & TIER & CUSTOM
    FILTER & TYPE & TIER & CUSTOM --> VALIDATE
    VALIDATE --> CALC
    CALC --> GROWTH
    GROWTH --> APPLY
    APPLY --> UPDATE & DISPLAY & EFFECT & LOG
```

### 核心特性

- **分类规则** - 按装备类型（武器、防具、饰品）定义不同规则
- **动态材料** - 材料数量和类型随等级变化
- **公式化费用** - 使用数学表达式定义费用曲线
- **条件匹配** - 支持复杂的前置条件判断
- **继承与覆盖** - 子规则可继承父规则并覆盖特定设置

---

## 配方结构

### 强化规则模板

```yaml
# recipes/weapon_strengthen.yml
id: weapon_strengthen_rule
name: "<red>武器强化</red>"
description: "适用于所有近战武器的强化规则"
version: "1.0.0"

# 是否启用
enabled: true

# 规则优先级（数字越小优先级越高）
priority: 10

# === 适用范围 ===
target:
  # 物品过滤器（决定哪些物品适用此规则）
  filter:
    types:                          # Minecraft 原生类型
      - SWORD
      - AXE
      - HOE                          # 镰刀类武器
      
    # 自定义标识（PDC 标签等）
    custom_tags:
      - "weapon"
      - "melee"
      
    # 排除列表
    exclude:
      items:
        - "minecraft:WOODEN_SWORD"   # 排除木剑（太弱）
        
  # 品质限制（可选）
  quality:
    min: common                     # 最低品质要求
    max: legendary                  # 最高品质限制
    
  # 等级范围
  level_range:
    min: 0                          # 从 +0 开始
    max: 20                         # 最高 +20

# === 成功率配置 ===
success_rate:
  mode: CUSTOM                      # LINEAR / EXPONENTIAL / CUSTOM
  
  custom_rates:
    0: 100.0                        # +0 → +1: 100%
    1: 95.0
    2: 90.0
    3: 85.0
    4: 80.0
    5: 72.0                         # +5 后开始加速递减
    6: 64.0
    7: 55.0
    8: 45.0
    9: 35.0
    10: 25.0                        # +10 是个坎
    11: 18.0
    12: 12.0
    13: 8.0
    14: 5.0
    15: 3.0
    16: 2.0
    17: 1.0
    18: 0.5
    19: 0.25
    20: 0.1                         # +20: 0.1%（理论上可能）

# === 失败惩罚 ===
failure:
  consume_materials: true           # 失败也消耗材料
  consume_currency: true            # 失败也消耗货币
  
  downgrade:
    enabled: true
    chance: 30.0                    # 30% 概率降级
    max_levels: 1                   # 最多降 1 级
    
  break:
    enabled: false                  # 武器不损坏
    
  safe_threshold: 6                 # +6 以下安全（不触发严重惩罚）

# === 属性成长 ===
attribute_growth:
  mode: CURVE                       # FIXED / PERCENTAGE / CURVE
  
  curve:
    segments:
      - range: [0, 5]
        multiplier: 1.0             # 低等级段：正常成长
        
      - range: [6, 10]
        multiplier: 1.3             # 中等级段：+30% 成长
        
      - range: [11, 15]
        multiplier: 1.7             # 高等级段：+70% 成长
        
      - range: [16, 20]
        multiplier: 2.2             # 顶级段：+120% 成长
  
  # 基础属性成长值（每级的固定基础值 x 倍率）
  base_values:
    ATK: 5.0                        # 每级 +5 攻击力（x 倍率）
    CRIT_CHANCE: 0.005              # 每级 +0.5% 暴击率
    CRIT_DMG: 0.02                  # 每级 +2% 暴击伤害
    
  # 特殊等级奖励（达到指定等级时额外获得）
  milestone_rewards:
    5:                              # 达到 +5 时
      attributes:
        ATK: 20                     # 额外 +20 ATK
      enchantments:
        SHARPNESS: 1                # 获得锋利 I
        
    10:                             # 达到 +10 时
      attributes:
        CRIT_DMG: 0.1               # 额外 +10% 暴击伤害
      effects:
        - "glow_effect"             # 发光效果
        
    15:                             # 达到 +15 时
      attributes:
        ATK: 50                     # 额外 +50 ATK
        CRIT_CHANCE: 0.05           # 额外 +5% 暴击率
      name_prefix: "<gold>【精炼】</gold> "  # 特殊前缀
      
    20:                             # 达到 +20（满级）时
      attributes:
        ATK: 100                    # 额外 +100 ATK
        CRIT_DMG: 0.2               # 额外 +20% 暴击伤害
      name_prefix: "<gradient:#FF0000:#FF6600>【传说·满锻】</gradient> "
      special_effects:
        - "kill_particles"          # 击杀特效
        - "unique_aura"             # 独特光环

# === 材料配置 ===
materials:
  # 是否使用动态材料（随等级变化）
  dynamic: true
  
  # 材料列表
  list:
    - id: iron_ingot
      item: "minecraft:IRON_INGOT"
      
      # 数量公式（支持变量：%level%, %quality_tier% 等）
      amount_formula: "(%level% + 1) * 2"
      
      # 显示名称
      display_name: "<white>铁锭</white>"
      
      # 最小/最大数量限制
      min_amount: 2
      max_amount: 42                 # +20 级时需要 42 个
      
    - id: lapis
      item: "minecraft:LAPIS_LAZULI"
      amount_formula: "%level% + 1"
      display_name: "<blue>青金石</blue>"
      
    - id: rare_gem                  # 高等级才需要的稀有材料
      item: "minecraft:DIAMOND"
      amount_formula: "max(0, (%level% - 9))"
      display_name: "<aqua>钻石</aqua>"
      required_from_level: 10        # 从 +10 级开始需要
      
    - id: legendary_material         # 顶级材料
      item: "minecraft:NETHER_STAR"
      amount_formula: "max(0, (%level% - 14))"
      display_name: "<yellow>下界之星</yellow>"
      required_from_level: 15        # 从 +15 级开始需要

# === 费用配置 ===
costs:
  currency:
    enabled: true
    type: VAULT
    
    # 费用公式
    formula: "%level% * %level% * 500"
    
    # 示例：
    # +1: 500
    # +5: 12,500
    # +10: 50,000
    # +15: 112,500
    # +20: 200,000
    
  experience:
    enabled: false                    # 此规则不需要经验
    
  # 可选：使用点券替代部分费用
  alternative_currency:
    enabled: true
    type: PLAYERPOINTS
    rate: 0.01                       # 1 点券 = 100 游戏币
    max_percentage: 50               # 最多 50% 可用点券支付

# === 条件限制 ===
conditions:
  player_level:
    min: "%target_level% * 2"        # 目标等级 x 2 的玩家等级
    
  permissions:
    - "emakistrengthen.use"
    
  worlds:
    blacklist:
      - "world_pvp"                  # PvP 区域禁止强化
      
  # 自定义条件（JavaScript 表达式）
  custom:
    - expression: "%player_has_item%(minecraft:NETHER_STAR)"
      fail_message: "<red>背包中必须有一个下界之星才能强化!</red>"

# === 显示配置 ===
display:
  # 名称格式
  name_format: "%level_prefix%%original_name%"
  
  # Lore 信息
  lore_template:
    - ""
    - "<gray>═══ <gold>强化信息</gold> ═══</gray>"
    - "<gray>当前等级: <gold>%level%</gold></gray>"
    - "<gray>下一级成功率: <yellow>%next_success_rate%%</yellow></gray>"
    - ""
    - "<green>下级提升:</green>"
    - "  <green>+ATK %atk_growth%</green>"
    - "  <green>+暴击率 %.2f%%</green>"     # 格式化显示
    - ""
    
  # 特效配置
  effects:
    success:
      sound: "entity.player.levelup"
      particles:
        - type: TOTEM_OF_UNDYING
          count: 30
          
    fail:
      sound: "entity.villager.no"
      particles:
        - type: SMOKE
          count: 20
          
    milestone:                        # 达到里程碑等级时
      sound: "ui.toast.challenge_complete"
      fireworks: true
      broadcast: true                 # 全服广播

# === 动作钩子 ===
actions:
  on_success:
    - 'sendmessage text="<green><bold>✓ 强化成功! (+%new_level%)</bold></green>"'
    - 'sendmessage text="<white>%attr_summary%</white>"'  # 属性摘要
    - 'action template:strengthen_success_common'
    
  on_fail:
    - 'sendmessage text="<red><bold>✗ 强化失败...</bold></red>"'
    - '@if(%downgraded%) action sendmessage text="<red><bold>↓ 装备降至 +%new_level%</bold></red>"'
    
  on_milestone:                      # 达到里程碑等级
    - 'broadcast text="<gold><bold>✦ %player% 将武器强化到了 +%level%! ✦</bold></gold>"'
    - 'firework type=BURST color=#FFD700'
```

---

## 规则变体示例

### 防具强化规则

```yaml
# recipes/armor_strengthen.yml
id: armor_strengthen_rule
name: "<blue>防具强化</blue>"

target:
  filter:
    types:
      - HELMET
      - CHESTPLATE
      - LEGGINGS
      - BOOTS

success_rate:
  mode: CUSTOM
  custom_rates:
    0: 100
    5: 80                           # 防具成功率稍高
    10: 60
    15: 35
    20: 10

failure:
  downgrade:
    chance: 20.0                     # 防具降级概率较低
  break:
    enabled: false                   # 防具永不损坏

attribute_growth:
  mode: CURVE
  curve:
    base_values:
      DEF: 4.0                       # 防御力成长
      HP: 100.0                      # 生命值成长
      BLOCK_CHANCE: 0.002            # 格挡率成长
      
  milestone_rewards:
    5:
      attributes:
        DEF: 15
        HP: 300
    10:
      attributes:
        DEF: 40
        HP: 800
        BLOCK_CHANCE: 0.02
      effects:
        - "damage_reduction_aura"
    15:
      name_prefix: "<blue>【坚毅】</blue> "
    20:
      name_prefix: "<gradient:#0066FF:#00CCFF>【传说·满防】</gradient> "

materials:
  dynamic: true
  list:
    - item: "minecraft:IRON_INGOT"
      amount_formula: "(%level% + 1) * 3"    # 防具需要更多铁
    - item: "minecraft:DIAMOND"
      amount_formula: "max(0, %level% - 7)"
      required_from_level: 8

costs:
  currency:
    formula: "%level% * %level% * 400"       # 防具费用略低
```

### 饰品强化规则

```yaml
# recipes/accessory_strengthen.yml
id: accessory_strengthen_rule
name: "<green>饰品强化</green>"

target:
  filter:
    custom_tags:
      - "accessory"
      - "ring"
      - "necklace"
      - "earring"

success_rate:
  mode: CUSTOM
  custom_rates:
    0: 90                            # 饰品初始成功率较低
    5: 60
    10: 30
    15: 10
    20: 2

failure:
  downgrade:
    chance: 40.0                     # 饰品降级概率较高
  safe_threshold: 3                  # 安全期短

attribute_growth:
  mode: CURVE
  curve:
    base_values:
      MATK: 3.0                      # 魔攻成长
      MDEF: 2.5                      # 魔防成长
      HEAL_BONUS: 0.02              # 治疗加成成长
      MP: 20.0                       # 魔法值成长
      
  milestone_rewards:
    3:
      attributes:
        MATK: 10
    7:
      attributes:
        HEAL_BONUS: 0.1
    12:
      name_prefix: "<aqua>【灵韵】</aqua> "
    17:
      name_prefix: "<gradient:#00FFAA:#00FFFF>【传说·灵器】</gradient> "

materials:
  list:
    - item: "minecraft:EMERALD"
      amount_formula: "%level% * 2 + 2"
    - item: "minecraft:ENDER_PEARL"
      amount_formula: "max(0, %level% - 4)"
      required_from_level: 5
    - item: "minecraft:AMETHYST_SHARD"
      amount_formula: "max(0, %level% - 9)"
      required_from_level: 10

costs:
  currency:
    formula: "%level% * %level% * 800"        # 饰品费用高
```

---

## API 使用

### 编程方式创建规则

```java
// 创建武器强化规则
StrengthenRule rule = StrengthenRule.builder()
    .id("custom_weapon_rule")
    .name(Component.text("自定义武器强化"))
    
    // 适用范围
    .targetFilter(ItemFilter.types(Sword.class, Axe.class))
    
    // 成功率
    .successRate(SuccessRateConfig.custom()
        .set(0, 100)
        .set(5, 75)
        .set(10, 45)
        .set(15, 15)
        .set(20, 3)
        .build())
    
    // 失败惩罚
    .failure(FailureConfig.builder()
        .downgradeChance(25)
        .safeThreshold(5)
        .build())
    
    // 属性成长
    .growth(AttributeGrowth.curve()
        .segment(0, 10, 1.0)
        .segment(11, 20, 1.5)
        .base(ATK, 6.0)
        .base(CRIT_DMG, 0.025)
        .milestone(10, Map.of(
            "ATK", 30.0,
            "SHARPNESS", 1
        ))
        .milestone(20, Map.of(
            "ATK", 150.0,
            "CRIT_DMG", 0.3
        ))
        .build())
    
    // 材料
    .materials(MaterialList.builder()
        .add("minecraft:IRON_INGOT", 
            level -> (level + 1) * 2)
        .add("minecraft:DIAMOND",
            level -> Math.max(0, level - 9),
            10)                       // 从 10 级开始需要
        .build())
    
    // 费用
    .cost(CostConfig.builder()
        .currency(level -> (long)(level * level * 600))
        .build())
    
    .build();

// 注册规则
StrengthenApi api = EmakiStrengthenApi.getInstance();
api.registerRule(rule);
```

### 动态查询规则

```java
StrengthenApi api = EmakiStrengthenApi.getInstance();
ItemStack sword = player.getInventory().getItemInMainHand();

// 查询适用的规则
Optional<StrengthenRule> rule = api.getApplicableRule(sword);

if (rule.isPresent()) {
    StrengthenRule r = rule.get();
    
    int currentLevel = api.getLevel(sword);
    double successRate = r.getSuccessRate(currentLevel);
    Map<String, Double> growth = r.calculateGrowth(currentLevel);
    MaterialCost materials = r.getMaterialCost(currentLevel);
    long cost = r.getCurrencyCost(currentLevel);
    
    // 显示给玩家
    player.sendMessage(String.format(
        """
        §6=== 强化预览 ===§r
        §7当前等级: §e+%d§r
        §7成功率: §%.1f%%
        §7费用: §a$%,d§r
        §7材料: %s
        §7属性提升: %s
        """,
        currentLevel,
        successRate,
        cost,
        materials.format(),
        formatGrowth(growth)
    ));
}
```

### 监听规则事件

```java
@EventHandler
public void onRuleApply(EmakiStrengthenRuleApplyEvent event) {
    StrengthenRule rule = event.getRule();
    Player player = event.getPlayer();
    
    // 可以在规则应用前后修改参数
    if (player.hasPermission("vip.strengthen")) {
        // VIP 玩家成功率 +10%
        double originalRate = event.getSuccessRate();
        event.setSuccessRate(Math.min(100, originalRate + 10));
        
        // VIP 玩家费用 8 折
        long originalCost = event.getCurrencyCost();
        event.setCurrencyCost((long)(originalCost * 0.8));
    }
}
```

---

## 最佳实践

### 1. 规则设计原则

```yaml
# 设计建议：
#
# 1. 不同装备类型应有差异化
#    - 武器：高攻击成长，中等成功率
#    - 防具：中等防御成长，较高成功率，低惩罚
#    - 饰品：特殊属性成长，较低成功率，高回报
#
# 2. 平衡性考虑
#    - 高风险高回报：低成功率但大成长
#    - 低风险低回报：高成功率但小成长
#    - 里程碑奖励增加成就感
#
# 3. 经济控制
#    - 费用呈指数或平方增长
#    - 高等级需要稀有材料
#    - 配合产出控制服务器内高等级装备数量
```

### 2. 版本迁移

```java
// 当规则版本升级时的数据迁移
@EventHandler(priority = EventPriority.MONITOR)
public void onServerLoad(ServerLoadEvent event) {
    StrengthenApi api = EmakiStrengthenApi.getInstance();
    
    // 检查是否有旧版规则需要迁移
    List<StrengthenRule> oldRules = api.getRulesByVersion("1.x");
    
    for (StrengthenRule old : oldRules) {
        // 迁移到新版格式
        StrengthenRule migrated = migrateRule(old);
        
        // 替换旧规则
        api.unregisterRule(old.getId());
        api.registerRule(migrated);
        
        logger.info("已迁移规则: " + old.getId());
    }
}
```

---

## 相关文档

- [Strengthen 强化系统](./EmakiStrengthen-Strengthening-System.md)
- [Strengthen 工作流](./EmakiStrengthen-Workflow.md)
- [Attribute 属性系统](./EmakiAttribute-Attribute-System.md)
