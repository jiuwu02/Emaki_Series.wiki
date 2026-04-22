# CoreLib 物品源系统 (Item Sources) v3.2.0

物品源系统是 EmakiCoreLib v3.2.0 提供的**统一物品识别与解析框架**。它允许系统识别来自不同插件的自定义物品，并为 GUI、配方、锻造等模块提供统一的物品处理接口。

## 系统架构

```mermaid
graph TB
    subgraph 输入层["输入格式"]
        KEYED["带键格式<br/>plugin:id"]
        NAMESPACED["命名空间格式<br/>namespace:key"]
        VANILLA["原版格式<br/>minecraft:stone"]
    end

    subgraph 解析层["ItemSourceParser"]
        REGISTRY["源注册表<br/>ItemSourceRegistry"]
        RESOLVER["解析器链<br/>Resolver Chain"]
        CACHE["解析缓存<br/>Parse Cache"]
    end

    subgraph 实现层["内置实现"]
        MINECRAFT["Minecraft 源<br/>(原版物品)"]
        MMOITEMS["MMOItems 源"]
        ITEMSADDER["ItemsAdder 源"]
        NEXO["Nexo 源"]
        NEIGE["NeigeItems 源"]
        CRAFT["CraftEngine 源"]
        CUSTOM["自定义源 API"]
    end

    subgraph 输出层["统一输出"]
        ITEMSTACK["ItemStack"]
        META["ItemMeta<br/>(含 PDC)"]
        IDENTIFIER["唯一标识符"]
    end

    KEYED & NAMESPACED & VANILLA --> REGISTRY
    REGISTRY --> RESOLVER
    RESOLVER --> CACHE
    CACHE --> MINECRAFT & MMOITEMS & ITEMSADDER & NEXO & NEIGE & CRAFT & CUSTOM
    MINECRAFT & MMOITEMS & ITEMSADDER & NEXO & NEIGE & CRAFT & CUSTOM --> ITEMSTACK & META & IDENTIFIER
```

### 核心特性

- **多插件支持** - 原生支持 Minecraft、MMOItems、ItemsAdder、Nexo、NeigeItems、CraftEngine 等
- **统一标识符** - 使用 `plugin:id` 格式统一表示所有物品
- **智能解析** - 自动检测输入格式并路由到正确的解析器
- **缓存机制** - 解析结果缓存，提升性能
- **可扩展性** - 通过 API 注册自定义物品源
- **错误恢复** - 解析失败时优雅降级，返回默认值或抛出明确异常

***

## 支持的物品源

### 内置物品源列表

| 源 ID           | 插件名称       | 格式前缀          | 说明               | 依赖状态 |
| -------------- | ---------- | ------------- | ---------------- | ---- |
| `minecraft`    | Minecraft  | `minecraft:`  | 原版物品             | 无需依赖 |
| `mi`           | MMOItems   | `mi:`         | MMOItems 物品      | 软依赖  |
| `ia`           | ItemsAdder | `ia:`         | ItemsAdder 自定义物品 | 软依赖  |
| `nexo`         | Nexo       | `nexo:`       | Nexo 物品          | 软依赖  |
| `ni`           | NeigeItems | `ni:`         | NeigeItems 自定义物品 | 软依赖  |
| `craftengine`  | CraftEngine | `craftengine:` | CraftEngine 物品    | 软依赖  |

### 物品标识符格式

#### 标准格式 (推荐)

```
plugin:item_id
```

示例：

```yaml
# 原版物品
minecraft:diamond_sword
minecraft:nether_star

# MMOItems 物品
mi:weapon_flame_sword
mi:armor_dragon_helmet

# ItemsAdder 物品
ia:custom_magic_wand
ia:rare_gem

# Nexo 物品
nexo:epic_bow
nexo:legendary_axe
```

#### 命名空间格式（兼容）

```
namespace:key
```

此格式与标准格式相同，只是语义上的区分。Emaki 会自动将两者视为同一格式。

***

## 配置方式

### config.yml 全局配置

```yaml
item_sources:
  # 启用的物品源（只加载列出的源）
  enabled:
    - minecraft       # 必须启用
    - mi              # 如已安装 MMOItems
    - ia              # 如已安装 ItemsAdder
    - nexo              # 如已安装 Nexo
    - ni                # 如已安装 NeigeItems
    - craftengine       # 如已安装 CraftEngine
  
  # 默认物品源（未指定前缀时使用）
  default_source: minecraft
  
  # 缓存配置
  cache:
    enabled: true
    max_size: 1000           # 最大缓存条目数
    ttl_seconds: 300         # 缓存有效期（5 分钟）
    
  # 解析失败时的行为
  on_parse_error:
    log_warning: true        # 记录警告日志
    return_air: false        # 是否返回空气物品（false 则抛出异常）
    fallback_material: BARRIER  # 降级使用的材质
    
  # 特定源的配置
  sources_config:
    mi:
      type_cache_enabled: true       # 类型缓存
      stat_cache_enabled: true       # 属性缓存
      reload_on_config_change: true   # 配置变更时重新加载
      
    ia:
      namespace_fallback: "itemsadder"  # 备用命名空间
      load_delay_ticks: 100             # 服务器启动后延迟加载（tick）
      
    ni:
      namespace_fallback: "neigeitems"
      load_delay_ticks: 100
      
    craftengine:
      namespace_fallback: "craftengine"
      load_delay_ticks: 100
```

### 在配方中使用

```yaml
recipes:
  flame_sword_forge:
    result:
      item: "mi:weapon_flame_sword_enhanced"
      
    ingredients:
      base:
        item: "mi:weapon_flame_sword"
        
      materials:
        - item: "minecraft:blaze_rod"
          amount: 5
          
        - item: "minecraft:nether_star"
          amount: 1
          
        - item: "ia:fire_essence"     # ItemsAdder 物品
          amount: 3
```

### 在 GUI 中使用

```yaml
slots:
  "19":
    type: INPUT
    accept_filter:
      - "minecraft:*"
      - "mi:*"
      - "ia:*"
      - "nexo:*"
      
  "20":
    type: INPUT
    accept_filter:
      - "minecraft:diamond_*"     # 钻石系列
      - "mi:armor_*"            # 所有护甲
```

***

## API 使用

### 基本解析

```java
// 获取 ItemSourceManager
ItemSourceManager sourceManager = EmakiCoreLib.getApi().getItemSourceManager();

// 解析物品标识符为 ItemStack
try {
    ItemStack item = sourceManager.parse("mmoi:weapon_flame_sword");
    player.getInventory().addItem(item);
} catch (ItemParseException e) {
    player.sendMessage("无法解析物品: " + e.getMessage());
}

// 批量解析
List<String> identifiers = List.of(
    "minecraft:diamond",
    "mi:armor_dragon_chestplate",
    "ia:magic_scroll"
);

Map<String, ItemStack> items = sourceManager.parseAll(identifiers);
```

### 判断物品来源

```java
// 获取物品的来源信息
Optional<ItemSourceInfo> info = sourceManager.getItemSource(itemStack);

if (info.isPresent()) {
    ItemSourceInfo source = info.get();
    
    String pluginId = source.getPluginId();      // "mmoi"
    String itemId = source.getItemId();          // "weapon_flame_sword"
    String fullId = source.getFullIdentifier();  // "mmoi:weapon_flame_sword"
    
    System.out.println("物品来自: " + pluginId);
}
```

### 注册自定义物品源

```java
// 创建自定义物品源
public class MyPluginItemSource implements ItemSource {

    @Override
    public String getSourceId() {
        return "myplugin";  // 唯一源 ID
    }

    @Override
    public boolean canParse(String identifier) {
        return identifier.startsWith("myplugin:");
    }

    @Override
    public Optional<ItemStack> parse(String identifier) {
        String itemId = identifier.substring("myplugin:".length());
        
        // 从你的插件数据中获取物品
        CustomItem customItem = MyPluginAPI.getItem(itemId);
        
        if (customItem != null) {
            return Optional.of(customItem.toItemStack());
        }
        
        return Optional.empty();
    }

    @Override
    public Optional<String> getIdentifier(ItemStack item) {
        // 反向解析：从 ItemStack 获取标识符
        if (isMyPluginItem(item)) {
            String itemId = getMyPluginItemId(item);
            return Optional.of("myplugin:" + itemId);
        }
        return Optional.empty();
    }
}

// 注册自定义源
sourceManager.registerSource(new MyPluginItemSource());

// 注销自定义源
sourceManager.unregisterSource("myplugin");
```

### 监听物品源事件

```java
@EventHandler
public void onItemSourceParse(ItemSourceParseEvent event) {
    // 物品被解析前触发，可修改或取消
    
    if (event.getIdentifier().startsWith("mmoi:")) {
        // 可以修改解析结果
        // event.setModifiedResult(customItem);
        
        // 或取消解析
        // event.setCancelled(true);
    }
}

@EventHandler
public void onItemSourceCacheUpdate(ItemSourceCacheEvent event) {
    // 缓存更新时触发
    System.out.println("缓存更新: " + event.getSourceId() + ":" + event.getItemId());
}
```

***

## 高级功能

### 通配符匹配

在配置文件中支持通配符来匹配一类物品：

```yaml
accept_filter:
  # 匹配所有原版物品
  - "minecraft:*"
  
  # 匹配 MMOItems 的所有武器
  - "mi:weapon_*"
  
  # 匹配特定类型的物品
  - "mi:armor_*"
  
  # 匹配特定前缀的物品
  - "ia:rare_*"
  - "ia:epic_*"
  - "ia:legendary_*"
  
  # 排除特定物品
  - "!minecraft:air"        # ! 开头表示排除
  - "!minecraft:barrier"
```

### 条件过滤

结合表达式进行更复杂的过滤：

```yaml
accept_filter:
  - "minecraft:*"
  
  # 只接受 MMOItems 的稀有度 >= RARE 的物品
  - "@condition=%mmo_rarity% >= 'RARE'" mmoi:*
  
  # 只接受等级 >= 10 的物品
  - "@condition=%item_level% >= 10" *
```

### 动态物品生成

根据上下文动态生成物品：

```java
// 注册动态物品提供者
sourceManager.registerDynamicProvider("dynamic_loot", context -> {
    Player player = context.getPlayer();
    int level = context.getInt("level", 1);
    
    // 根据玩家等级生成战利品
    LootTable loot = LootGenerator.generate(player, level);
    
    return loot.getRandomItem();
});

// 使用动态物品
String dynamicId = "dynamic_loot?level=10&player=" + player.getName();
ItemStack item = sourceManager.parse(dynamicId);
```

***

## 性能优化

### 缓存策略

```mermaid
flowchart LR
    A[请求解析] --> B{缓存命中？}
    B -- 是 --> C[返回缓存结果]
    B -- 否 --> D[执行实际解析]
    D --> E[存入缓存]
    E --> C
    
    F[缓存清理] --> G[定期过期]
    F --> H[内存压力时 LRU 淘汰]
    F --> I[配置重载时清空]
```

**缓存配置建议：**

| 场景              | 缓存大小 | TTL   | 说明     |
| --------------- | ---- | ----- | ------ |
| 小型服务器 (< 50人)   | 500  | 5 min | 默认配置即可 |
| 中型服务器 (50-200人) | 2000 | 3 min | 增大缓存   |
| 大型服务器 (> 200人)  | 5000 | 2 min | 需要更多内存 |

### 批量操作优化

```java
// 好的做法：批量预加载
List<String> recipeItems = getAllRecipeItemIds();
sourceManager.preload(recipeItems);  // 一次性加载所有配方物品到缓存

// 不好的做法：逐个解析（每次都查询）
for (String id : recipeItems) {
    sourceManager.parse(id);  // 每次都单独查询
}
```

### 异步解析

对于非主线程场景，可以使用异步解析：

```java
CompletableFuture<ItemStack> future = sourceManager.parseAsync("mmoi:epic_sword");

future.thenAccept(item -> {
    // 在主线程中使用解析结果
    Bukkit.getScheduler().runTask(plugin, () -> {
        player.getInventory().addItem(item);
    });
}).exceptionally(ex -> {
    player.sendMessage("<red>物品加载失败!</red>");
    return null;
});
```

***

## 故障排查

### 常见问题

**1. 物品显示为空气或 Barrier**

```yaml
# 原因：插件未安装或物品不存在
# 解决方案：
# 1. 确认目标插件已安装
# 2. 检查物品 ID 是否正确（注意大小写）
# 3. 查看 /emakicorelib debug item-source <id> 的输出
```

**2. 性能问题**

```yaml
# 原因：频繁解析未缓存的物品
# 解决方案：
# 1. 启用缓存
# 2. 增加 preload 调用
# 3. 检查是否有循环解析
```

**3. 自定义源不生效**

```java
// 原因：
// 1. 源 ID 冲突
// 2. canParse() 返回不正确
// 3. 未正确注册

// 解决方案：
// 1. 确保源 ID 唯一
// 2. 调试 canParse() 方法
// 3. 在 onEnable() 中注册
```

### 调试命令

```bash
# 解析测试
/emakicorelib debug parse-item <identifier>

# 显示物品源信息
/emakicorelib debug item-info [手持]

# 清除缓存
/emakicorelib debug clear-item-cache

# 列出已注册的源
/emakicorelib debug list-sources
```

***

## 相关文档

- [GUI 系统](./EmakiCoreLib-GUI-System.md)
- [动作系统](./EmakiCoreLib-Action-System.md)
- [Forge 配方](./EmakiForge-Recipes.md)
- [Strengthen 配方](./EmakiStrengthen-Recipes.md)
