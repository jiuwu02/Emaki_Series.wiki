# Emaki Attribute - API 接口文档

## 概述

本文档详细描述了 Emaki Attribute 的所有公开 API 接口，包括方法签名、参数说明、返回值、使用示例和错误处理机制。

---

## 目录

1. [AttributeService - 属性服务](#attributeservice---属性服务)
2. [DamageEngine - 伤害引擎](#damageengine---伤害引擎)
3. [LoreParser - 词条解析器](#loreparser---词条解析器)
4. [AttributeContributionProvider - 属性贡献提供者](#attributecontributionprovider---属性贡献提供者)
5. [EmakiAttributeDamageEvent - 伤害事件](#emakiattributedamageevent---伤害事件)
6. [数据模型](#数据模型)

---

## AttributeService - 属性服务

### 类定义

```java
package emaki.jiuwu.craft.attribute.service;

public final class AttributeService
```

### 获取实例

```java
EmakiAttributePlugin plugin = EmakiAttributePlugin.getInstance();
AttributeService service = plugin.attributeService();
```

---

### collectItemSnapshot()

```java
public AttributeSnapshot collectItemSnapshot(ItemStack itemStack)
```

收集物品的属性快照。

**参数**：
| 参数名      | 类型      | 说明     |
| ----------- | --------- | -------- |
| `itemStack` | ItemStack | 物品实例 |

**返回值**：`AttributeSnapshot` 属性快照

**说明**：
- 自动解析物品 Lore 中的属性
- 使用 PDC 缓存解析结果
- 空物品或无 Lore 返回空快照

**示例**：

```java
ItemStack sword = player.getInventory().getItemInMainHand();
AttributeSnapshot snapshot = service.collectItemSnapshot(sword);

double physicalAttack = snapshot.values().getOrDefault("physical_attack", 0.0);
player.sendMessage("物理攻击: " + physicalAttack);
```

---

### collectCombatSnapshot()

```java
public AttributeSnapshot collectCombatSnapshot(Player player)
```

收集玩家的战斗属性快照。

**参数**：
| 参数名   | 类型   | 说明     |
| -------- | ------ | -------- |
| `player` | Player | 玩家实例 |

**返回值**：`AttributeSnapshot` 战斗属性快照

**说明**：
- 合并默认属性、装备属性、贡献属性
- 使用 PDC 缓存结果
- 自动检测装备变更

**示例**：

```java
AttributeSnapshot snapshot = service.collectCombatSnapshot(player);

Map<String, Double> values = snapshot.values();
values.forEach((id, value) -> {
    plugin.getLogger().info(id + ": " + value);
});
```

---

### readResourceState()

```java
public ResourceState readResourceState(Player player, String resourceId)
```

读取玩家的资源状态。

**参数**：
| 参数名       | 类型   | 说明     |
| ------------ | ------ | -------- |
| `player`     | Player | 玩家实例 |
| `resourceId` | String | 资源ID   |

**返回值**：`ResourceState` 或 `null`

**示例**：

```java
ResourceState health = service.readResourceState(player, "health");
if (health != null) {
    double current = health.currentValue();
    double max = health.currentMax();
    player.sendMessage("生命值: " + current + "/" + max);
}
```

---

### syncResource()

```java
public ResourceState syncResource(Player player,
                                  ResourceDefinition resourceDefinition,
                                  AttributeSnapshot snapshot,
                                  ResourceSyncReason reason,
                                  Double currentValueOverride)
```

同步资源状态。

**参数**：
| 参数名                 | 类型               | 说明               |
| ---------------------- | ------------------ | ------------------ |
| `player`               | Player             | 玩家实例           |
| `resourceDefinition`   | ResourceDefinition | 资源定义           |
| `snapshot`             | AttributeSnapshot  | 属性快照           |
| `reason`               | ResourceSyncReason | 同步原因           |
| `currentValueOverride` | Double             | 当前值覆盖（可选） |

**返回值**：`ResourceState` 同步后的状态

**示例**：

```java
ResourceDefinition healthDef = service.resourceDefinitions().get("health");
AttributeSnapshot snapshot = service.collectCombatSnapshot(player);

// 设置生命值为 50
service.syncResource(player, healthDef, snapshot, ResourceSyncReason.MANUAL, 50.0);
```

---

### registerContributionProvider()

```java
public void registerContributionProvider(AttributeContributionProvider provider)
```

注册属性贡献提供者。

**参数**：
| 参数名     | 类型                          | 说明       |
| ---------- | ----------------------------- | ---------- |
| `provider` | AttributeContributionProvider | 提供者实例 |

**示例**：

```java
public class ClassBonusProvider implements AttributeContributionProvider {
    @Override
    public String id() {
        return "class_bonus";
    }
    
    @Override
    public int priority() {
        return 100;
    }
    
    @Override
    public Collection<AttributeContribution> collect(Player player) {
        return List.of(
            new AttributeContribution("physical_attack", 20.0, "warrior")
        );
    }
}

service.registerContributionProvider(new ClassBonusProvider());
```

---

### unregisterContributionProvider()

```java
public void unregisterContributionProvider(String providerId)
```

注销属性贡献提供者。

**参数**：
| 参数名       | 类型   | 说明     |
| ------------ | ------ | -------- |
| `providerId` | String | 提供者ID |

---

### applyDamage()

```java
public void applyDamage(LivingEntity attacker,
                        LivingEntity target,
                        String damageTypeId,
                        double baseDamage,
                        DamageContextVariables context)
```

应用伤害计算。

**参数**：
| 参数名       | 类型         | 说明                |
| ------------ | ------------ | ------------------- |
| `attacker`   | LivingEntity | 攻击者（可为 null） |
| `target`     | LivingEntity | 目标                |
| `damageTypeId` | String     | 伤害类型ID（可为 null） |
| `baseDamage` | double       | 基础伤害            |
| `context`    | Map          | 上下文信息          |

**示例**：

```java
DamageContextVariables context = DamageContextVariables.builder()
    .put("cause", "CUSTOM")
    .put("damage_type", "spell")
    .build();

service.applyDamage(attacker, target, "spell", 100.0, context);
```

---

### applyProjectileDamage()

```java
public boolean applyProjectileDamage(Projectile projectile,
                                     LivingEntity target,
                                     double baseDamage,
                                     DamageContextVariables context)
```

应用投射物伤害计算。

---

### resyncAllPlayers()

```java
public void resyncAllPlayers()
```

重新同步所有在线玩家的属性。

---

### resyncPlayer()

```java
public void resyncPlayer(Player player)
```

重新同步指定玩家的属性。

---

### 访问器方法

| 方法                       | 返回类型                          | 说明           |
| -------------------------- | --------------------------------- | -------------- |
| `config()`                 | AttributeConfig                   | 配置对象       |
| `attributeRegistry()`      | AttributeRegistry                 | 属性注册表     |
| `damageTypeRegistry()`     | DamageTypeRegistry                | 伤害类型注册表 |
| `defaultProfileRegistry()` | DefaultProfileRegistry            | 默认配置注册表 |
| `loreFormatRegistry()`     | LoreFormatRegistry                | 词条格式注册表 |
| `presetRegistry()`         | AttributePresetRegistry           | 预设注册表     |
| `loreParser()`             | LoreParser                        | 词条解析器     |
| `damageEngine()`           | DamageEngine                      | 伤害引擎       |
| `resourceDefinitions()`    | Map\<String, ResourceDefinition\> | 资源定义映射   |
| `defaultAttributeValues()` | Map\<String, Double\>             | 默认属性值映射 |

---

## DamageEngine - 伤害引擎

### 类定义

```java
package emaki.jiuwu.craft.attribute.service;

public final class DamageEngine
```

---

### resolve()

```java
public DamageResult resolve(DamageRequest request, DamageTypeDefinition definition)
```

计算伤害结果。

**参数**：
| 参数名       | 类型                 | 说明         |
| ------------ | -------------------- | ------------ |
| `request`    | DamageRequest        | 伤害请求     |
| `definition` | DamageTypeDefinition | 伤害类型定义 |

**返回值**：`DamageResult` 伤害结果

**示例**：

```java
DamageRequest request = new DamageRequest(
    "physical",
    baseDamage,
    attackerSnapshot,
    targetSnapshot,
    DamageContextVariables.builder().put("cause", "ENTITY_ATTACK").build()
);

DamageTypeDefinition damageType = service.resolveDamageType("physical");
DamageResult result = service.damageEngine().resolve(request, damageType);

plugin.getLogger().info("最终伤害: " + result.finalDamage());
plugin.getLogger().info("是否暴击: " + result.critical());
```

---

## LoreParser - 词条解析器

### 类定义

```java
package emaki.jiuwu.craft.attribute.service;

public final class LoreParser
```

---

### parse()

```java
public ParsedLore parse(Collection<String> loreLines)
```

解析 Lore 行集合。

**参数**：
| 参数名      | 类型                 | 说明        |
| ----------- | -------------------- | ----------- |
| `loreLines` | Collection\<String\> | Lore 行集合 |

**返回值**：`ParsedLore` 解析结果

**示例**：

```java
List<String> lore = List.of(
    "物理伤害 +50",
    "暴击率 +10%",
    "生命值 +100"
);

LoreParser.ParsedLore parsed = service.loreParser().parse(lore);
AttributeSnapshot snapshot = parsed.snapshot();

snapshot.values().forEach((id, value) -> {
    plugin.getLogger().info(id + ": " + value);
});
```

---

### render()

```java
public List<String> render(AttributeDefinition definition, double value)
```

渲染属性为 Lore 格式。

**参数**：
| 参数名       | 类型                | 说明     |
| ------------ | ------------------- | -------- |
| `definition` | AttributeDefinition | 属性定义 |
| `value`      | double              | 属性值   |

**返回值**：`List<String>` 渲染后的 Lore 行

**示例**：

```java
AttributeDefinition def = service.attributeRegistry().get("physical_attack");
List<String> lore = service.loreParser().render(def, 50.0);
// 输出: ["物理伤害 +50"]
```

---

### normalizeLore()

```java
public List<String> normalizeLore(Collection<String> loreLines)
```

标准化 Lore（去颜色、去空格）。

**返回值**：标准化后的 Lore 列表

---

## AttributeContributionProvider - 属性贡献提供者

### 接口定义

```java
package emaki.jiuwu.craft.attribute.api;

public interface AttributeContributionProvider {
    
    String id();
    
    int priority();
    
    Collection<AttributeContribution> collect(Player player);
}
```

---

### 实现示例

```java
public class PermissionBonusProvider implements AttributeContributionProvider {
    
    private final Plugin plugin;
    
    public PermissionBonusProvider(Plugin plugin) {
        this.plugin = plugin;
    }
    
    @Override
    public String id() {
        return "permission_bonus";
    }
    
    @Override
    public int priority() {
        return 50;
    }
    
    @Override
    public Collection<AttributeContribution> collect(Player player) {
        List<AttributeContribution> contributions = new ArrayList<>();
        
        if (player.hasPermission("bonus.attack")) {
            contributions.add(new AttributeContribution(
                "physical_attack", 10.0, "permission"
            ));
        }
        
        if (player.hasPermission("bonus.health")) {
            contributions.add(new AttributeContribution(
                "health", 50.0, "permission"
            ));
        }
        
        return contributions;
    }
}
```

---

### AttributeContribution 记录类

```java
public record AttributeContribution(
    String attributeId,  // 属性ID
    double value,        // 属性值
    String sourceId      // 来源ID
)
```

---

## EmakiAttributeDamageEvent - 伤害事件

### 类定义

```java
package emaki.jiuwu.craft.attribute.api;

public final class EmakiAttributeDamageEvent extends Event implements Cancellable
```

---

### 事件属性

| 方法                     | 返回类型              | 说明                  |
| ------------------------ | --------------------- | --------------------- |
| `getAttacker()`          | LivingEntity          | 攻击者                |
| `getTarget()`            | LivingEntity          | 目标                  |
| `getProjectile()`        | Projectile            | 投射物（可能为 null） |
| `getDamageTypeId()`      | String                | 伤害类型ID            |
| `getBaseDamage()`        | double                | 基础伤害              |
| `isCritical()`           | boolean               | 是否暴击              |
| `getRoll()`              | double                | 随机值（0-100）       |
| `getContext()`           | Map\<String, Object\> | 上下文信息            |
| `getVariables()`         | DamageContextVariables | 规范化上下文变量      |
| `getDamageResult()`      | DamageResult          | 伤害结果              |
| `getFinalDamage()`       | double                | 最终伤害              |
| `setFinalDamage(double)` | void                  | 修改最终伤害          |

---

### 监听示例

```java
@EventHandler(priority = EventPriority.NORMAL)
public void onEmakiDamage(EmakiAttributeDamageEvent event) {
    LivingEntity target = event.getTarget();
    
    // 暴击提示
    if (event.isCritical()) {
        target.sendMessage("§c§l暴击！");
    }
    
    // 伤害减免
    if (target instanceof Player player) {
        if (player.hasPermission("damage.reduction.50")) {
            event.setFinalDamage(event.getFinalDamage() * 0.5);
        }
    }
    
    // 记录伤害日志
    plugin.getLogger().info(String.format(
        "伤害: %s -> %s, 类型: %s, 基础: %.1f, 最终: %.1f, 暴击: %s",
        event.getAttacker() != null ? event.getAttacker().getName() : "未知",
        target.getName(),
        event.getDamageTypeId(),
        event.getBaseDamage(),
        event.getFinalDamage(),
        event.isCritical() ? "是" : "否"
    ));
}
```

---

## 数据模型

### AttributeSnapshot

```java
public record AttributeSnapshot(
    int schemaVersion,          // 版本号
    String sourceSignature,     // 来源签名
    Map<String, Double> values, // 属性值映射
    long timestamp              // 时间戳
)
```

---

### DamageContextVariables

```java
public record DamageContextVariables(
    Map<String, Object> values
)
```

上下文变量包装对象，会把键规范化为小写下划线格式。

---

### DamageContext

```java
public record DamageContext(
    LivingEntity attacker,
    LivingEntity target,
    Projectile projectile,
    EntityDamageEvent.DamageCause cause,
    String damageTypeId,
    double sourceDamage,
    double baseDamage,
    AttributeSnapshot attackerSnapshot,
    AttributeSnapshot targetSnapshot,
    DamageContextVariables variables
)
```

---

### AttributeDefinition

```java
public record AttributeDefinition(
    String id,                      // 属性ID
    String displayName,             // 显示名称
    List<String> aliases,           // 别名列表
    AttributeValueKind valueKind,   // 值类型
    AttributeTargetType targetType, // 目标类型
    String targetId,                // 目标ID
    double defaultValue,            // 默认值
    Double minValue,                // 最小值
    Double maxValue,                // 最大值
    boolean allowNegative,          // 允许负值
    int priority,                   // 优先级
    String loreFormatId,            // 词条格式ID
    List<String> lorePatterns,      // 匹配正则
    String description              // 描述
)
```

---

### DamageTypeDefinition

```java
public record DamageTypeDefinition(
    String id,                          // 伤害类型ID
    String displayName,                 // 显示名称
    List<String> aliases,               // 别名列表
    Set<String> allowedEvents,          // 允许事件
    boolean hardLock,                   // 硬锁定
    List<DamageStageDefinition> stages, // 伤害阶段
    RecoveryDefinition recovery,        // 回复定义
    String description,                 // 描述
    String attackerMessage,             // 攻击者消息
    String targetMessage                // 目标消息
)
```

---

### RecoveryDefinition

```java
public record RecoveryDefinition(
    DamageStageSource source,
    DamageStageSource resistanceSource,
    List<String> flatAttributes,
    List<String> percentAttributes,
    List<String> resistanceAttributes,
    String expression,
    Double minResult,
    Double maxResult
)
```

---

### DamageStageDefinition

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

---

### DamageRequest

```java
public record DamageRequest(
    DamageContext damageContext
)
```

---

### DamageResult

```java
public record DamageResult(
    String damageTypeId,        // 伤害类型ID
    double finalDamage,         // 最终伤害
    boolean critical,           // 是否暴击
    double roll,                // 随机值
    Map<String, Double> stageValues, // 阶段值
    DamageContext damageContext // 上下文
)
```

---

### ResourceDefinition

```java
public record ResourceDefinition(
    String id,              // 资源ID
    String displayName,     // 显示名称
    double defaultMax,      // 默认上限
    double minMax,          // 最小上限
    double maxMax,          // 最大上限
    boolean syncToBukkit,   // 同步到Bukkit
    boolean fullOnInit,     // 初始化填满
    double regenPerSecond   // 每秒回复
)
```

---

### ResourceState

```java
public record ResourceState(
    String id,              // 资源ID
    double defaultMax,      // 基础上限
    double bonusMax,        // 加成上限
    double currentMax,      // 当前上限
    double currentValue,    // 当前值
    String sourceSignature, // 来源签名
    int schemaVersion       // 版本号
)
```

---

## 枚举类型

### AttributeValueKind

```java
public enum AttributeValueKind {
    FLAT,      // 固定值
    PERCENT,   // 百分比
    CHANCE,    // 几率
    REGEN,     // 回复
    RESOURCE,  // 资源
    SKILL,     // 技能
    DERIVED    // 派生
}
```

---

### AttributeTargetType

```java
public enum AttributeTargetType {
    DAMAGE,   // 伤害
    RESOURCE, // 资源
    SKILL,    // 技能
    GENERIC   // 通用
}
```

---

### DamageStageKind

```java
public enum DamageStageKind {
    FLAT_PERCENT, // 固定值+百分比
    CUSTOM        // 自定义表达式
}
```

---

### DamageStageSource

```java
public enum DamageStageSource {
    ATTACKER, // 攻击者
    TARGET,   // 目标
    CONTEXT   // 上下文
}
```

---

### DamageStageMode

```java
public enum DamageStageMode {
    ADD,      // 加法
    SUBTRACT  // 减法
}
```

---

### ResourceSyncReason

```java
public enum ResourceSyncReason {
    INITIALIZE,    // 初始化
    EQUIPMENT,     // 装备变更
    HEALTH_CHANGE, // 生命值变化
    REGEN,         // 回复
    MANUAL         // 手动
}
```

---

## 最佳实践

### 1. 缓存服务实例

```java
public class MyPlugin extends JavaPlugin {
    
    private AttributeService attributeService;
    
    @Override
    public void onEnable() {
        EmakiAttributePlugin attributePlugin = (EmakiAttributePlugin) 
            getServer().getPluginManager().getPlugin("Emaki_Attribute");
        
        if (attributePlugin != null && attributePlugin.isEnabled()) {
            this.attributeService = attributePlugin.attributeService();
        }
    }
}
```

### 2. 异步处理大量查询

```java
getServer().getScheduler().runTaskAsynchronously(plugin, () -> {
    for (Player player : Bukkit.getOnlinePlayers()) {
        AttributeSnapshot snapshot = attributeService.collectCombatSnapshot(player);
        // 处理快照...
    }
});
```

### 3. 使用贡献提供者扩展属性

```java
public class SetBonusProvider implements AttributeContributionProvider {
    
    private final Map<UUID, Set<String>> playerSets = new ConcurrentHashMap<>();
    
    @Override
    public Collection<AttributeContribution> collect(Player player) {
        List<AttributeContribution> contributions = new ArrayList<>();
        Set<String> equippedSets = playerSets.get(player.getUniqueId());
        
        if (equippedSets.contains("dragon")) {
            contributions.add(new AttributeContribution("physical_attack", 50.0, "dragon_set"));
            contributions.add(new AttributeContribution("physical_crit_rate", 10.0, "dragon_set"));
        }
        
        return contributions;
    }
}
```

---

## 下一步

- [常见问题](Emaki_Attribute-常见问题) - 问题解答与故障排查
- [属性系统](Emaki_Attribute-属性系统) - 属性定义与词条解析
- [伤害系统](Emaki_Attribute-伤害系统) - 伤害计算流程
- [MythicMobs 集成](Emaki_Attribute-MythicMobs集成) - MythicMobs 技能与条件

---

## 进阶API

### AttributeSnapshotCollector - 属性快照收集器

属性快照收集器负责从多个来源收集和合并属性值，是属性系统的核心组件。

#### 收集流程

```
1. 默认属性值（DefaultProfile）
      ↓
2. 装备属性（主手、副手、头盔、胸甲、护腿、靴子）
      ↓
3. 贡献提供者（Contribution Providers）
      ↓
4. 派生属性计算
      ↓
5. 缓存验证与存储
```

#### 物品快照收集

```java
AttributeSnapshot snapshot = collector.collectItemSnapshot(itemStack);
```

**收集逻辑**：
1. 检查物品是否有 Lore
2. 标准化 Lore 内容（去颜色代码、去空格）
3. 使用 LoreParser 解析属性
4. 验证缓存签名，命中则返回缓存
5. 未命中则重新解析并缓存结果

#### 战斗快照收集

```java
AttributeSnapshot snapshot = collector.collectCombatSnapshot(player);
AttributeSnapshot snapshot = collector.collectCombatSnapshot(livingEntity);
```

**收集逻辑**：
1. 加载默认属性值
2. 遍历装备槽位，收集每个物品的属性快照
3. 合并所有装备属性
4. 调用所有注册的贡献提供者
5. 应用派生属性计算
6. 生成签名并缓存

---

### ProjectileDamageSnapshot - 投射物伤害快照

投射物伤害快照用于存储投射物发射时的攻击者属性，确保伤害计算使用正确的属性值。

#### 类定义

```java
package emaki.jiuwu.craft.attribute.model;

public record ProjectileDamageSnapshot(
    UUID projectileId,      // 投射物UUID
    UUID shooterId,         // 射手UUID
    AttributeSnapshot snapshot, // 射手属性快照
    String damageTypeId,    // 伤害类型ID
    double baseDamage,      // 基础伤害
    long timestamp          // 时间戳
)
```

#### 使用场景

当玩家发射箭矢时，系统会记录玩家当前的属性快照。当箭矢命中目标时，使用记录的快照进行伤害计算，而不是重新收集属性。

**优势**：
- 避免属性变化导致的伤害不一致
- 支持延迟命中（如长距离射击）
- 确保伤害计算的公平性

#### 存储与读取

```java
// 存储投射物快照
service.storeProjectileSnapshot(projectile, snapshot, "physical", baseDamage);

// 读取投射物快照
ProjectileDamageSnapshot snapshot = service.readProjectileSnapshot(projectile);
```

#### 自动清理

系统会自动清理过期的投射物快照（默认 TTL 为 5 分钟），防止内存泄漏。

---

### AttributeContributionProvider - 属性贡献提供者详解

属性贡献提供者是扩展属性系统的核心接口，允许第三方插件动态添加属性值。

#### 接口定义

```java
public interface AttributeContributionProvider {
    
    String id();
    
    int priority();
    
    Collection<AttributeContribution> collect(LivingEntity entity);
}
```

#### 优先级规则

- 优先级数值越大，越先被调用
- 同优先级按 ID 字典序排列
- 建议范围：0-1000

#### 完整实现示例

```java
public class SetBonusProvider implements AttributeContributionProvider {
    
    private final Plugin plugin;
    private final Map<String, SetBonus> setBonuses = new HashMap<>();
    
    public SetBonusProvider(Plugin plugin) {
        this.plugin = plugin;
        loadSetBonuses();
    }
    
    @Override
    public String id() {
        return "set_bonus";
    }
    
    @Override
    public int priority() {
        return 100;
    }
    
    @Override
    public Collection<AttributeContribution> collect(LivingEntity entity) {
        if (!(entity instanceof Player player)) {
            return List.of();
        }
        
        List<AttributeContribution> contributions = new ArrayList<>();
        Map<String, Integer> equippedSets = countEquippedSets(player);
        
        for (Map.Entry<String, Integer> entry : equippedSets.entrySet()) {
            String setId = entry.getKey();
            int count = entry.getValue();
            
            SetBonus bonus = setBonuses.get(setId);
            if (bonus == null || count < bonus.requiredCount()) {
                continue;
            }
            
            for (Map.Entry<String, Double> attr : bonus.attributes().entrySet()) {
                contributions.add(new AttributeContribution(
                    attr.getKey(),
                    attr.getValue(),
                    setId + "_set_" + count
                ));
            }
        }
        
        return contributions;
    }
    
    private Map<String, Integer> countEquippedSets(Player player) {
        Map<String, Integer> counts = new HashMap<>();
        PlayerInventory inv = player.getInventory();
        
        for (ItemStack item : List.of(
            inv.getHelmet(),
            inv.getChestplate(),
            inv.getLeggings(),
            inv.getBoots()
        )) {
            if (item == null) continue;
            
            String setId = readSetId(item);
            if (setId != null) {
                counts.merge(setId, 1, Integer::sum);
            }
        }
        
        return counts;
    }
    
    private String readSetId(ItemStack item) {
        // 从物品 NBT 或 Lore 读取套装ID
        return null;
    }
    
    private void loadSetBonuses() {
        // 从配置文件加载套装奖励
    }
}

record SetBonus(String id, int requiredCount, Map<String, Double> attributes) {}
```

#### 注册与注销

```java
// 注册
AttributeContributionProvider provider = new SetBonusProvider(plugin);
attributeService.registerContributionProvider(provider);

// 注销
attributeService.unregisterContributionProvider("set_bonus");
```

---

### VanillaAttributeSynchronizer - 原版属性同步器

原版属性同步器负责将 Emaki 属性同步到 Minecraft 原版属性系统。

#### 支持的原版属性

| Emaki 属性目标     | 原版属性                    |
| ------------------ | --------------------------- |
| `speed`            | `GENERIC_MOVEMENT_SPEED`    |
| `attack_speed`     | `GENERIC_ATTACK_SPEED`      |
| `max_health`       | `GENERIC_MAX_HEALTH`        |
| `block_interaction_range` | `PLAYER_BLOCK_INTERACTION_RANGE` |
| `entity_interaction_range` | `PLAYER_ENTITY_INTERACTION_RANGE` |
| `entity_scale`     | `GENERIC_SCALE`             |

#### 同步机制

```java
// 自动同步（在属性收集后）
service.syncVanillaAttributes(player, snapshot);

// 手动触发
service.resyncPlayer(player);
```

#### 配置示例

```yaml
# attributes/speed.yml
id: speed
display_name: "移动速度"
target_type: VANILLA
target_id: speed
value_kind: PERCENT
default_value: 0.0
```

---

### AttributeDamageCoordinator - 伤害协调器

伤害协调器负责处理伤害事件的完整生命周期。

#### 处理流程

```
EntityDamageEvent
      ↓
1. 检查是否为 Emaki 管理的伤害类型
      ↓
2. 收集攻击者和目标的属性快照
      ↓
3. 调用 DamageEngine 计算伤害
      ↓
4. 触发 EmakiAttributeDamageEvent
      ↓
5. 应用回复效果（吸血等）
      ↓
6. 发送战斗消息
      ↓
7. 更新原版伤害值
```

#### API调用

```java
// 直接应用伤害
service.applyDamage(attacker, target, "physical", 100.0, context);

// 应用投射物伤害
service.applyProjectileDamage(projectile, target, 50.0, context);
```

---

### AttributeResourceCoordinator - 资源协调器

资源协调器负责管理玩家的资源状态（生命值、法力值等）。

#### 资源同步时机

| 时机           | 触发条件                     |
| -------------- | ---------------------------- |
| `INITIALIZE`   | 玩家加入服务器               |
| `EQUIPMENT`    | 装备变更                     |
| `HEALTH_CHANGE`| 生命值变化                   |
| `REGEN`        | 定时回复                     |
| `MANUAL`       | 手动调用                    |

#### 资源状态管理

```java
// 读取资源状态
ResourceState health = service.readResourceState(player, "health");
double current = health.currentValue();
double max = health.currentMax();

// 同步资源
service.syncResource(player, resourceDef, snapshot, ResourceSyncReason.MANUAL, null);

// 设置当前值
service.syncResource(player, resourceDef, snapshot, ResourceSyncReason.MANUAL, 50.0);
```

#### 自动回复

系统会根据属性的 `REGEN` 类型自动计算每秒回复量：

```yaml
# attributes/health_regen.yml
id: health_regen
display_name: "生命回复"
target_type: RESOURCE
target_id: health
value_kind: REGEN
```

---

### 缓存机制

属性系统使用多层缓存优化性能。

#### 缓存层级

```
1. 物品快照缓存（PDC存储）
   - 键：物品实例
   - 值：AttributeSnapshot
   - 签名：Lore内容 + 属性定义签名

2. 战斗快照缓存（PDC存储）
   - 键：玩家/实体
   - 值：AttributeSnapshot
   - 签名：装备签名 + 默认属性签名

3. 资源状态缓存（PDC存储）
   - 键：玩家 + 资源ID
   - 值：ResourceState
```

#### 缓存失效

缓存会在以下情况自动失效：
- 装备变更
- 属性定义更新
- 配置重载
- 手动调用 `resyncPlayer()`

#### 性能建议

1. **避免频繁重载**：配置重载会清除所有缓存
2. **使用贡献提供者**：比直接修改物品更高效
3. **批量操作时使用异步**：大量玩家查询建议异步处理
