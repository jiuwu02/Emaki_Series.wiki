# Attribute 属性系统 (Attribute System) v3.0.0

属性系统是 EmakiAttribute v3.0.0 的**基础数据层**，负责定义、存储和管理所有 RPG 属性。它基于 Minecraft 1.20+ 的 PersistentDataContainer (PDC) API 实现了高效、可靠的属性持久化方案。

## 系统架构

```mermaid
graph TB
    subgraph 定义层["属性注册表"]
        REGISTRY["AttributeRegistry<br/>属性元数据"]
        TYPES["内置类型<br/>8 种基础类型"]
        CUSTOM["自定义类型<br/>插件扩展"]
    end

    subgraph 存储层["数据存储"]
        PDC["ItemStack PDC<br/>物品属性"]
        ENTITY_PDC["Entity PDC<br/>实体属性"]
        PLAYER_DATA["PlayerData<br/>玩家持久化"]
    end

    subgraph 访问层["API 接口"]
        READER["AttributeReader<br/>读取接口"]
        WRITER["AttributeWriter<br/>写入接口"]
        QUERY["AttributeQuery<br/>查询接口"]
    end

    subgraph 计算层["运算支持"]
        CALC["AttributeCalculator<br/>属性计算"]
        MODIFIER["ModifierSystem<br/>修正系统"]
        CONDITION["ConditionEvaluator<br/>条件评估"]
    end

    REGISTRY --> TYPES & CUSTOM
    TYPES & CUSTOM --> PDC & ENTITY_PDC & PLAYER_DATA
    PDC & ENTITY_PDC & PLAYER_DATA --> READER & WRITER & QUERY
    READER & WRITER & QUERY --> CALC & MODIFIER & CONDITION
```

### 核心特性

- **PDC 原生存储** - 使用 1.20+ PDC API，无外部数据库依赖
- **类型安全** - 强类型属性系统，支持 Double/Integer/String/Boolean/List 等
- **命名空间隔离** - 使用 `emaki:` 命名空间避免冲突
- **自动序列化** - 支持复杂类型的自动序列化和反序列化
- **事件驱动** - 属性变更事件，支持监听和响应
- **高性能** - 批量操作、缓存机制、延迟写入

---

## 内置属性类型

### 基础战斗属性 (Combat)

| 属性键 | 类型 | 默认值 | 说明 | 显示名称 |
| ------ | ---- | ------ | ---- | -------- |
| `STR` | Double | 0.0 | 力量 - 影响物理攻击 | 力量 |
| `DEX` | Double | 0.0 | 敏捷 - 影响暴击/闪避 | 敏捷 |
| `INT` | Double | 0.0 | 智力 - 影响魔法攻击 | 智力 |
| `VIT` | Double | 0.0 | 体质 - 影响生命上限 | 体质 |
| `LUK` | Double | 0.0 | 幸运 - 影响暴击/掉落 | 幸运 |

### 进阶战斗属性 (Advanced Combat)

| 属性键 | 类型 | 默认值 | 说明 | 显示名称 |
| ------ | ---- | ------ | ---- | -------- |
| `ATK` | Double | 0.0 | 物理攻击力 | 物理攻击 |
| `MATK` | Double | 0.0 | 魔法攻击力 | 魔法攻击 |
| `DEF` | Double | 0.0 | 物理防御力 | 物理防御 |
| `MDEF` | Double | 0.0 | 魔法防御力 | 魔法防御 |
| `HP` | Double | 0.0 | 生命加成 | 生命加成 |
| `MP` | Double | 0.0 | 法力加成 | 法力加成 |

### 特殊效果属性 (Special)

| 属性键 | 类型 | 默认值 | 说明 | 显示名称 |
| ------ | ---- | ------ | ---- | -------- |
| `CRIT_CHANCE` | Double | 0.0 | 暴击率 (0.0-1.0) | 暴击率 |
| `CRIT_DMG` | Double | 1.5 | 暴击伤害倍率 | 暴击伤害 |
| `EVADE` | Double | 0.0 | 闪避率 (0.0-1.0) | 闪避率 |
| `BLOCK_CHANCE` | Double | 0.0 | 格挡率 (0.0-1.0) | 格挡率 |
| `BLOCK_REDUCTION` | Double | 0.3 | 格挡减伤比例 | 格挡减伤 |
| `LIFESTEAL` | Double | 0.0 | 吸血比例 (0.0-1.0) | 吸血 |
| `THORNS` | Double | 0.0 | 反弹伤害比例 | 反弹 |

### 元素抗性属性 (Elemental Resistance)

| 属性键 | 类型 | 默认值 | 说明 | 显示名称 |
| ------ | ---- | ------ | ---- | -------- |
| `FIRE_RESIST` | Double | 0.0 | 火焰抗性 (%) | 火抗 |
| `ICE_RESIST` | Double | 0.0 | 冰霜抗性 (%) | 冰抗 |
| `LIGHTNING_RESIST` | Double | 0.0 | 闪电抗性 (%) | 雷抗 |
| `WATER_RESIST` | Double | 0.0 | 水元素抗性 (%) | 水抗 |

---

## 配置详解

### attributes.yml 属性定义文件

```yaml
# ============================================
# EmakiAttribute v3.0.0 - 属性定义配置
# ============================================

# 全局设置
settings:
  # 命名空间（用于 PDC key 前缀）
  namespace: "emaki"
  
  # 是否启用调试模式
  debug: false
  
  # 属性变更时是否触发重算
  auto_recalculate: true
  
  # 最大属性值限制（防止溢出）
  max_value: 999999.0
  min_value: -999999.0

# 属性组定义（用于 GUI 分类显示）
groups:
  combat:
    name: "<red>⚔ 战斗属性</red>"
    icon: "minecraft:DIAMOND_SWORD"
    attributes:
      - STR
      - DEX
      - INT
      - VIT
      - LUK
      
  offense:
    name: "<gold>🗡 攻击属性</gold>"
    icon: "minecraft:GOLDEN_SWORD"
    attributes:
      - ATK
      - MATK
      - CRIT_CHANCE
      - CRIT_DMG
      
  defense:
    name: "<aqua>🛡 防御属性</aqua>"
    icon: "minecraft:SHIELD"
    attributes:
      - DEF
      - MDEF
      - EVADE
      - BLOCK_CHANCE
      - BLOCK_REDUCTION
      
  special:
    name: "<light_purple>✨ 特殊属性</light_purple>"
    icon: "minecraft:ENCHANTED_BOOK"
    attributes:
      - LIFESTEAL
      - THORNS
      - HP
      - MP
      
  elemental:
    name: "<yellow>🌈 元素抗性</yellow>"
    icon: "minecraft:BLAZE_POWDER"
    attributes:
      - FIRE_RESIST
      - ICE_RESIST
      - LIGHTNING_RESIST
      - WATER_RESIST

# 自定义属性定义
custom_attributes:
  # 示例：自定义经验值属性
  EXP_BONUS:
    type: DOUBLE
    default_value: 0.0
    display_name: "<green>经验加成</green>"
    description: "额外获得的经验值百分比"
    min_value: 0.0
    max_value: 500.0          # 最大 500%
    format: "%.1f%%"           # 显示格式
    
  # 示例：金币加成属性
  GOLD_BONUS:
    type: DOUBLE
    default_value: 0.0
    display_name: "<gold>金币加成</gold>"
    description: "额外获得的金币百分比"
    min_value: 0.0
    max_value: 300.0
    format: "%.1f%%"
    
  # 示例：移动速度属性
  SPEED_BONUS:
    type: DOUBLE
    default_value: 0.0
    display_name: "<aqua>速度加成</aqua>"
    description: "移动速度提升"
    min_value: -50.0           # 允许减速
    max_value: 100.0
    format: "+%.0f%%"

# 属性同步设置
sync:
  # 玩家加入时是否从数据库加载
  load_on_join: true
  
  # 玩家退出时是否保存到数据库
  save_on_quit: true
  
  # 定期自动保存间隔（tick），0 = 不自动保存
  autosave_interval: 6000      # 每 5 分钟保存一次
  
  # 是否在属性变更时立即保存
  save_on_change: false        # 建议关闭以提升性能
```

---

## API 使用

### 基本读写操作

```java
// 获取 AttributeAPI
AttributeAPI api = EmakiAttributeApi.getAttributeAPI();

// === 读取属性 ===

// 从物品读取
ItemStack item = player.getInventory().getItemInMainHand();
double atk = api.getAttribute(item, "ATK");              // 返回 0.0 如果不存在
double def = api.getAttributeOrDefault(item, "DEF", 10.0); // 返回默认值 10.0

// 从实体读取
double hp = api.getEntityAttribute(player, "HP");

// 批量读取所有属性
Map<String, Double> allAttrs = api.getAllAttributes(item);

// 检查属性是否存在
boolean hasCrit = api.hasAttribute(item, "CRIT_CHANCE");

// === 写入属性 ===

// 设置单个属性
api.setAttribute(item, "ATK", 50.0);
api.setAttribute(item, "CRIT_DMG", 2.0);

// 批量设置属性
Map<String, Double> attrs = new HashMap<>();
attrs.put("STR", 15.0);
attrs.put("DEX", 10.0);
attrs.put("INT", 8.0);
api.setAttributes(item, attrs);

// 移除属性
api.removeAttribute(item, "TEMP_BUFF");

// 清除所有属性
api.clearAllAttributes(item);
```

### 属性修改器 (Modifiers)

```java
// 获取修改器管理器
ModifierManager modifierManager = api.getModifierManager();

// 添加 flat 修饰符（固定值加减）
modifierManager.addModifier(
    item,
    "ATK",
    ModifierType.FLAT,
    "weapon_bonus",     // 修饰符唯一 ID
    10.0                // +10 点攻击力
);

// 添加 multiply 修饰符（乘法叠加）
modifierManager.addModifier(
    item,
    "ATK",
    ModifierType.MULTIPLY,
    "rage_buff",
    1.5                 // x1.5 倍率
);

// 计算最终值（应用所有修饰符）
double finalAtk = modifierManager.calculateFinalValue(item, "ATK");
// 结果：base * multipliers + flats

// 移除特定修饰符
modifierManager.removeModifier(item, "ATK", "rage_buff");

// 清除某属性的所有修饰符
modifierManager.clearModifiers(item, "ATK");
```

### 条件查询

```java
// 创建条件查询
AttributeQuery query = AttributeQuery.builder()
    .source(item)                    // 数据源
    .requireAttributes(List.of("ATK", "DEF"))  // 必须存在的属性
    .minValue("ATK", 50.0)           // ATK 最小值
    .maxValue("LEVEL", 100)          // LEVEL 最大值
    .range("QUALITY", 3, 5)         // QUALITY 在 3-5 之间
    .customCondition(attrs -> {     // 自定义条件
        double str = attrs.getOrDefault("STR", 0.0);
        double dex = attrs.getOrDefault("DEX", 0.0);
        return str + dex > 20;       // STR + DEX > 20
    })
    .build();

// 执行查询
boolean matches = query.evaluate();

// 或者获取不匹配的原因
QueryResult result = query.evaluateDetailed();
if (!result.isSuccess()) {
    List<String> reasons = result.getFailureReasons();
    // ["ATK 低于最小值 50.0 (实际: 30.0)", ...]
}
```

### 监听属性变更

```java
@EventHandler
public void onAttributeChange(EmakiAttributeChangeEvent event) {
    String attributeKey = event.getAttributeKey();
    double oldValue = event.getOldValue();
    double newValue = event.getNewValue();
    ItemStack item = event.getItemStack();
    Player player = event.getPlayer();  // 可能为 null（如果不是玩家触发的）

    if (attributeKey.equals("HP") && player != null) {
        // HP 变更时更新生命上限
        double currentMaxHealth = player.getMaxHealth();
        double newMaxHealth = 20.0 + (newValue / 10.0);  // 每 10 点 HP +1 心
        
        Bukkit.getScheduler().runTask(plugin, () -> {
            player.setMaxHealth(newMaxHealth);
            
            // 发送提示
            player.sendActionBar(
                Component.text("❤ 生命上限: ", NamedTextColor.RED)
                    .append(Component.text(String.format("%.0f", newMaxHealth), NamedTextColor.GREEN))
            );
        });
    }
}

@EventHandler
public void onAttributeBatchChange(EmakiAttributeBatchChangeEvent event) {
    // 批量属性变更（如装备更换时）
    Map<String, Double> changes = event.getChangedAttributes();
    
    changes.forEach((key, value) -> {
        plugin.getLogger().info(String.format("属性 %s 变更为 %.2f", key, value));
    });
}
```

### 注册自定义属性

```java
// 在 onEnable() 中注册
@Override
public void onEnable() {
    AttributeAPI api = EmakiAttributeApi.getAttributeAPI();
    
    // 注册新的属性类型
    AttributeDefinition customAttr = AttributeDefinition.builder()
        .key("CUSTOM_EXP_MULTIPLIER")
        .type(AttributeType.DOUBLE)
        .defaultValue(1.0)
        .displayName(Component.text("经验倍率", NamedTextColor.GREEN))
        .description("杀怪获得的经验倍数")
        .minValue(0.5)
        .maxValue(10.0)
        .format("%.2fx")
        .shouldPersist(true)
        .syncToDatabase(true)
        .build();
        
    api.registerAttribute(customAttr);
}

// 在 onDisable() 中注销（可选，建议保留以便其他插件使用）
@Override
public void onDisable() {
    // api.unregisterAttribute("CUSTOM_EXP_MULTIPLIER");
}
```

---

## 高级功能

### 属性继承与覆盖规则

当同一属性存在于多个位置时的优先级：

```mermaid
flowchart TD
    A[最终属性值] --> B{来源优先级}
    
    B --> C[1. 临时 Buff<br/>最高优先级]
    B --> D[2. 物品 Enchantment<br/>附魔效果]
    B --> E[3. 主手物品 PDC<br/>手持武器]
    B --> F[4. 护甲物品 PDC<br/>装备属性]
    B --> G[5. 实体基础属性<br/>玩家/怪物固有]
    B --> H[6. 全局默认值<br/>最低优先级]
    
    C & D & E & F & G & H --> I[按顺序叠加计算]
```

**计算公式：**
```
final_value = base 
            + sum(flat_modifiers) 
            * product(multiply_modifiers)
            + temporary_buffs
```

### 属性模板系统

预定义一组属性组合，可快速应用到物品：

```yaml
# attribute_templates.yml
templates:
  # 武器模板
  sword_common:
    ATK: 10.0
    CRIT_CHANCE: 0.05
    
  sword_rare:
    ATK: 25.0
    CRIT_CHANCE: 0.10
    CRIT_DMG: 1.75
    
  sword_epic:
    ATK: 50.0
    CRIT_CHANCE: 0.15
    CRIT_DMG: 2.0
    LIFESTEAL: 0.05
    
  sword_legendary:
    ATK: 100.0
    CRIT_CHANCE: 0.25
    CRIT_DMG: 2.5
    LIFESTEAL: 0.10
    THORNS: 0.15
    
  # 护甲模板
  armor_light:
    DEF: 5.0
    EVADE: 0.05
    
  armor_heavy:
    DEF: 20.0
    BLOCK_CHANCE: 0.10
    BLOCK_REDUCTION: 0.4
    
  # 饰品模板
  accessory_hp:
    HP: 50.0
    
  accessory_all_stats:
    STR: 5.0
    DEX: 5.0
    INT: 5.0
    VIT: 5.0
    LUK: 5.0
```

使用模板：

```java
// 应用模板到物品
api.applyTemplate(item, "sword_rare");

// 应用模板但覆盖某些值
Map<String, Double> overrides = new HashMap<>();
overrides.put("ATK", 30.0);  // 覆盖为 30
api.applyTemplate(item, "sword_rare", overrides);
```

### 属性依赖与联动

当一个属性变化时，自动触发相关属性的重新计算：

```yaml
# dependencies.yml
dependencies:
  # 当 STR 变化时，重新计算以下派生属性
  STR:
    recalculate:
      - PHYSICAL_ATK         # 物理攻击力受力量影响
      - CARRY_WEIGHT         # 负重量上限
      
  # 当装备总 ATK 变化时
  total_atk:
    derived_from:
      - STR                  # 基础力量
      - weapon_atk           # 武器攻击
      - buff_atk             # Buff 加成
    formula: "STR * 2 + weapon_atk + buff_atk"
    
  # 当品质等级变化时
  quality_level:
    affects:
      - ALL_STATS            # 所有属性按品质倍率调整
    formula: "base_stat * (1 + quality_level * 0.1)"
```

---

## 性能优化

### 批量操作

```java
// 好的做法：批量设置
Map<String, Double> batch = new HashMap<>();
batch.put("ATK", 50.0);
batch.put("DEF", 30.0);
batch.put("HP", 100.0);
api.setAttributes(item, batch);  // 一次性写入 PDC

// 不好的做法：逐个设置
api.setAttribute(item, "ATK", 50.0);   // 3 次 PDC 写入
api.setAttribute(item, "DEF", 30.0);
api.setAttribute(item, "HP", 100.0);
```

### 延迟写入

```java
// 开启延迟写入（收集变更后统一提交）
api.beginBatchWrite(item);

try {
    api.setAttribute(item, "ATK", 50.0);
    api.setAttribute(item, "DEF", 30.0);
    // ... 更多操作
    
    // 提交所有变更
    api.commitBatchWrite(item);
} catch (Exception e) {
    api.rollbackBatchWrite(item);  // 出错回滚
}
```

### 缓存策略

```yaml
# config.yml
cache:
  enabled: true
  
  # 物品属性缓存
  item_cache:
    max_size: 1000
    ttl_seconds: 60        # 缓存 60 秒
    invalidate_on_modify: true  # 修改时自动失效
    
  # 玩家属性缓存
  player_cache:
    max_size: 200
    ttl_seconds: 120       # 玩家缓存时间更长
    save_on_evict: true    # 淘汰时自动保存
```

---

## 故障排查

### 常见问题

**1. 属性未生效**

```yaml
# 可能原因：
# 1. PDC 未正确写入（检查控制台错误）
# 2. 命名空间冲突
# 3. 属性键拼写错误

# 排查命令：
/emakiattr debug inspect-item [手持]
/emakiattr debug list-attributes <player>
```

**2. 属性丢失**

```yaml
# 可能原因：
# 1. 物品被重新创建（未复制 PDC）
# 2. 其他插件清除了 PDC
# 3. 版本升级后命名空间变更

# 解决方案：
# 1. 确保物品复制时保留 PDC
# 2. 检查是否有插件调用 item.getItemMeta().getPersistentDataContainer().clear()
# 3. 备份并迁移旧数据
```

**3. 性能问题**

```yaml
# 可能原因：
# 1. 频繁读写 PDC
# 2. 未使用缓存
# 3. 循环依赖导致无限重算

# 解决方案：
# 1. 使用批量操作
# 2. 启用缓存
# 3. 检查依赖关系图
```

### 调试工具

```bash
# 查看物品详细属性
/emakiattr debug item <player>

# 查看玩家所有属性
/emakiattr debug player <player>

# 手动设置属性（测试用）
/emakiattr debug set <player> <attribute> <value>

# 清除缓存
/emakiattr debug clear-cache [player]

# 导出属性数据
/emakiattr debug export <player> <file>
```

---

## 相关文档

- [伤害引擎](./EmakiAttribute-Damage-Engine.md)
- [资源包](./EmakiAttribute-Resources.md)
- [Forge 品质系统](./EmakiForge-Quality-System.md)
