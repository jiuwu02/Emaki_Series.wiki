# EmakiGem API 文档

本页为开发者提供 EmakiGem 的编程接口说明，包括核心服务类、事件系统和扩展点。

## 概述

EmakiGem 提供了完整的 Java API，允许其他插件：

- 读取和修改宝石状态
- 监听宝石相关事件
- 编程执行镶嵌/取出/升级操作
- 扩展自定义的物品匹配逻辑

### 获取 API 实例

```java
// 获取主插件实例
Plugin gemPlugin = Bukkit.getPluginManager().getPlugin("EmakiGem");
if (gemPlugin instanceof EmakiGemPlugin emakiGem) {
    // 通过插件实例访问服务
    GemInlayService inlayService = emakiGem.getInlayService();
    GemStateService stateService = emakiGem.getStateService();
}
```

## 核心服务接口

### GemStateService（状态管理）

负责读取、修改和持久化装备上的宝石状态。

```java
public interface GemStateService {
    
    /**
     * 从物品获取当前宝石状态
     * @param equipment 目标装备
     * @return GemState（可能为空，表示无镶嵌）
     */
    Optional<GemState> getState(ItemStack equipment);
    
    /**
     * 应用新的宝石状态到装备
     * 会重建装备物品（更新名称/Lore/PDC）
     * @param equipment 原装备
     * @param newState 新状态
     * @return 应用后的新装备 ItemStack
     */
    ItemStack applyState(ItemStack equipment, GemState newState);
    
    /**
     * 解析装备定义
     */
    Optional<GemItemDefinition> resolveDefinition(ItemStack item);
    
    /**
     * 解析宝石定义
     */
    Optional<GemDefinition> resolveGemDefinition(ItemStack item);
}
```

**使用示例**：

```java
// 检查装备上是否有红宝石
public boolean hasRuby(ItemStack weapon) {
    return gemPlugin.getStateService()
        .getState(weapon)
        .map(state -> state.assignments().values().stream()
            .anyMatch(gem -> "ruby_attack".equals(gem.gemId())))
        .orElse(false);
}

// 获取装备上所有已镶嵌的宝石 ID 列表
public List<String> getEmbeddedGems(ItemStack armor) {
    return gemPlugin.getStateService()
        .getState(armor)
        .map(state -> new ArrayList<>(state.assignments().values().stream()
            .map(GemItemInstance::gemId)
            .toList()))
        .orElse(List.of());
}
```

### GemInlayService（镶嵌服务）

处理宝石镶嵌的核心逻辑。

```java
public interface GemInlayService {
    
    /**
     * 尝试将宝石镶嵌到指定插槽
     * 
     * @param player 操作玩家
     * @param equipment 装备物品
     * @param gem 宝石物品
     * @param slotIndex 目标插槽索引
     * @return InlayResult 包含成功/失败信息和原因
     */
    InlayResult inlay(Player player, ItemStack equipment, ItemStack gem, int slotIndex);
    
    /**
     * 验证是否可以镶嵌（不实际执行）
     */
    ValidationResult validateInlay(Player player, ItemStack equipment, 
                                     ItemStack gem, int slotIndex);
}
```

**InlayResult 结构**：

```java
public record InlayResult(
    boolean success,
    String messageKey,           // 本地化消息键
    Map<String, String> variables, // 消息变量
    GemState resultingState      // 成功时的新状态
) {}
```

### GemExtractService（取出服务）

```java
public interface GemExtractService {
    
    /**
     * 取出指定插槽的宝石
     */
    ExtractResult extract(Player player, ItemStack equipment, int slotIndex);
    
    /**
     * 验证取出操作
     */
    ValidationResult validateExtract(Player player, ItemStack equipment, int slotIndex);
}
```

### GemUpgradeService（升级服务）

```java
public interface GemUpgradeService {
    
    /**
     * 升级指定插槽的宝石
     */
    UpgradeResult upgrade(Player player, ItemStack equipment, int slotIndex);
    
    /**
     * 验证升级操作
     */
    ValidationResult validateUpgrade(Player player, ItemStack equipment, int slotIndex);
    
    /**
     * 获取升级预览信息（不实际执行）
     */
    Optional<UpgradePreview> getPreview(ItemStack equipment, int slotIndex);
}
```

### SocketOpenerService（开孔服务）

```java
public interface SocketOpenerService {
    
    /**
     * 使用开孔器解锁预留插槽
     */
    OpenerResult openSlot(Player player, ItemStack equipment, 
                           ItemStack opener, int slotIndex);
    
    /**
     * 验证开孔操作
     */
    ValidationResult validateOpen(Player player, ItemStack equipment,
                                   ItemStack opener, int slotIndex);
}
```

## 数据模型

### GemState（不可变记录）

```java
/**
 * 装备上的完整宝石状态
 * 存储在 PDC 中，线程安全
 */
public record GemState(
    Map<Integer, GemItemInstance> assignments,   // 插槽索引 → 宝石实例
    Set<Integer> openedSlots                      // 已开启的插槽数集合
) {}
```

### GemItemInstance（宝石实例）

```java
/**
 * 单个已镶嵌宝石的运行时实例
 */
public record GemItemInstance(
    String gemId,       // 对应 gems/*.yml 的 id
    int level           // 当前等级 (1 = 基础等级)
) {}
```

### GemDefinition（宝石定义）

从 `gems/*.yml` 加载的静态配置，包含所有等级的信息。

```java
public record GemDefinition(
    String id,
    String displayName,
    String gemType,
    int tier,
    String itemSource,
    Integer customModelData,
    List<String> socketCompatibility,
    // ... 其他配置字段
    
    // 等级映射
    Map<Integer, GemLevelConfig> levels,
    
    // 升级配置
    UpgradeConfig upgrade,
    
    // 镶嵌/取出配置
    InlayCost inlayCost,
    ExtractReturn extractReturn,
    ExtractCost extractCost,
    
    // 外观操作
    List<NameOperation> nameOperations,
    List<LoreOperation> loreOperations,
    
    // 动作链
    List<String> successActions,
    List<String> failureActions
) {}
```

### GemItemDefinition（装备定义）

从 `items/*.yml` 加载的装备配置。

```java
public record GemItemDefinition(
    String id,
    ItemMatchRule match,
    List<SocketSlot> slots,
    int defaultOpenSlots,
    List<String> allowedGemTypes,
    int maxSameType,
    int maxSameId,
    GuiSettings gui,
    List<NameOperation> nameOperations,
    List<LoreOperation> loreOperations
) {}

public record SocketSlot(int index, String type, String displayName) {}
```

## 事件系统

EmakiGem 在关键操作节点触发 Bukkit 事件，允许其他插件监听和干预。

### 事件列表

| 事件类 | 触发时机 | 可取消 |
|--------|----------|--------|
| `GemPreInlayEvent` | 镶嵌前 | ✅ |
| `GemPostInlayEvent` | 镶嵌后 | ❌ |
| `GemPreExtractEvent` | 取出前 | ✅ |
| `GemPostExtractEvent` | 取出后 | ❌ |
| `GemPreUpgradeEvent` | 升级前 | ✅ |
| `GemPostUpgradeEvent` | 升级后 | ❌ |
| `GemPreOpenSlotEvent` | 开孔前 | ✅ |
| `GemPostOpenSlotEvent` | 开孔后 | ❌ |

### 事件使用示例

```java
@EventHandler(priority = EventPriority.HIGH)
public void onGemInlay(GemPreInlayEvent event) {
    Player player = event.getPlayer();
    GemDefinition gem = event.getGemDefinition();
    
    // 自定义限制：VIP 玩家才能镶嵌高级宝石
    if (gem.tier() >= 3 && !player.hasPermission("vip.gem")) {
        event.setCancelled(true);
        player.sendMessage("§c只有 VIP 才能镶嵌高级宝石！");
    }
    
    // 记录日志
    getLogger().info(String.format("%s 尝试镶嵌 %s 到 %s 插槽 #%d",
        player.getName(),
        gem.id(),
        event.getEquipmentDefinition().id(),
        event.getSlotIndex()));
}

@EventHandler
public void onGemUpgrade(GemPostUpgradeEvent event) {
    if (event.isSuccess()) {
        Player player = event.getPlayer();
        int newLevel = event.getNewLevel();
        
        // 给予成就奖励
        if (newLevel >= 5) {
            player.sendMessage("§6✦ 恭喜！你的宝石达到了满级！");
            // 可以在这里触发自定义奖励...
        }
    }
}
```

### 事件字段

#### GemPreInlayEvent / GemPostInlayEvent

| 字段 | 类型 | 说明 |
|------|------|------|
| `player` | Player | 操作玩家 |
| `equipment` | ItemStack | 装备物品 |
| `gem` | ItemStack | 宝石物品 |
| `slotIndex` | int | 目标插槽 |
| `gemDefinition` | GemDefinition | 宝石定义 |
| `equipmentDefinition` | GemItemDefinition | 装备定义 |

#### GemPreUpgradeEvent / GemPostUpgradeEvent

| 字段 | 类型 | 说明 |
|------|------|------|
| `player` | Player | 操作玩家 |
| `equipment` | ItemStack | 装备物品 |
| `slotIndex` | int | 插槽索引 |
| `currentLevel` | int | 当前等级 |
| `targetLevel` | int | 目标等级 |
| `success` | boolean | 是否成功（仅 Post） |
| `penaltyApplied` | String | 失败惩罚类型（仅 Post） |

## 扩展点

### 自定义物品匹配器

通过实现 `GemItemMatcher` 接口可以添加自定义的物品识别逻辑：

```java
// 注册自定义匹配器
gemPlugin.registerMatcher(new MyCustomMatcher());

// 示例：基于 NBT 标签的匹配
public class NBTTagMatcher implements GemItemMatcher {
    @Override
    public boolean matches(ItemStack item, GemItemDefinition definition) {
        // 自定义匹配逻辑
        return item.hasItemMeta() && 
               item.getItemMeta().getPersistentDataContainer()
                   .has(new NamespacedKey("myplugin", "gem_slot"));
    }
}
```

### 自定义属性写入器

如果需要将宝石属性写入到非标准位置（如第三方数据存储），可以实现属性网关：

```java
// 替换默认的 PDC 属性写入器
gemPlugin.setAttributeGateway(new CustomAttributeGateway());
```

### 条件系统集成

可以在宝石操作的验证流程中注入自定义条件：

```yaml
# 在 config.yml 或宝石定义中引用条件
inlay_conditions:
  - type: "permission"
    permission: "gems.inlay.advanced"
    fail_message: "<red>你需要高级镶嵌权限</red>"
  
  - type: "level"
    min_level: 10
    fail_message: "<red>你需要达到 10 级才能镶嵌此宝石</red>"
```

## 最佳实践

### 1. 安全检查

```java
// 始终检查返回值
Optional<GemState> stateOpt = stateService.getState(item);
if (stateOpt.isEmpty()) {
    // 物品没有宝石状态或不是有效装备
    return;
}

GemState state = stateOpt.get();
```

### 2. 异步注意事项

- **GemState 是不可变的 Record**，可安全跨线程传递
- **Bukkit 事件在主线程触发**
- **PDC 读写必须在主线程**
- **经济扣费涉及 Vault 回调，可能阻塞**

### 3. 版本兼容性

```java
// 检查 API 可用性
try {
    Method getStateMethod = EmakiGemPlugin.class.getMethod("getStateService");
    // API 可用
} catch (NoSuchMethodException e) {
    // 版本不兼容，回退方案
}
```

### 4. 性能考虑

- 缓存频繁查询的 GemDefinition 和 GemItemDefinition
- 避免在热路径中重复解析 YAML
- 大批量操作时考虑批量 API（如果有提供）

## 依赖管理

### Maven

```xml
<dependency>
    <groupId>emaki.jiuwu.craft</groupId>
    <artifactId>EmakiGem</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
```

### Gradle

```groovy
compileOnly 'emaki.jiuwu.craft:EmakiGem:1.1.0'
```

### 注意事项

- 设置 `<scope>provided</scope>` —— 运行时由服务器提供
- 确保 `EmakiCoreLib` 也作为 provided 依赖引入
- 如果使用了 Attribute 集成功能，同样需要引入 EmakiAttribute

---

## 下一步

- [常见问题](./EmakiGem-FAQ.md) - 排查集成问题
- [返回首页](./Home.md) - 回到项目总览
