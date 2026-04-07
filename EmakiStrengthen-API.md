# EmakiStrengthen API 文档

> **面向读者：** 插件开发者、需要集成强化系统的人员
>
> 如果你只是想配置强化数值或材料，请查看 [EmakiStrengthen](EmakiStrengthen)。本页包含代码接口和技术实现细节。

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

AttemptPreview preview = api.preview(player, AttemptContext.of(
    targetItem,
    baseMaterial,
    supportMaterial,
    protectionMaterial,
    breakthroughMaterial
));
```

### 执行强化

```java
AttemptResult result = api.attempt(player, AttemptContext.of(
    targetItem,
    baseMaterial,
    supportMaterial,
    protectionMaterial,
    breakthroughMaterial
));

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

- 是否可强化
- 不可强化原因键
- 是否已存在 `strengthen` 层
- 底层来源与来源签名
- 当前画像 ID
- 当前星级
- 当前裂痕
- 已记录里程碑
- 成功 / 失败次数
- 最后一次尝试时间

### AttemptContext

描述一次强化尝试的输入：

- 目标装备
- 基础材料
- 辅助材料
- 保护材料
- 突破材料

### AttemptPreview

描述一次强化预览，包含：

- 是否可执行
- 成功率
- 货币花费
- 失败后的星级 / 裂痕
- 是否应用保护材料
- 本次成功新增的属性
- 本次会首次触发的里程碑

### AttemptResult

描述一次实际强化结果，包含：

- 是否成功
- 失败原因键
- 预览快照
- 写回后的结果物品
- 最终星级与裂痕

## 插件主类可访问的核心服务

如果你直接持有 `EmakiStrengthenPlugin` 实例，还能访问这些内部服务：

| Getter                   | 返回类型                    | 用途 |
| ------------------------ | --------------------------- | ---- |
| `appConfig()`            | `AppConfig`                 | 主配置 |
| `profileLoader()`        | `StrengthenProfileLoader`   | 已加载画像 |
| `ruleLoader()`           | `StrengthenRuleLoader`      | 已加载规则 |
| `materialLoader()`       | `StrengthenMaterialLoader`  | 已加载材料 |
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

如果你要做更深层集成，通常需要同时阅读 [EmakiCoreLib API](EmakiCoreLib-API)。

## 开发建议

1. **先 `preview()` 再 `attempt()`**，不要自己复制一次成功率判断逻辑。
2. **不要手写强化 Lore**，优先让 Strengthen 自己重建 `strengthen` 层。
3. **把高层行为挂在里程碑动作上**，而不是在外部重复监听同一批星级逻辑。
4. **修改画像或材料后记得刷新**，在线玩家的物品层需要重新构建才能体现变更。
