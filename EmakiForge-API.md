# EmakiForge API

本页只讨论当前代码层面的访问点和数据模型，不承担配置说明。

## 插件入口

```java
EmakiForgePlugin plugin = (EmakiForgePlugin) Bukkit.getPluginManager().getPlugin("EmakiForge");
```

## 常用访问点

| Getter | 作用 |
| --- | --- |
| `appConfig()` | 当前主配置模型 |
| `blueprintLoader()` | 蓝图加载结果 |
| `materialLoader()` | 材料加载结果 |
| `recipeLoader()` | 配方加载结果 |
| `guiTemplateLoader()` | GUI 模板加载结果 |
| `playerDataStore()` | 玩家历史与保底数据 |
| `itemIdentifierService()` | 物品源识别 |
| `forgeService()` | 锻造主服务 |
| `forgeGuiService()` | 主锻造 GUI 服务 |
| `recipeBookGuiService()` | 图鉴 GUI 服务 |

## 当前最重要的业务服务

### `ForgeService`

这是当前最值得外部调用的服务入口之一。

### 常用能力

| 方法方向 | 说明 |
| --- | --- |
| `sortedRecipes()` | 获取排序后的配方列表 |
| `findMaterialBySource()` | 通过物品源找材料 |
| `findBlueprintBySource()` | 通过物品源找图纸 |
| `findMatchingRecipe()` | 基于 GUI 输入匹配配方 |
| `canForge()` | 先做可锻造校验 |
| `prepareForge()` | 准备一次锻造计划 |
| `executeForgeAsync()` | 异步执行锻造 |
| `resolveResultItemName()` | 解析结果显示名 |

## 关键数据模型

### `Recipe`

表示配方完整定义，包含：

- 图纸要求
- 材料要求
- 条件
- GUI 配置
- 结果配置
- 动作配置
- 权限

### `Blueprint`

表示图纸对象，带有：

- 来源
- 标签
- 容量

### `ForgeMaterial`

表示材料对象，带有：

- 容量消耗
- 优先级
- 材料效果

### `GuiItems`

表示一次 GUI 收集到的输入物品集合。

### `ForgeResult`

表示一次锻造执行结果，包含：

- 是否成功
- 错误键
- 结果物品
- 品质
- 倍率
- 动作失败原因

## 使用建议

- 先调用 `canForge()` 再执行
- 对外部插件来说，不要自己复制一套配方匹配逻辑
- 如果只是想做查询或调试，优先通过 Loader 和 `forgeService()` 读取当前结果

## 与 CoreLib API 的关系

Forge 不是一个完全自足的扩展面：

- 成品装配依赖 CoreLib API
- 外部物品源依赖 CoreLib 物品源抽象
- 动作反馈依赖 CoreLib 动作系统

因此二次开发时通常需要同时阅读 [EmakiForge API](EmakiForge-API) 和 [EmakiCoreLib API](EmakiCoreLib-API)。
