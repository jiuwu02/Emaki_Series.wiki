# EmakiStrengthen API 文档

> **面向读者：** 插件开发者、需要集成强化系统的人员
>
> 如果你只是想配置强化数值或材料，请查看 [EmakiStrengthen](./EmakiStrengthen.md)。本页包含代码接口和技术实现细节。

## 插件入口

```java
EmakiStrengthenPlugin plugin =
    (EmakiStrengthenPlugin) Bukkit.getPluginManager().getPlugin("EmakiStrengthen");
```

## Bukkit Services API

Strengthen 会在启用时注册 `EmakiStrengthenApi`：

```java
RegisteredServiceProvider<EmakiStrengthenApi> provider =
    Bukkit.getServicesManager().getRegistration(EmakiStrengthenApi.class);

EmakiStrengthenApi api = provider == null ? null : provider.getProvider();
```

## EmakiStrengthenApi

这是当前对外最稳定的强化接口。

### 查询与预览

```java
boolean eligible = api.canStrengthen(itemStack);
StrengthenState state = api.readState(itemStack);

AttemptPreview preview = api.preview(player, context);
```

### 执行强化

```java
AttemptResult result = api.attempt(player, context);

if (result.success()) {
    ItemStack rebuilt = result.resultItem();
}
```

### 重建已有强化层

```java
ItemStack rebuilt = api.rebuild(itemStack);
```

这适合在外部插件修改了展示规则、语言或其他层后，要求 Strengthen 重新整理自身展示时使用。

## 关键数据模型

### StrengthenState

描述物品当前强化状态，包含：

| 字段 | 类型 | 说明 |
|------|------|------|
| `eligible` | boolean | 是否可强化 |
| `eligibleReason` | String | 不可强化原因键（如 `no_source`、`no_recipe`） |
| `hasLayer` | boolean | 是否已存在 `strengthen` 层 |
| `baseSource` | ItemSource | 底层物品来源 |
| `baseSourceSignature` | String | 来源签名 |
| `recipeId` | String | 当前配方 ID |
| `currentStar` | int | 当前星级 |
| `crackLevel` | int | 当前锻印层数（别名 `temperLevel`） |
| `milestoneFlags` | Set\<Integer\> | 已记录里程碑标记（别名 `firstReachFlags`） |
| `successCount` | int | 成功次数 |
| `failureCount` | int | 失败次数 |
| `lastAttemptAt` | long | 最后一次尝试时间戳 |

### AttemptContext

描述一次强化尝试的输入，包含目标物品和 GUI 材料槽输入列表。所有强化材料都需要先放进 GUI，`attempt()` 只会结算这些槽位里的数量。

### AttemptPreview

描述一次强化预览，包含：

| 字段 | 类型 | 说明 |
|------|------|------|
| `eligible` | boolean | 是否可执行 |
| `errorKey` | String | 错误键 |
| `state` | StrengthenState | 当前状态 |
| `recipe` | StrengthenRecipe | 匹配的配方 |
| `currentStar` | int | 当前星级 |
| `targetStar` | int | 目标星级 |
| `successRate` | double | 成功率 |
| `costs` | List\<AttemptCost\> | 货币花费列表 |
| `failureStar` | int | 失败后的星级 |
| `failureTemper` | int | 失败后的锻印值 |
| `protectionApplied` | boolean | 是否应用保护材料 |
| `appliedTemperBonus` | int | 额外锻印加成 |
| `successDeltaStats` | Map\<String, Double\> | 成功新增的属性 |
| `unlockingMilestones` | Set\<Integer\> | 本次会首次触发的里程碑 |
| `requiredMaterials` | List\<AttemptMaterial\> | 必需材料汇总（按 GUI 已放入数量统计） |
| `optionalMaterials` | List\<AttemptMaterial\> | GUI 材料槽明细；为兼容现有 API 命名，列表中既可能是必需材料，也可能是可选材料 |

### AttemptResult

描述一次实际强化结果，包含：

| 字段 | 类型 | 说明 |
|------|------|------|
| `success` | boolean | 是否成功 |
| `errorKey` | String | 失败原因键 |
| `replacements` | Map\<String, Object\> | 消息替换变量 |
| `preview` | AttemptPreview | 预览快照 |
| `resultItem` | ItemStack | 写回后的结果物品 |
| `resultingStar` | int | 最终星级 |
| `resultingCrack` | int | 最终锻印值 |
| `newlyReachedStars` | Set\<Integer\> | 新达到的里程碑星级 |

## 插件主类可访问的核心服务

如果你直接持有 `EmakiStrengthenPlugin` 实例，还能访问这些内部服务：

| Getter                   | 返回类型                    | 用途 |
| ------------------------ | --------------------------- | ---- |
| `appConfig()`            | `AppConfig`                 | 主配置 |
| `recipeLoader()`         | `StrengthenRecipeLoader`    | 已加载配方 |
| `guiTemplateLoader()`    | `GuiTemplateLoader`         | GUI 模板 |
| `attemptService()`       | `StrengthenAttemptService`  | 强化主服务 |
| `refreshService()`       | `StrengthenRefreshService`  | 强化层刷新 |
| `strengthenGuiService()` | `StrengthenGuiService`      | 强化 GUI 服务 |

直接调用这些内部服务会更灵活，但也意味着你要跟随模块内部实现变化承担兼容成本。

## 与 CoreLib 的关系

Strengthen 不是独立的裸插件逻辑，它依赖 CoreLib 的多个子系统：

- **物品来源识别** - 读取底层物品来源
- **物品装配系统** - 写回 `strengthen` 层
- **动作系统** - 执行里程碑动作
- **GUI 系统** - 打开和维护强化界面
- **经济系统** - 扣除与返还货币

如果你要做更深层集成，通常需要同时阅读 [EmakiCoreLib API](./EmakiCoreLib-API.md)。

## 开发建议

1. **先 `preview()` 再 `attempt()`**，不要自己复制一次成功率判断逻辑。
2. **不要手写强化 Lore**，优先让 Strengthen 自己重建 `strengthen` 层。
3. **把高层行为挂在里程碑动作上**，而不是在外部重复监听同一批星级逻辑。
4. **修改配方后记得刷新**，在线玩家的物品层需要重新构建才能体现变更。
