 # API参考

本文档面向插件开发者，介绍如何在您的插件中集成和使用 EmakiAttribute 提供的API。

## 依赖配置

### Maven

在 `pom.xml` 中添加依赖：

```xml
<dependency>
    <groupId>emaki.jiuwu.craft</groupId>
    <artifactId>EmakiAttribute</artifactId>
    <version>1.2.0</version>
    <scope>provided</scope>
</dependency>
```

### Gradle

在 `build.gradle` 中添加依赖：

```groovy
dependencies {
    compileOnly 'emaki.jiuwu.craft:EmakiAttribute:1.2.0'
}
```

### plugin.yml 配置

```yaml
name: MyPlugin
depend:
  - EmakiCoreLib
  - EmakiAttribute
```

## 核心API

### AttributeService

属性服务提供属性查询和管理功能。

```java
public interface AttributeService {
    AttributeSnapshot getSnapshot(LivingEntity entity);
    double getAttributeValue(LivingEntity entity, String attributeId);
    void setBaseAttributeValue(LivingEntity entity, String attributeId, double value);
    void addAttributeModifier(LivingEntity entity, String attributeId, AttributeModifier modifier);
    void removeAttributeModifier(LivingEntity entity, String attributeId, String modifierId);
}
```

**使用示例**：

```java
public class MyPlugin extends JavaPlugin {
    
    private AttributeService attributeService;
    
    @Override
    public void onEnable() {
        attributeService = Bukkit.getServicesManager().load(AttributeService.class);
    }
    
    public double getPlayerPhysicalAttack(Player player) {
        return attributeService.getAttributeValue(player, "physical_attack");
    }
    
    public void boostPlayerDamage(Player player, double amount) {
        AttributeModifier modifier = AttributeModifier.builder()
            .id("temp_damage_boost")
            .value(amount)
            .operation(AttributeOperation.ADD)
            .duration(Duration.ofMinutes(5))
            .build();
        
        attributeService.addAttributeModifier(player, "physical_attack", modifier);
    }
}
```

### AttributeSnapshot

属性快照包含实体的所有属性数据。

```java
public class AttributeSnapshot {
    public String getEntityId();
    public double getAttributeValue(String attributeId);
    public Map<String, Double> getAllAttributes();
    public boolean hasAttribute(String attributeId);
}
```

**使用示例**：

```java
AttributeSnapshot snapshot = attributeService.getSnapshot(player);

double physicalAttack = snapshot.getAttributeValue("physical_attack");
double physicalDefense = snapshot.getAttributeValue("physical_defense");

Map<String, Double> allAttributes = snapshot.getAllAttributes();
allAttributes.forEach((id, value) -> {
    getLogger().info(id + ": " + value);
});
```

### DamageEngine

伤害引擎提供自定义伤害处理功能。

```java
public interface DamageEngine {
    DamageResult calculateDamage(DamageRequest request);
    void applyDamage(DamageContext context, DamageResult result);
}
```

**使用示例**：

```java
public void dealCustomDamage(Player attacker, LivingEntity target, String damageType, double baseDamage) {
    DamageEngine damageEngine = Bukkit.getServicesManager().load(DamageEngine.class);
    
    DamageRequest request = DamageRequest.builder()
        .attacker(attacker)
        .target(target)
        .damageTypeId(damageType)
        .baseDamage(baseDamage)
        .build();
    
    DamageResult result = damageEngine.calculateDamage(request);
    damageEngine.applyDamage(request.toContext(), result);
}
```

## 事件系统

### EmakiAttributeDamageEvent

伤害事件在伤害计算完成后、应用伤害前触发。

```java
public final class EmakiAttributeDamageEvent extends Event implements Cancellable {
    
    public LivingEntity getAttacker();
    public LivingEntity getTarget();
    public Projectile getProjectile();
    
    public String getDamageTypeId();
    public double getBaseDamage();
    public double getFinalDamage();
    public void setFinalDamage(double damage);
    
    public boolean isCritical();
    public DamageContext getDamageContext();
    public DamageResult getDamageResult();
    
    @Override
    public boolean isCancelled();
    @Override
    public void setCancelled(boolean cancel);
}
```

**监听示例**：

```java
@EventHandler(priority = EventPriority.NORMAL)
public void onEmakiDamage(EmakiAttributeDamageEvent event) {
    LivingEntity attacker = event.getAttacker();
    LivingEntity target = event.getTarget();
    
    if (event.isCritical()) {
        getLogger().info(attacker.getName() + " 对 " + target.getName() + " 造成暴击!");
    }
    
    if (hasDamageReduction(target)) {
        double reducedDamage = event.getFinalDamage() * 0.5;
        event.setFinalDamage(reducedDamage);
    }
    
    if (shouldCancelDamage(attacker, target)) {
        event.setCancelled(true);
    }
}
```

### 事件优先级

建议使用以下优先级：

| 优先级    | 用途                 |
| --------- | -------------------- |
| `LOWEST`  | 最早处理，用于预处理 |
| `LOW`     | 常规修改             |
| `NORMAL`  | 标准处理（推荐）     |
| `HIGH`    | 后期修改             |
| `HIGHEST` | 最终处理             |
| `MONITOR` | 仅监听，不修改       |

## 属性贡献

### AttributeContribution

通过实现 `AttributeContribution` 接口为实体提供额外的属性值。

```java
public interface AttributeContribution {
    String getContributionId();
    int getPriority();
    Map<String, Double> contributeAttributes(LivingEntity entity);
}
```

**实现示例**：

```java
public class ClassAttributeContribution implements AttributeContribution {
    
    @Override
    public String getContributionId() {
        return "class_attributes";
    }
    
    @Override
    public int getPriority() {
        return 100;
    }
    
    @Override
    public Map<String, Double> contributeAttributes(LivingEntity entity) {
        Map<String, Double> attributes = new HashMap<>();
        
        PlayerClass playerClass = getClassManager().getClass(entity.getUniqueId());
        if (playerClass != null) {
            attributes.put("physical_attack", playerClass.getBaseAttack());
            attributes.put("physical_defense", playerClass.getBaseDefense());
        }
        
        return attributes;
    }
}
```

### 注册贡献者

```java
AttributeContributionProvider provider = Bukkit.getServicesManager()
    .load(AttributeContributionProvider.class);

provider.registerContribution(new ClassAttributeContribution());
```

## PlaceholderAPI 集成

EmakiAttribute 自动注册 PlaceholderAPI 占位符。

### 可用占位符

| 占位符                     | 说明       |
| -------------------------- | ---------- |
| `%emaki_physical_attack%`  | 物理攻击力 |
| `%emaki_physical_defense%` | 物理防御   |
| `%emaki_health%`           | 当前生命值 |
| `%emaki_max_health%`       | 最大生命值 |
| `%emaki_mana%`             | 当前法力值 |
| `%emaki_max_mana%`         | 最大法力值 |
| `%emaki_attribute_<id>%`   | 任意属性值 |

### 在代码中使用

```java
public String getAttributePlaceholder(Player player, String attributeId) {
    return PlaceholderAPI.setPlaceholders(player, "%emaki_" + attributeId + "%");
}
```

## 自定义伤害类型触发

### 通过API触发

```java
public void dealSkillDamage(Player caster, LivingEntity target, double damage) {
    DamageEngine engine = Bukkit.getServicesManager().load(DamageEngine.class);
    
    DamageRequest request = DamageRequest.builder()
        .attacker(caster)
        .target(target)
        .damageTypeId("skill")
        .baseDamage(damage)
        .contextVariable("skill_name", "Fireball")
        .build();
    
    DamageResult result = engine.calculateDamage(request);
    
    if (result != null && result.finalDamage() > 0) {
        engine.applyDamage(request.toContext(), result);
    }
}
```

### 通过动作系统触发

```yaml
action:
  - 'damage target=%target% type=skill amount=100'
```

## 资源管理

### ResourceManagementService

资源管理服务提供生命值、法力值等资源的管理功能。

```java
public interface ResourceManagementService {
    double getResource(LivingEntity entity, String resourceId);
    double getMaxResource(LivingEntity entity, String resourceId);
    void setResource(LivingEntity entity, String resourceId, double value);
    void addResource(LivingEntity entity, String resourceId, double amount);
    void removeResource(LivingEntity entity, String resourceId, double amount);
}
```

**使用示例**：

```java
ResourceManagementService resourceService = Bukkit.getServicesManager()
    .load(ResourceManagementService.class);

public void consumeMana(Player player, double amount) {
    double currentMana = resourceService.getResource(player, "mana");
    
    if (currentMana >= amount) {
        resourceService.removeResource(player, "mana", amount);
        castSpell(player);
    } else {
        player.sendMessage("<red>法力不足!</red>");
    }
}
```

## 最佳实践

### 1. 使用服务管理器

```java
// 推荐
AttributeService service = Bukkit.getServicesManager().load(AttributeService.class);

// 不推荐
EmakiAttributePlugin plugin = (EmakiAttributePlugin) Bukkit.getPluginManager().getPlugin("EmakiAttribute");
```

### 2. 检查服务可用性

```java
AttributeService service = Bukkit.getServicesManager().load(AttributeService.class);
if (service == null) {
    getLogger().warning("EmakiAttribute 服务不可用");
    return;
}
```

### 3. 异步处理大量属性查询

```java
Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {
    AttributeSnapshot snapshot = attributeService.getSnapshot(player);
    // 处理属性数据
});
```

### 4. 正确处理事件取消

```java
@EventHandler
public void onDamage(EmakiAttributeDamageEvent event) {
    if (event.isCancelled()) {
        return;
    }
    // 处理逻辑
}
```

## 下一步

- [属性定义](EmakiAttribute-Attribute-Definition) - 学习创建自定义属性
- [伤害类型](EmakiAttribute-Damage-Types) - 了解伤害计算系统
- [EmakiCoreLib API](EmakiCoreLib-API-Reference) - 核心库API参考
