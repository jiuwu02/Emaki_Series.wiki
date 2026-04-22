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
ForgeService forgeService = plugin.forgeService();

// 获取所有配方（已排序）
List<Recipe> recipes = forgeService.sortedRecipes();

// 通过物品源查找材料
ForgeMaterial material = forgeService.findMaterialBySource(itemSource);

// 通过 ID 查找材料
ForgeMaterial material = forgeService.findMaterialById("iron_ingot");

// 通过物品源查找蓝图需求
BlueprintRequirement blueprint = forgeService.findBlueprintRequirementBySource(itemSource);

// 基于 GUI 输入匹配配方
RecipeMatch match = forgeService.findMatchingRecipe(player, guiItems);
```

### 验证功能

```java
// 检查是否可锻造（包含权限、条件、材料验证）
ValidationResult validation = forgeService.canForge(player, recipe, guiItems);
if (!validation.isValid()) {
    String errorKey = validation.errorKey();
    // 处理验证失败
    return;
}
```

`ValidationResult` 可能返回的错误键：

| 错误键 | 说明 |
|--------|------|
| `forge.error.no_recipe` | 配方为空 |
| `forge.error.permission_denied` | 权限不足 |
| `forge.error.condition_not_met` | 条件不满足 |
| `forge.error.no_target_item` | 缺少目标物品 |

### 锻造准备

```java
// 同步准备锻造计划
PreparedForge prepared = forgeService.prepareForge(player, recipe, guiItems, previewSeed, forgedAt);

// 异步准备锻造计划
CompletableFuture<PreparedForge> future = forgeService.prepareForgeAsync(
    player, recipe, guiItems, previewSeed, forgedAt
);
```

**参数说明：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `player` | Player | 执行锻造的玩家 |
| `recipe` | Recipe | 目标配方 |
| `guiItems` | GuiItems | GUI 收集的输入物品 |
| `previewSeed` | long | 预览随机种子（用于确定性品质判定） |
| `forgedAt` | long | 锻造时间戳（毫秒） |

### 锻造执行

```java
// 异步执行锻造（内部会先调用 canForge 验证）
CompletableFuture<ForgeResult> future = forgeService.executeForgeAsync(
    player, recipe, guiItems, preparedForge
);

future.thenAccept(result -> {
    if (result.isSuccess()) {
        ItemStack resultItem = result.resultItem();
    } else {
        String errorKey = result.errorKey();
    }
});
```

### 预览与指纹

```java
// 构建预览指纹（用于缓存和确定性判定）
String fingerprint = forgeService.buildPreviewFingerprint(player, recipe, guiItems);

// 解析结果显示名
String displayName = forgeService.resolveResultItemName(recipe, itemStack);
```

> **注意**: `previewResultItem()` 方法始终返回 `null`，Forge GUI 故意不暴露预览物品以避免重掷随机结果。

### 索引刷新

```java
// 配方/材料/蓝图重新加载后刷新内部索引
forgeService.refreshIndexes();
```

---

## 关键数据模型

### PreparedForge

表示一次锻造准备的结果，包含品质判定和装配请求：

```java
public record PreparedForge(
    EmakiItemAssemblyRequest request,      // 物品装配请求
    QualityTier rolledQualityTier,         // 随机抽取的品质
    boolean forceQualityApplied,           // 是否应用了 force 修正
    QualityTier qualityTier,               // 最终品质等级
    String quality,                        // 品质名称
    double multiplier,                     // 品质倍率
    ItemStack previewItem                  // 预览物品（始终为 null）
)
```

### Recipe

表示完整的配方定义，包含：

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | String | 配方 ID |
| `displayName` | String | 显示名称 |
| `targetItem` | TargetItem | 目标物品配置 |
| `blueprintRequirements` | List\<BlueprintRequirement\> | 蓝图需求 |
| `materials` | List\<ForgeMaterial\> | 材料列表 |
| `optionalMaterialLimit` | int | 可选材料上限 |
| `conditionType` | String | 条件类型 |
| `conditionRequiredCount` | int | 条件需求数量 |
| `conditions` | List\<String\> | 条件表达式列表 |
| `quality` | QualityConfig | 品质配置 |
| `result` | ResultConfig | 结果配置 |
| `action` | ActionPhases | 动作阶段 |
| `permission` | String | 权限要求 |

### BlueprintRequirement

表示蓝图需求对象，包含：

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
- 品质修正器（`qualityModifiers`）
- 物品源

### GuiItems

表示一次 GUI 收集到的输入物品集合：

- `targetItem()` - 目标物品
- `blueprints()` - 蓝图物品映射
- `requiredMaterials()` - 必需材料映射
- `optionalMaterials()` - 可选材料映射

### ForgeResult

表示一次锻造执行结果：

- `isSuccess()` - 是否成功
- `errorKey()` - 错误键（失败时）
- `resultItem()` - 结果物品

### ValidationResult

表示锻造验证结果：

- `isValid()` - 是否通过验证
- `errorKey()` - 错误键

### RecipeMatch

表示配方匹配结果：

- 匹配的配方
- 匹配的蓝图
- 匹配的材料列表
- 匹配的可选材料列表

---

## 开发建议

1. **先调用 canForge() 再执行** - `executeForgeAsync()` 内部会调用验证，但提前检查可提供更好的用户体验
2. **不要自己复制配方匹配逻辑** - 使用 `findMatchingRecipe()` 方法
3. **优先使用异步执行** - `prepareForgeAsync()` 和 `executeForgeAsync()` 避免阻塞主线程
4. **查询优先使用 Loader** - 如果只是想读取数据，直接从 Loader 获取即可
5. **注意 PreparedForge 缓存** - 相同参数的 `prepareForge` 调用会命中缓存，缓存 TTL 为 30 秒
6. **注意与 CoreLib 的依赖** - Forge 依赖 CoreLib 的物品装配、物品源、动作系统等

## 与 CoreLib API 的关系

Forge 不是完全自足的扩展系统，它依赖 CoreLib 的多个子系统：

- **成品装配** - 依赖 CoreLib 的 `EmakiItemAssemblyService`
- **外部物品源** - 依赖 CoreLib 的 `ItemSourceService`
- **动作反馈** - 依赖 CoreLib 的动作系统

因此进行二次开发时，通常需要同时阅读 [EmakiCoreLib API](./EmakiCoreLib-API.md) 文档。

## 实际应用示例

### 自定义配方匹配逻辑

```java
ForgeService forgeService = plugin.forgeService();

RecipeMatch match = forgeService.findMatchingRecipe(player, guiItems);
if (match != null) {
    Recipe recipe = match.recipe();
    ValidationResult validation = forgeService.canForge(player, recipe, guiItems);
    if (validation.isValid()) {
        // 可以执行锻造
    }
}
```

### 异步锻造流程

```java
ForgeService forgeService = plugin.forgeService();

forgeService.prepareForgeAsync(player, recipe, guiItems, previewSeed, System.currentTimeMillis())
    .thenCompose(prepared -> forgeService.executeForgeAsync(player, recipe, guiItems, prepared))
    .thenAccept(result -> {
        if (result.isSuccess()) {
            player.sendMessage("锻造成功! 品质: " + result.resultItem());
        } else {
            player.sendMessage("锻造失败: " + result.errorKey());
        }
    });
```

### 查询玩家保底进度

```java
PlayerDataStore store = plugin.playerDataStore();
int counter = store.guaranteeCounter(player.getUniqueId(), recipe.id());
store.recordCraft(player.getUniqueId(), recipe.id());
```
