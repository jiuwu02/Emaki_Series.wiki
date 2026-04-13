# EmakiForge API 文档

> **面向读者：** 插件开发者、需要集成锻造系统的人员
>
> 如果你只是想配置配方或调整品质，请查看[使用文档](./EmakiForge.md)。本页包含代码接口和技术实现细节。

## 插件入口

```java
EmakiForgePlugin plugin = (EmakiForgePlugin) Bukkit.getPluginManager().getPlugin("EmakiForge");
```

## 核心服务访问

| Getter                    | 返回类型              | 用途                             |
| ------------------------- | --------------------- | -------------------------------- |
| `appConfig()`             | AppConfig             | 主配置模型                       |
| `blueprintLoader()`       | BlueprintLoader       | 蓝图加载结果（所有已加载的蓝图） |
| `materialLoader()`        | MaterialLoader        | 材料加载结果（所有已加载的材料） |
| `recipeLoader()`          | RecipeLoader          | 配方加载结果（所有已加载的配方） |
| `guiTemplateLoader()`     | GuiTemplateLoader     | GUI 模板加载结果                 |
| `playerDataStore()`       | PlayerDataStore       | 玩家历史与保底数据存储           |
| `itemIdentifierService()` | ItemIdentifierService | 物品源识别服务                   |
| `forgeService()`          | ForgeService          | **锻造主服务**                   |
| `forgeGuiService()`       | ForgeGuiService       | 主锻造 GUI 服务                  |
| `recipeBookGuiService()`  | RecipeBookGuiService  | 配方图鉴 GUI 服务                |

## ForgeService - 锻造主服务

这是最核心的服务，提供锻造流程的主要功能。

### 查询功能

```java
// 获取所有配方（已排序）
List<Recipe> recipes = plugin.forgeService().sortedRecipes();

// 通过物品源查找材料
Optional<ForgeMaterial> material = plugin.forgeService().findMaterialBySource(itemSource);

// 通过物品源查找蓝图
Optional<Blueprint> blueprint = plugin.forgeService().findBlueprintBySource(itemSource);

// 基于 GUI 输入匹配配方
Optional<RecipeMatch> match = plugin.forgeService().findMatchingRecipe(guiItems);
```

### 锻造执行

```java
// 先检查是否可锻造
ForgeValidationResult validation = plugin.forgeService().canForge(player, recipe, guiItems);
if (!validation.isValid()) {
    // 处理验证失败
    return;
}

// 准备锻造计划
ForgePlan plan = plugin.forgeService().prepareForge(player, recipe, guiItems);

// 异步执行锻造
plugin.forgeService().executeForgeAsync(player, plan).thenAccept(result -> {
    if (result.isSuccess()) {
        // 锻造成功
        ItemStack resultItem = result.resultItem();
    } else {
        // 锻造失败
        String errorKey = result.errorKey();
    }
});
```

### 辅助功能

```java
// 解析结果显示名
String displayName = plugin.forgeService().resolveResultItemName(recipe, quality);
```

## 关键数据模型

### Recipe

表示完整的配方定义，包含：

- ID 和显示名称
- 蓝图要求（`blueprint_requirements`）
- 必需材料列表（`required_materials`）
- 可选材料配置（`optional_materials`）
- 条件检查（`conditions`）
- 品质配置（`quality`）
- GUI 布局（`gui`）
- 结果处理（`result`）
- 动作阶段（`action`）
- 权限要求（`permission`）

### Blueprint

表示蓝图对象，包含：

- 来源标识
- 标签列表
- 容量消耗
- 显示名称

### ForgeMaterial

表示材料对象，包含：

- ID 和显示名称
- 容量消耗
- 优先级
- 材料效果（如果有）
- 物品源

### GuiItems

表示一次 GUI 收集到的输入物品集合，用于配方匹配。

### ForgeResult

表示一次锻造执行结果，包含：

- 是否成功
- 错误键（失败时）
- 结果物品
- 品质名称
- 品质倍率
- 动作失败原因（如果有）

### RecipeMatch

表示配方匹配结果，包含：

- 匹配的配方
- 匹配的蓝图
- 匹配的材料列表
- 匹配的可选材料列表

## 开发建议

1. **先调用 canForge() 再执行** - 避免无效的锻造尝试
2. **不要自己复制配方匹配逻辑** - 使用 `findMatchingRecipe()` 方法
3. **优先使用异步执行** - `executeForgeAsync()` 避免阻塞主线程
4. **查询优先使用 Loader** - 如果只是想读取数据，直接从 Loader 获取即可
5. **注意与 CoreLib 的依赖** - Forge 依赖 CoreLib 的物品装配、物品源、动作系统等

## 与 CoreLib API 的关系

Forge 不是完全自足的扩展系统，它依赖 CoreLib 的多个子系统：

- **成品装配** - 依赖 CoreLib 的 `ItemAssemblyService`
- **外部物品源** - 依赖 CoreLib 的 `ItemSourceService`
- **动作反馈** - 依赖 CoreLib 的动作系统

因此进行二次开发时，通常需要同时阅读 [EmakiCoreLib API](./EmakiCoreLib-API.md) 文档。

## 实际应用示例

### 自定义配方匹配逻辑

```java
// 基于玩家输入查找配方
Optional<RecipeMatch> match = plugin.forgeService().findMatchingRecipe(guiItems);

if (match.isPresent()) {
    Recipe recipe = match.get().recipe();
    // 显示配方信息或执行其他操作
}
```

### 监听锻造完成事件

```java
@EventHandler
public void onForgeComplete(ForgeCompleteEvent event) {
    Player player = event.getPlayer();
    ForgeResult result = event.getResult();
    
    if (result.isSuccess()) {
        ItemStack item = result.resultItem();
        String quality = result.quality();
        double multiplier = result.multiplier();
        
        // 自定义处理逻辑
        logForgeResult(player, item, quality, multiplier);
    }
}
```

### 查询玩家保底进度

```java
PlayerData data = plugin.playerDataStore().get(player.getUniqueId());
int attempts = data.getGuaranteeAttempts(recipe.getId());

if (attempts >= 50) {
    // 接近保底，可以给玩家提示
}
```
