# Forge 配方系统 (Recipes) v3.0.0

配方系统是 EmakiForge v3.0.0 的**核心生产机制**，定义了如何将基础装备和材料通过锻造转化为更强力的物品。它支持替换模型、条件配方、动态结果等高级功能。

## 系统架构

```mermaid
graph TB
    subgraph 定义层["配方定义"]
        YAML["YAML 配置<br/>recipes/*.yml"]
        REGISTRY["RecipeRegistry"]
    end

    subgraph 验证层["验证系统"]
        INPUT_CHECK["输入检查"]
        MATERIAL_CHECK["材料验证"]
        CONDITION["条件判断"]
        PERMISSION["权限验证"]
    end

    subgraph 执行层["锻造执行"]
        CONSUME["消耗材料"]
        QUALITY_ROLL["品质判定"]
        RESULT_GEN["生成结果"]
        ATTR_APPLY["应用属性"]
    end

    subgraph 输出层["结果处理"]
        OUTPUT_ITEM["产出物品"]
        ACTION["执行动作"]
        BROADCAST["广播通知"]
        LOG["记录日志"]
    end

    YAML --> REGISTRY
    REGISTRY --> INPUT_CHECK & MATERIAL_CHECK & CONDITION & PERMISSION
    INPUT_CHECK & MATERIAL_CHECK & CONDITION & PERMISSION --> CONSUME
    CONSUME --> QUALITY_ROLL
    QUALITY_ROLL --> RESULT_GEN
    RESULT_GEN --> ATTR_APPLY
    ATTR_APPLY --> OUTPUT_ITEM & ACTION & BROADCAST & LOG
```

### 核心特性

- **YAML 声明式定义** - 纯配置文件定义，无需编写代码
- **多物品源支持** - 支持 Minecraft、MMOItems、ItemsAdder 等
- **替换模型** - 输入物品被消耗，生成全新的结果物品
- **品质系统集成** - 自动触发品质判定和属性倍率
- **条件配方** - 支持权限、等级、世界等前置条件
- **动态结果** - 根据输入物品动态调整输出属性
- **动作钩子** - 锻造成功/失败时执行自定义动作

---

## 配方结构

### 基础配方模板

```yaml
# recipes/example_sword_forge.yml
id: example_sword_forge              # 配方唯一 ID
name: "<gold>烈焰剑锻造</gold>"       # 显示名称（支持 MiniMessage）
description: "将普通剑升级为烈焰剑"
version: "1.0.0"                      # 配方版本（用于迁移）

# 是否启用
enabled: true

# 锻造组（用于 GUI 分类显示）
group: weapons                       # weapons / armor / accessories / misc

# 所需权限（可选）
permission: ""                        # 留空表示无权限要求

# 冷却时间（tick，20 tick = 1 秒）
cooldown: 100                         # 5 秒冷却

# 最大每日使用次数（0 = 无限制）
max_daily_uses: 0

# 成功率 (0.0 - 1.0)
success_rate: 1.0                     # 100% 成功

# === 输入配置 ===
input:
  # 主物品槽（基础装备）
  base:
    slot: 19                          # GUI 槽位号
    required: true                   # 是否必须
    
    # 物品过滤器
    accept_filter:
      - "minecraft:*sword"           # 接受所有剑类
      - "mmoi:weapon_*"             # 或 MMOItems 武器
      
    # 最小/最大数量限制
    min_amount: 1
    max_amount: 1
    
    # 消耗模式
    consume_mode: CONSUME            # CONSUME / KEEP / RETURN
    
    # 损坏要求
    durability:
      min_percent: 50                # 至少 50% 耐久
      
  # 材料槽位（支持多个）
  materials:
    - slot: 20
      item: "minecraft:BLAZE_ROD"
      amount: 5
      display_name: "<yellow>烈焰精华</yellow>"
      
    - slot: 21
      item: "minecraft:NETHER_STAR"
      amount: 1
      display_name: "<gold>星之核心</gold>"
      
    - slot: 22
      item: "mmoi:material_fire_essence"
      amount: 3
      optional: true                 # 可选材料（不提供也行）

# === 输出配置 ===
result:
  # 结果物品定义
  item: "minecraft:DIAMOND_SWORD"   # 基础物品类型
  
  # 或者从输入继承
  inherit_from_base: true            # 继承基础物品的类型和部分属性
  
  # 数量
  amount: 1
  
  # 名称（支持占位符）
  name: "<gold>烈焰剑 [%quality_name%]</gold>"
  
  # Lore（支持多行动态文本）
  lore:
    - "<gray>一把燃烧着永恒之焰的利剑</gray>"
    - ""
    - "<yellow>品质: %quality_name%</yellow>"
    - "<red>火焰伤害: +%.0f</red>"     # 格式化占位符
    - ""
    - "<gray>%forge_date%</gray>"      # 锻造日期
    
  # 属性覆盖/追加
  attributes:
    mode: MERGE                       # REPLACE / MERGE / MULTIPLY
    values:
      ATK: 50                         # 固定值
      FIRE_DAMAGE: 25
      CRIT_CHANCE: 0.1
      
  # 附魔
  enchantments:
    FIRE_ASPECT: 2
    
  # 自定义模型数据（用于材质包）
  custom_model_data: 1001
  
  # 品质相关设置
  quality:
    enabled: true
    min_tier: common                  # 最低品质
    max_tier: legendary               # 最高品质
    weight_modifier: 1.0              # 权重修正

# === 条件配置 ===
conditions:
  # 等级要求
  player_level:
    min: 10                           # 最低等级
    max: 100                          # 最高等级（0 = 无上限）
    
  # 权限要求
  permissions:
    - "emakiforge.use"               # 基础权限
    # - "emakiforge.premium"         # 可选的高级权限
    
  # 世界限制
  worlds:
    whitelist: []                     # 允许的世界（空 = 全部）
    blacklist:
      - "world_creative"              # 禁止的世界
      
  # 经济消耗
  economy:
    enabled: true
    currency: "vault"                 # vault / playerpoints / gems
    cost: 1000                        # 费用
    refund_on_fail: false             # 失败是否退款
    
  # 经验消耗
  experience_cost:
    enabled: true
    levels: 5                          # 消耗 5 等级
    points: 0                          # 或经验点数
    
  # 自定义条件（使用表达式）
  custom:
    - expression: "%player_level% >= 10 && %vip_level% >= 2"
      fail_message: "<red>需要 VIP2 等级以上才能锻造此物品!</red>"

# === 动作配置 ===
actions:
  on_start:
    - 'sendmessage text="<yellow>开始锻造...</yellow>"'
    - 'playsound sound=block.anvil.use volume=1.0 pitch=1.0'
    
  on_success:
    - 'sendmessage text="<green>✓ 锻造成功!</green>"'
    - 'sendmessage text="<white>获得: <gold>%result_item_name%</gold></white>"'
    - 'playsound sound=entity.player.levelup volume=1.0 pitch=1.5'
    - 'spawnparticle particle=TOTEM_OF_UNDYING count=30 spread=2.0'
    - '@delay=10t action template:forge_success_common'  # 延迟执行模板
    
  on_fail:
    - 'sendmessage text="<red>✗ 锻造失败...</red>"'
    - 'playsound sound=entity.villager.no volume=0.8 pitch=0.8'
    
  on_cancel:
    - 'sendmessage text="<gray>锻造已取消</gray>"'

# === GUI 显示配置 ===
display:
  icon: "minecraft:BLAZE_POWDER"      # 图鉴中的图标
  lore_preview:                       # 图鉴中显示的预览信息
    - "<gray>需要:</gray>"
    - "<white>- 任意剑 x1</white>"
    - "<white>- 烈焰精华 x5</white>"
    - "<white>- 星之核心 x1</white>"
    - ""
    - "<yellow>产出: 烈焰剑</yellow>"
```

---

## 高级功能

### 替换模型 (Replace Model)

v3.0.0 的核心特性：**输入物品会被完全消耗，生成全新的结果物品**。

```yaml
# 替换模式配置
input:
  base:
    consume_mode: CONSUME            # 完全消耗输入物品
    
    # 返回模式（如果需要保留某些属性）
    return_attributes:               # 从输入物品复制的属性列表
      - "ENCHANTMENTS"               # 复制附魔
      - "CUSTOM_MODEL_DATA"          # 复制自定义模型
      # 不复制属性（ATK, DEF 等）→ 使用配方定义的新属性
      
result:
  inherit_from_base: false            # 不继承，完全新建
  item: "minecraft:DIAMOND_SWORD"    # 新物品类型
```

**对比：保留模式 vs 替换模式**

| 特性 | 保留模式 (KEEP) | 替换模式 (CONSUME) |
| ---- | --------------- | ------------------ |
| 输入物品 | 保留在背包 | 完全消耗 |
| 属性来源 | 在原物品上追加 | 全新生成 |
| 适用场景 | 附魔、打孔 | 锻造、转化 |
| 品质影响 | 只影响新增属性 | 影响所有属性 |

### 条件配方变体

同一配方可以有多个变体，根据条件选择：

```yaml
# 多变体配方
variants:
  - id: normal
    name: "<gold>烈焰剑</gold>"
    conditions:
      vip_level:
        max: 0                      # 非 VIP
    result:
      attributes:
        values:
          ATK: 50
          
  - id: vip_bonus
    name: "<gold>✦ 精工烈焰剑 ✦</gold>"
    conditions:
      vip_level:
        min: 1                      # VIP 以上
    result:
      attributes:
        values:
          ATK: 75                    # 更高属性
          CRIT_DMG: 0.5              # 额外暴击伤害
      quality:
        min_tier: uncommon           # 最低优秀品质
        
  - id: admin_special
    name: "<red>☠ 传说·烈焰剑 ☠</name>"
    conditions:
      permissions:
        - "emaki.admin"
    result:
      quality:
        guaranteed_tier: legendary   # 必定传说
```

### 动态结果

根据输入物品动态计算输出：

```yaml
result:
  dynamic: true                      # 启用动态结果
  
  # 属性计算公式
  attribute_formulas:
    ATK: "%base_atk% * 1.5 + 50"     # 基于输入 ATK 的 1.5 倍 + 50
    DEF: "%base_def% * 0.8"          # 保留 80% 防御
    CRIT_CHANCE: "min(0.3, %base_crit% + 0.05)"  # 暴击率 +5%，最高 30%
    
  # 名称公式
  name_formula: "<gold>强化[%base_name%]</gold>"
  
  # 根据输入物品类型决定输出
  type_mapping:
    "minecraft:wooden_sword": "minecraft:STONE_SWORD"
    "minecraft:stone_sword": "minecraft:IRON_SWORD"
    "minecraft:iron_sword": "minecraft:DIAMOND_SWORD"
    "minecraft:diamond_sword": "minecraft:NETHERITE_SWORD"
    default: "minecraft:DIAMOND_SWORD"
```

### 配方组合 (Recipe Chains)

多个配方可以串联形成锻造链：

```mermaid
flowchart LR
    A["普通剑"] -->|配方1| B["+1 剑"]
    B -->|配方2| C["+2 剑"]
    C -->|配方3| D["+3 剑"]
    D -->|配方4| E["传说剑"]
    
    style A fill:#999,color:#000
    style B fill:#6f6,color:#000
    style C fill:#3c3,color:#fff
    style D fill:#66f,color:#fff
    style E fill:#ff0,color:#000
```

```yaml
# 配方链示例
recipe_chain:
  id: sword_upgrade_chain
  
  stages:
    - recipe_id: sword_tier1_to_tier2
      input_requirement:
        has_attribute: "TIER"
        value: 1
      output_set_attribute:
        TIER: 2
        
    - recipe_id: sword_tier2_to_tier3
      input_requirement:
        has_attribute: "TIER"
        value: 2
      output_set_attribute:
        TIER: 3
        
    - recipe_id: sword_tier3_to_legendary
      input_requirement:
        has_attribute: "TIER"
        value: 3
      output_set_attribute:
        TIER: LEGENDARY
```

---

## API 使用

### 编程方式创建配方

```java
// 创建配方构建器
RecipeBuilder builder = Recipe.builder()
    .id("custom_magic_recipe")
    .name(Component.text("魔法合成", NamedTextColor.GOLD))
    .group("magic")
    .cooldown(200)
    .successRate(0.8);

// 设置输入
builder.baseInput(RecipeInput.builder()
    .slot(19)
    .acceptFilter(List.of("minecraft:*", "mmoi:*"))
    .consumeMode(ConsumeMode.CONSUME)
    .build());

// 添加材料
builder.addMaterial(RecipeMaterial.builder()
    .slot(20)
    .item("minecraft:ENDER_EYE")
    .amount(3)
    .build());

// 设置输出
builder.result(RecipeResult.builder()
    .item("minecraft:END_CRYSTAL")
    .name("<purple>结晶体 [%quality_name%]</purple>")
    .attribute("MATK", 100.0)
    .qualityEnabled(true)
    .build());

// 注册配方
RecipeManager manager = EmakiForgeApi.getRecipeManager();
manager.registerRecipe(builder.build());
```

### 监听配方事件

```java
@EventHandler(priority = EventPriority.HIGH)
public void onForgeStart(EmakiForgeStartEvent event) {
    // 锻炼开始前可取消或修改
    Player player = event.getPlayer();
    Recipe recipe = event.getRecipe();
    
    if (!canAfford(player, recipe)) {
        event.setCancelled(true);
        player.sendMessage("<red>资源不足!</red>");
    }
}

@EventHandler
public void onForgeComplete(EmakiForgeCompleteEvent event) {
    // 锻造完成（无论成功失败）
    boolean success = event.isSuccess();
    ItemStack result = event.getResult();
    
    if (success) {
        // 记录日志
        logForge(event.getPlayer(), event.getRecipe(), result);
        
        // 触发成就系统
        AchievementManager.checkAchievement(
            event.getPlayer(),
            "forge_" + event.getRecipe().getId()
        );
    }
}

@EventHandler
public void onForgeQualityDetermine(EmakiForgeQualityEvent event) {
    // 品质确定时可修改
    if (event.getPlayer().hasPermission("admin.forge")) {
        event.setQualityTier(QualityTier.LEGENDARY);  // 强制传说
    }
}
```

### 动态管理配方

```java
RecipeManager manager = EmakiForgeApi.getRecipeManager();

// 动态启用/禁用
manager.setEnabled("epic_sword_forge", false);

// 动态修改成功率
manager.setSuccessRate("risky_recipe", 0.5);

// 临时添加活动配方
Recipe eventRecipe = createEventRecipe();
manager.registerTemporaryRecipe(eventRecipe, Duration.ofHours(24));  // 24小时后自动移除

// 批量导出/导入
List<Recipe> allRecipes = manager.getAllRecipes();
String yaml = RecipeSerializer.toYaml(allRecipes);

// 从 YAML 导入
List<Recipe> imported = RecipeSerializer.fromYaml(yaml);
imported.forEach(manager::registerRecipe);
```

---

## 配方验证与调试

### 验证规则

系统会自动验证配方的完整性：

```yaml
validation:
  rules:
    # 必须有至少一个输入
    require_input: true
    
    # 必须有输出定义
    require_output: true
    
    # 材料槽数量限制
    max_material_slots: 9
    
    # 成功率范围检查
    success_rate_range:
      min: 0.0
      max: 1.0
      
    # 槽位冲突检测
    detect_slot_conflicts: true
    
    # 循环依赖检测
    detect_circular_dependencies: true
    
    # 物品源有效性检查
    validate_item_sources: true
```

### 调试命令

```bash
# 列出所有已加载的配方
/emakiforge recipes list

# 查看配方详情
/emakiforge recipes info <recipe_id>

# 测试配方（模拟锻造）
/emakiforge recipes test <recipe_id> [player]

# 验证所有配方
/emakiforge recipes validate

# 重载配方文件
/emakiforge recipes reload

# 导出配方为 YAML
/emakiforge recipes export [file]
```

---

## 最佳实践

### 1. 配方组织建议

```
recipes/
├── weapons/
│   ├── swords/
│   │   ├── flame_sword.yml
│   │   └── ice_sword.yml
│   ├── bows/
│   └── axes/
├── armor/
│   ├── helmets/
│   ├── chestplates/
│   └── boots/
├── accessories/
│   ├── rings.yml
│   └── necklaces.yml
├── materials/
│   └── ingots.yml
└── special/
    ├── event_limited.yml
    └── seasonal.yml
```

### 2. 性能优化

```yaml
# 对于复杂配方
recipes:
  complex_recipe:
    # 启用缓存
    cache_result: true
    cache_ttl_seconds: 300
    
    # 减少动态计算
    minimize_dynamic_calculations: true
    
    # 预编译条件表达式
    precompile_conditions: true
```

### 3. 平衡性考虑

```yaml
# 设计配方时注意：
# 1. 材料成本 vs 产出价值
# 2. 成功率影响（低成功率高回报）
# 3. 品质概率分布
# 4. 冷却时间和次数限制
# 5. 与经济系统的平衡
```

---

## 相关文档

- [Forge 品质系统](./EmakiForge-Quality-System.md)
- [Forge GUI](./EmakiForge-GUI-System.md)
- [CoreLib 物品源](./EmakiCoreLib-Item-Sources.md)
