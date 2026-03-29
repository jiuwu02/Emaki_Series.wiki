# Emaki CoreLib - API 接口文档

## 概述

本文档详细描述了 Emaki CoreLib 的所有公开 API 接口，包括方法签名、参数说明、返回值、使用示例和错误处理机制。

---

## 目录

1. [GuiService - GUI服务](#guiservice---gui服务)
2. [GuiTemplate - GUI模板](#guitemplate---gui模板)
3. [GuiSession - GUI会话](#guisession---gui会话)
4. [ItemSourceRegistry - 物品源注册表](#itemsourceregistry---物品源注册表)
5. [ExpressionEngine - 表达式引擎](#expressionengine---表达式引擎)
6. [ConditionEvaluator - 条件评估器](#conditionevaluator---条件评估器)
7. [ActionRegistry - 动作注册表](#actionregistry---动作注册表)
8. [ActionExecutor - 动作执行器](#actionexecutor---动作执行器)
9. [ActionContext - 执行上下文](#actioncontext---执行上下文)
10. [Numbers - 数值工具](#numbers---数值工具)
11. [Randoms - 随机工具](#randoms---随机工具)
12. [Texts - 文本工具](#texts---文本工具)
13. [MiniMessages - 消息解析](#minimessages---消息解析)

---

## GuiService - GUI服务

### 类定义

```java
package emaki.jiuwu.craft.corelib.gui;

public final class GuiService implements Listener
```

### 构造方法

#### GuiService(JavaPlugin plugin)

创建 GUI 服务实例。

**参数**：
| 参数名   | 类型       | 说明                   |
| -------- | ---------- | ---------------------- |
| `plugin` | JavaPlugin | 插件实例，用于事件注册 |

**示例**：

```java
GuiService guiService = new GuiService(myPlugin);
Bukkit.getPluginManager().registerEvents(guiService, myPlugin);
```

---

### open()

```java
public GuiSession open(GuiOpenRequest request)
```

打开 GUI 界面。

**参数**：
| 参数名    | 类型           | 说明             |
| --------- | -------------- | ---------------- |
| `request` | GuiOpenRequest | GUI 打开请求对象 |

**返回值**：
- 成功：`GuiSession` 实例
- 失败：`null`

**错误处理**：
- `request` 为 null 时返回 null
- `viewer` 或 `template` 为 null 时返回 null
- 已存在会话时会先关闭旧会话

**示例**：

```java
GuiSession session = guiService.open(new GuiOpenRequest(
    plugin,
    player,
    template,
    Map.of("title", "商店"),
    itemFactory,
    renderer,
    handler
));

if (session == null) {
    player.sendMessage("无法打开界面");
}
```

---

### getSession()

```java
public GuiSession getSession(UUID playerId)
```

获取玩家当前的 GUI 会话。

**参数**：
| 参数名     | 类型 | 说明      |
| ---------- | ---- | --------- |
| `playerId` | UUID | 玩家 UUID |

**返回值**：
- 存在：`GuiSession` 实例
- 不存在：`null`

---

### close()

```java
public void close(UUID playerId)
```

关闭玩家的 GUI 会话。

**参数**：
| 参数名     | 类型 | 说明      |
| ---------- | ---- | --------- |
| `playerId` | UUID | 玩家 UUID |

---

## GuiTemplate - GUI模板

### 类定义

```java
package emaki.jiuwu.craft.corelib.gui;

public final class GuiTemplate
```

### 内部记录类

#### ResolvedSlot

```java
public record ResolvedSlot(GuiSlot definition, int inventorySlot, int slotIndex)
```

| 字段            | 类型    | 说明             |
| --------------- | ------- | ---------------- |
| `definition`    | GuiSlot | 槽位定义         |
| `inventorySlot` | int     | 背包槽位索引     |
| `slotIndex`     | int     | 在槽位组内的索引 |

---

### 构造方法

```java
public GuiTemplate(String id, String title, int rows, Map<String, GuiSlot> slots)
```

**参数**：
| 参数名  | 类型                   | 说明                 |
| ------- | ---------------------- | -------------------- |
| `id`    | String                 | 模板标识             |
| `title` | String                 | 界面标题（支持变量） |
| `rows`  | int                    | 行数（1-6）          |
| `slots` | Map\<String, GuiSlot\> | 槽位映射             |

---

### 实例方法

#### slot()

```java
public GuiSlot slot(String key)
```

获取指定键的槽位定义。

**返回值**：`GuiSlot` 或 `null`

---

#### resolvedSlotAt()

```java
public ResolvedSlot resolvedSlotAt(int inventorySlot)
```

获取指定背包槽位的解析信息。

**参数**：
| 参数名          | 类型 | 说明         |
| --------------- | ---- | ------------ |
| `inventorySlot` | int  | 背包槽位索引 |

**返回值**：`ResolvedSlot` 或 `null`

---

#### slotsByAction()

```java
public List<GuiSlot> slotsByAction(String action)
```

获取指定动作的所有槽位。

**返回值**：`List<GuiSlot>`（可能为空列表）

---

### 访问器方法

| 方法      | 返回类型               | 说明     |
| --------- | ---------------------- | -------- |
| `id()`    | String                 | 模板标识 |
| `title()` | String                 | 界面标题 |
| `rows()`  | int                    | 行数     |
| `slots()` | Map\<String, GuiSlot\> | 槽位映射 |

---

## GuiSession - GUI会话

### 类定义

```java
package emaki.jiuwu.craft.corelib.gui;

public final class GuiSession implements InventoryHolder
```

### 实例方法

#### open()

```java
public void open()
```

刷新界面并打开给玩家。

---

#### refresh()

```java
public void refresh()
```

重新渲染所有槽位。

---

#### replaceReplacements()

```java
public void replaceReplacements(Map<String, ?> values)
```

替换所有变量。

**参数**：
| 参数名   | 类型             | 说明     |
| -------- | ---------------- | -------- |
| `values` | Map\<String, ?\> | 变量映射 |

---

#### putReplacement()

```java
public void putReplacement(String key, Object value)
```

添加或更新单个变量。

**参数**：
| 参数名  | 类型   | 说明   |
| ------- | ------ | ------ |
| `key`   | String | 变量名 |
| `value` | Object | 变量值 |

---

### 访问器方法

| 方法             | 返回类型              | 说明       |
| ---------------- | --------------------- | ---------- |
| `owner()`        | Plugin                | 插件实例   |
| `viewer()`       | Player                | 查看玩家   |
| `template()`     | GuiTemplate           | GUI 模板   |
| `handler()`      | GuiSessionHandler     | 事件处理器 |
| `replacements()` | Map\<String, Object\> | 变量映射   |
| `getInventory()` | Inventory             | 背包实例   |

---

## ItemSourceRegistry - 物品源注册表

### 类定义

```java
package emaki.jiuwu.craft.corelib.item;

public final class ItemSourceRegistry
```

### 静态方法

#### system()

```java
public static ItemSourceRegistry system()
```

获取系统全局注册表。

**返回值**：`ItemSourceRegistry` 单例

---

### 实例方法

#### registerParser()

```java
public void registerParser(ItemSourceParser parser)
```

注册自定义解析器（添加到列表头部，优先级最高）。

**参数**：
| 参数名   | 类型             | 说明       |
| -------- | ---------------- | ---------- |
| `parser` | ItemSourceParser | 解析器实例 |

---

#### setFallbackParser()

```java
public void setFallbackParser(ItemSourceParser parser)
```

设置回退解析器。

**参数**：
| 参数名   | 类型             | 说明       |
| -------- | ---------------- | ---------- |
| `parser` | ItemSourceParser | 解析器实例 |

---

#### parseShorthand()

```java
public ItemSource parseShorthand(String shorthand)
```

解析物品源简写。

**参数**：
| 参数名      | 类型   | 说明       |
| ----------- | ------ | ---------- |
| `shorthand` | String | 物品源简写 |

**返回值**：
- 成功：`ItemSource` 实例
- 失败：`null`

**错误处理**：
- 空白字符串返回 null
- 无解析器能处理时使用回退解析器

**示例**：

```java
ItemSourceRegistry registry = ItemSourceRegistry.system();
ItemSource source = registry.parseShorthand("ni-flame_sword");
```

---

## ExpressionEngine - 表达式引擎

### 类定义

```java
package emaki.jiuwu.craft.corelib.expression;

public final class ExpressionEngine
```

### 静态方法

#### evaluate(String expression)

```java
public static double evaluate(String expression)
```

计算数学表达式。

**参数**：
| 参数名       | 类型   | 说明       |
| ------------ | ------ | ---------- |
| `expression` | String | 数学表达式 |

**返回值**：计算结果（失败返回 0.0）

---

#### evaluate(String expression, Map<String, ?> variables)

```java
public static double evaluate(String expression, Map<String, ?> variables)
```

计算带变量的数学表达式。

**参数**：
| 参数名       | 类型             | 说明       |
| ------------ | ---------------- | ---------- |
| `expression` | String           | 数学表达式 |
| `variables`  | Map\<String, ?\> | 变量映射   |

**返回值**：计算结果

**错误处理**：
- 表达式为空返回 0.0
- 解析失败返回 0.0
- 变量格式：`{variable_name}`

**示例**：

```java
double result = ExpressionEngine.evaluate(
    "{level} * 10 + {base}",
    Map.of("level", 5, "base", 100)
);
// 结果: 150.0
```

---

#### evaluateRandomConfig(Object config)

```java
public static double evaluateRandomConfig(Object config)
```

评估随机配置。

**参数**：
| 参数名   | 类型   | 说明         |
| -------- | ------ | ------------ |
| `config` | Object | 随机配置对象 |

**返回值**：随机生成的数值

**支持的配置类型**：
- `constant` / `const` / `fixed`：常量
- `uniform`：均匀分布
- `gaussian` / `normal`：高斯分布
- `skew_normal`：偏态正态分布
- `triangle`：三角分布
- `expression`：表达式

**示例**：

```java
// YAML 配置
// value:
//   type: "gaussian"
//   mean: 100
//   std_dev: 15
//   min: 50
//   max: 150

double value = ExpressionEngine.evaluateRandomConfig(config.get("value"));
```

---

## ConditionEvaluator - 条件评估器

### 类定义

```java
package emaki.jiuwu.craft.corelib.condition;

public final class ConditionEvaluator
```

### 内部记录类

#### ParsedCondition

```java
public record ParsedCondition(String left, String operator, String right)
```

| 字段       | 类型   | 说明   |
| ---------- | ------ | ------ |
| `left`     | String | 左值   |
| `operator` | String | 运算符 |
| `right`    | String | 右值   |

---

### 静态方法

#### parse()

```java
public static ParsedCondition parse(String line)
```

解析条件表达式。

**参数**：
| 参数名 | 类型   | 说明       |
| ------ | ------ | ---------- |
| `line` | String | 条件表达式 |

**返回值**：
- 成功：`ParsedCondition`
- 失败：`null`

---

#### evaluateSingle()

```java
public static Boolean evaluateSingle(String line, Function<String, String> placeholderReplacer)
```

评估单个条件。

**参数**：
| 参数名                | 类型                       | 说明         |
| --------------------- | -------------------------- | ------------ |
| `line`                | String                     | 条件表达式   |
| `placeholderReplacer` | Function\<String, String\> | 占位符替换器 |

**返回值**：
- 成功：`Boolean` 结果
- 失败：`null`

---

#### evaluate()

```java
public static boolean evaluate(
    List<String> conditions,
    String conditionType,
    Integer requiredCount,
    Function<String, String> placeholderReplacer,
    boolean invalidAsFailure
)
```

评估条件列表。

**参数**：
| 参数名                | 类型                       | 说明             |
| --------------------- | -------------------------- | ---------------- |
| `conditions`          | List\<String\>             | 条件列表         |
| `conditionType`       | String                     | 组合模式         |
| `requiredCount`       | Integer                    | 所需数量         |
| `placeholderReplacer` | Function\<String, String\> | 占位符替换器     |
| `invalidAsFailure`    | boolean                    | 无效条件处理方式 |

**返回值**：`boolean` 结果

**支持的组合模式**：
- `all_of`：所有条件都满足
- `any_of`：任一条件满足
- `at_least`：至少满足 N 个
- `exactly`：恰好满足 N 个

**示例**：

```java
boolean result = ConditionEvaluator.evaluate(
    List.of("%player_level% >= 10", "%player_exp% >= 1000"),
    "all_of",
    null,
    text -> PlaceholderAPI.setPlaceholders(player, text),
    true
);
```

---

## ActionRegistry - 动作注册表

### 类定义

```java
package emaki.jiuwu.craft.corelib.action;

public final class ActionRegistry
```

### 构造方法

```java
public ActionRegistry()
```

创建空的动作注册表。

---

### 实例方法

#### register()

```java
public ActionResult register(Action action)
```

注册动作。

**参数**：
| 参数名   | 类型   | 说明     |
| -------- | ------ | -------- |
| `action` | Action | 动作实例 |

**返回值**：`ActionResult` 注册结果

**错误类型**：
- `INVALID_ARGUMENT`：动作ID为空或已存在

**示例**：

```java
ActionRegistry registry = new ActionRegistry();
ActionResult result = registry.register(new CustomAction());

if (!result.success()) {
    plugin.getLogger().warning("注册失败: " + result.errorMessage());
}
```

---

#### unregister()

```java
public void unregister(String actionId)
```

注销动作。

**参数**：
| 参数名     | 类型   | 说明   |
| ---------- | ------ | ------ |
| `actionId` | String | 动作ID |

---

#### get()

```java
public Action get(String actionId)
```

获取动作实例。

**参数**：
| 参数名     | 类型   | 说明                   |
| ---------- | ------ | ---------------------- |
| `actionId` | String | 动作ID（不区分大小写） |

**返回值**：`Action` 或 `null`

---

#### byCategory()

```java
public List<Action> byCategory(String category)
```

按分类获取动作列表。

**参数**：
| 参数名     | 类型   | 说明     |
| ---------- | ------ | -------- |
| `category` | String | 分类名称 |

**返回值**：`List<Action>`

---

#### all()

```java
public Map<String, Action> all()
```

获取所有已注册的动作。

**返回值**：`Map<String, Action>` 不可变映射

---

## ActionExecutor - 动作执行器

### 类定义

```java
package emaki.jiuwu.craft.corelib.action;

public final class ActionExecutor
```

### 构造方法

```java
public ActionExecutor(
    Plugin plugin,
    ActionRegistry registry,
    ActionLineParser lineParser,
    PlaceholderRegistry placeholderRegistry,
    ActionTemplateRegistry templateRegistry
)
```

**参数**：
| 参数名                | 类型                   | 说明         |
| --------------------- | ---------------------- | ------------ |
| `plugin`              | Plugin                 | 插件实例     |
| `registry`            | ActionRegistry         | 动作注册表   |
| `lineParser`          | ActionLineParser       | 行解析器     |
| `placeholderRegistry` | PlaceholderRegistry    | 占位符注册表 |
| `templateRegistry`    | ActionTemplateRegistry | 模板注册表   |

---

### execute()

```java
public CompletableFuture<ActionResult> execute(
    ActionContext context,
    String actionId,
    Map<String, String> arguments
)
```

执行单个动作。

**参数**：
| 参数名      | 类型                  | 说明       |
| ----------- | --------------------- | ---------- |
| `context`   | ActionContext         | 执行上下文 |
| `actionId`  | String                | 动作ID     |
| `arguments` | Map\<String, String\> | 参数映射   |

**返回值**：`CompletableFuture<ActionResult>`

**示例**：

```java
CompletableFuture<ActionResult> future = executor.execute(
    context,
    "give_money",
    Map.of("amount", "1000")
);

future.thenAccept(result -> {
    if (result.success()) {
        plugin.getLogger().info("动作成功");
    }
});
```

---

### executeAll()

```java
public CompletableFuture<ActionBatchResult> executeAll(
    ActionContext context,
    List<String> lines,
    boolean stopOnFailure
)
```

批量执行动作行。

**参数**：
| 参数名          | 类型           | 说明           |
| --------------- | -------------- | -------------- |
| `context`       | ActionContext  | 执行上下文     |
| `lines`         | List\<String\> | 动作行列表     |
| `stopOnFailure` | boolean        | 失败时是否停止 |

**返回值**：`CompletableFuture<ActionBatchResult>`

**示例**：

```java
List<String> actions = List.of(
    "send_message text=\"<green>奖励发放中...</green>\"",
    "give_money amount=1000",
    "play_sound sound=entity.experience_orb.pickup"
);

CompletableFuture<ActionBatchResult> future = executor.executeAll(context, actions, true);

future.thenAccept(batch -> {
    if (batch.success()) {
        plugin.getLogger().info("所有动作执行成功");
    } else {
        ActionStepResult failure = batch.firstFailure();
        plugin.getLogger().warning("失败于第 " + failure.lineNumber() + " 行");
    }
});
```

---

## ActionContext - 执行上下文

### 类定义

```java
package emaki.jiuwu.craft.corelib.action;

public final class ActionContext
```

### 静态工厂方法

#### create()

```java
public static ActionContext create(
    Plugin sourcePlugin,
    Player player,
    String phase,
    boolean silent,
    boolean debug
)
```

创建执行上下文。

**参数**：
| 参数名         | 类型    | 说明         |
| -------------- | ------- | ------------ |
| `sourcePlugin` | Plugin  | 源插件实例   |
| `player`       | Player  | 目标玩家     |
| `phase`        | String  | 执行阶段标识 |
| `silent`       | boolean | 静默模式     |
| `debug`        | boolean | 调试模式     |

**返回值**：`ActionContext`

---

### 实例方法

#### withPlaceholder()

```java
public ActionContext withPlaceholder(String key, Object value)
```

添加占位符变量。

---

#### withPlaceholders()

```java
public ActionContext withPlaceholders(Map<String, ?> values)
```

批量添加占位符变量。

---

#### withAttribute()

```java
public ActionContext withAttribute(String key, Object value)
```

添加自定义属性。

---

#### withPhase()

```java
public ActionContext withPhase(String value)
```

设置执行阶段。

---

### 访问器方法

| 方法               | 返回类型              | 说明         |
| ------------------ | --------------------- | ------------ |
| `sourcePlugin()`   | Plugin                | 源插件实例   |
| `player()`         | Player                | 目标玩家     |
| `phase()`          | String                | 执行阶段     |
| `silent()`         | boolean               | 是否静默模式 |
| `debug()`          | boolean               | 是否调试模式 |
| `placeholders()`   | Map\<String, String\> | 占位符映射   |
| `attributes()`     | Map\<String, Object\> | 属性映射     |
| `placeholder(key)` | String                | 获取占位符值 |
| `attribute(key)`   | Object                | 获取属性值   |

---

## Numbers - 数值工具

### 类定义

```java
package emaki.jiuwu.craft.corelib.math;

public final class Numbers
```

### 静态方法

#### tryParseInt()

```java
public static int tryParseInt(Object value, int defaultValue)
public static Integer tryParseInt(Object value, Integer defaultValue)
```

安全解析整数。

| 参数           | 类型        | 说明     |
| -------------- | ----------- | -------- |
| `value`        | Object      | 待解析值 |
| `defaultValue` | int/Integer | 默认值   |

**返回值**：解析后的整数

---

#### tryParseDouble()

```java
public static double tryParseDouble(Object value, double defaultValue)
public static Double tryParseDouble(Object value, Double defaultValue)
```

安全解析浮点数。

---

#### isNumeric()

```java
public static boolean isNumeric(String text)
```

检查字符串是否为数值。

---

#### clamp()

```java
public static int clamp(int value, int min, int max)
public static double clamp(double value, double min, double max)
```

限制数值范围。

---

#### roundToInt()

```java
public static int roundToInt(double value)
```

四舍五入到整数。

---

## Randoms - 随机工具

### 类定义

```java
package emaki.jiuwu.craft.corelib.math;

public final class Randoms
```

### 内部记录类

#### Weighted\<T\>

```java
public record Weighted<T>(T item, double weight)
```

---

### 静态方法

#### randomInt()

```java
public static int randomInt(int min, int max)
```

生成随机整数 [min, max]。

---

#### randomDouble()

```java
public static double randomDouble()
```

生成随机浮点数 [0.0, 1.0)。

---

#### chance()

```java
public static boolean chance(double probability)
```

概率判断。

---

#### uniform()

```java
public static double uniform(double min, double max)
```

均匀分布随机。

---

#### gaussian()

```java
public static double gaussian(double mean, double stdDev, Double min, Double max, int maxAttempts)
```

高斯分布随机。

---

#### skewNormal()

```java
public static double skewNormal(double mean, double stdDev, double skewness, Double min, Double max, int maxAttempts)
```

偏态正态分布随机。

---

#### triangle()

```java
public static double triangle(double mode, double deviation)
```

三角分布随机。

---

#### weightedRandom()

```java
public static <T> T weightedRandom(List<Weighted<T>> items)
```

加权随机选择。

---

#### shuffle()

```java
public static <T> List<T> shuffle(List<T> values)
```

随机打乱列表。

---

## Texts - 文本工具

### 类定义

```java
package emaki.jiuwu.craft.corelib.text;

public final class Texts
```

### 静态方法

#### isBlank() / isNotBlank()

```java
public static boolean isBlank(String text)
public static boolean isNotBlank(String text)
```

检查字符串是否为空白。

---

#### trim()

```java
public static String trim(String text)
```

去除首尾空白（null 安全）。

---

#### lower()

```java
public static String lower(String text)
```

转换为小写（null 安全）。

---

#### formatTemplate()

```java
public static String formatTemplate(String template, Map<String, ?> replacements)
```

格式化模板字符串。

**参数**：
| 参数名         | 类型             | 说明       |
| -------------- | ---------------- | ---------- |
| `template`     | String           | 模板字符串 |
| `replacements` | Map\<String, ?\> | 变量映射   |

**示例**：

```java
String result = Texts.formatTemplate(
    "你好，{player}！你有{count}条消息。",
    Map.of("player", "Steve", "count", 5)
);
// 结果: "你好，Steve！你有5条消息。"
```

---

#### asStringList()

```java
public static List<String> asStringList(Object value)
```

将对象转换为字符串列表。

---

#### stripMiniTags()

```java
public static String stripMiniTags(String text)
```

移除 MiniMessage 标签。

---

## MiniMessages - 消息解析

### 类定义

```java
package emaki.jiuwu.craft.corelib.text;

public final class MiniMessages
```

### 静态方法

#### parse()

```java
public static Component parse(String text)
```

解析 MiniMessage 格式文本。

**参数**：
| 参数名 | 类型   | 说明                 |
| ------ | ------ | -------------------- |
| `text` | String | MiniMessage 格式文本 |

**返回值**：`Component` 实例

**示例**：

```java
Component component = MiniMessages.parse("<gold>欢迎来到服务器！");
player.sendMessage(component);
```

---

#### serialize()

```java
public static String serialize(Component component)
```

将组件序列化为 MiniMessage 格式。

---

#### plain()

```java
public static String plain(Component component)
```

将组件转换为纯文本。

---

#### miniMessage()

```java
public static MiniMessage miniMessage()
```

获取 MiniMessage 实例。

---

## 错误处理最佳实践

### 1. 空值检查

```java
public void safeOperation(ItemSource source) {
    if (source == null) {
        plugin.getLogger().warning("物品源为空");
        return;
    }
}
```

### 2. 异常捕获

```java
public double safeEvaluate(String expression) {
    try {
        return ExpressionEngine.evaluate(expression);
    } catch (Exception e) {
        plugin.getLogger().warning("表达式计算失败: " + expression);
        return 0.0;
    }
}
```

### 3. 默认值处理

```java
int value = Numbers.tryParseInt(config.get("value"), 10);
```

### 4. 日志记录

```java
if (plugin.appConfig().debug()) {
    plugin.getLogger().info("调试信息: " + debugData);
}
```

---

---

## EmakiItemAssemblyService - 物品组装服务

### 类定义

```java
package emaki.jiuwu.craft.corelib.assembly;

public final class EmakiItemAssemblyService
```

### 构造方法

```java
public EmakiItemAssemblyService(
    EmakiNamespaceRegistry namespaceRegistry,
    EmakiItemLayerCodecRegistry codecRegistry,
    ItemSourceService itemSourceService
)
```

**参数**：
| 参数名              | 类型                        | 说明             |
| ------------------- | --------------------------- | ---------------- |
| `namespaceRegistry` | EmakiNamespaceRegistry      | 命名空间注册表   |
| `codecRegistry`     | EmakiItemLayerCodecRegistry | 层编解码器注册表 |
| `itemSourceService` | ItemSourceService           | 物品源服务       |

---

### preview()

```java
public ItemStack preview(EmakiItemAssemblyRequest request)
```

预览组装后的物品（不实际给予玩家）。

**参数**：
| 参数名    | 类型                       | 说明         |
| --------- | -------------------------- | ------------ |
| `request` | EmakiItemAssemblyRequest   | 组装请求对象 |

**返回值**：
- 成功：`ItemStack` 组装后的物品
- 失败：`null`

**示例**：

```java
EmakiItemAssemblyRequest request = new EmakiItemAssemblyRequest(
    ItemSourceUtil.parse("ni-base_sword"),
    1,
    null,
    List.of(
        new ForgeLayerSnapshot("forge", forgeSnapshot),
        new AttributeLayerSnapshot("attribute", attributeSnapshot)
    )
);

ItemStack preview = assemblyService.preview(request);
```

---

### give()

```java
public ItemStack give(Player player, EmakiItemAssemblyRequest request)
```

组装物品并给予玩家。

**参数**：
| 参数名    | 类型                     | 说明         |
| --------- | ------------------------ | ------------ |
| `player`  | Player                   | 目标玩家     |
| `request` | EmakiItemAssemblyRequest | 组装请求对象 |

**返回值**：
- 成功：`ItemStack` 给予的物品
- 失败：`null`

**说明**：
- 物品会尝试放入玩家背包
- 背包满时会掉落在玩家位置

---

### rebuild()

```java
public ItemStack rebuild(ItemStack itemStack)
```

重新构建物品（重新渲染所有层）。

**参数**：
| 参数名      | 类型      | 说明     |
| ----------- | --------- | -------- |
| `itemStack` | ItemStack | 待重建物品 |

**返回值**：重建后的 `ItemStack`

**用途**：当层的配置发生变化时，重新渲染物品的名称、Lore和属性

---

### isEmakiItem()

```java
public boolean isEmakiItem(ItemStack itemStack)
```

检查物品是否为 Emaki 组装物品。

**参数**：
| 参数名      | 类型      | 说明     |
| ----------- | --------- | -------- |
| `itemStack` | ItemStack | 待检查物品 |

**返回值**：`boolean`

---

### readBaseSource()

```java
public ItemSource readBaseSource(ItemStack itemStack)
```

读取物品的基础物品源。

**返回值**：`ItemSource` 或 `null`

---

### readActiveLayers()

```java
public List<String> readActiveLayers(ItemStack itemStack)
```

读取物品的激活层列表。

**返回值**：`List<String>` 层ID列表（按优先级排序）

---

### readLayerSnapshots()

```java
public Map<String, EmakiItemLayerSnapshot> readLayerSnapshots(ItemStack itemStack)
```

读取物品的所有层数据快照。

**返回值**：`Map<String, EmakiItemLayerSnapshot>` 层ID到快照的映射

---

## PdcService - PDC数据服务

### 类定义

```java
package emaki.jiuwu.craft.corelib.pdc;

public final class PdcService
```

### 构造方法

```java
public PdcService(String rootNamespace)
```

**参数**：
| 参数名           | 类型   | 说明           |
| ---------------- | ------ | -------------- |
| `rootNamespace`  | String | 根命名空间名称 |

---

### partition()

```java
public PdcPartition partition(String name)
```

创建数据分区。

**参数**：
| 参数名 | 类型   | 说明       |
| ------ | ------ | ---------- |
| `name` | String | 分区名称   |

**返回值**：`PdcPartition` 分区实例

**示例**：

```java
PdcService pdcService = new PdcService("emaki");
PdcPartition itemPartition = pdcService.partition("item");
```

---

### get() / set() / has()

```java
public <T> T get(ItemStack itemStack, PdcPartition partition, String key, PersistentDataType<T, T> type)
public <T> void set(ItemStack itemStack, PdcPartition partition, String key, PersistentDataType<T, T> type, T value)
public <T> boolean has(ItemStack itemStack, PdcPartition partition, String key, PersistentDataType<T, T> type)
```

读写 PDC 数据。

**参数**：
| 参数名      | 类型                    | 说明           |
| ----------- | ----------------------- | -------------- |
| `itemStack` | ItemStack               | 物品实例       |
| `partition` | PdcPartition            | 数据分区       |
| `key`       | String                  | 数据键         |
| `type`      | PersistentDataType<T,T> | 数据类型       |
| `value`     | T                       | 数据值（set用）|

**支持的数据类型**：
- `PersistentDataType.STRING`
- `PersistentDataType.INTEGER`
- `PersistentDataType.DOUBLE`
- `PersistentDataType.LONG`
- `PersistentDataType.BYTE`
- `PersistentDataType.SHORT`
- `PersistentDataType.FLOAT`
- `PersistentDataType.BOOLEAN`

---

### readBlob() / writeBlob()

```java
public <T> T readBlob(ItemStack itemStack, PdcPartition partition, String key, SnapshotCodec<T> codec)
public <T> void writeBlob(ItemStack itemStack, PdcPartition partition, String key, SnapshotCodec<T> codec, T value)
```

读写复杂数据对象（通过编解码器序列化）。

**参数**：
| 参数名      | 类型              | 说明         |
| ----------- | ----------------- | ------------ |
| `codec`     | SnapshotCodec<T>  | 编解码器     |
| `value`     | T                 | 数据对象     |

**示例**：

```java
public class AttributeSnapshotCodec implements SnapshotCodec<AttributeSnapshot> {
    @Override
    public AttributeSnapshot decode(byte[] data) {
        // 反序列化逻辑
    }
    
    @Override
    public byte[] encode(AttributeSnapshot value) {
        // 序列化逻辑
    }
}

// 使用
AttributeSnapshot snapshot = pdcService.readBlob(itemStack, partition, "snapshot", new AttributeSnapshotCodec());
```

---

## SignatureUtil - 签名工具

### 类定义

```java
package emaki.jiuwu.craft.corelib.pdc;

public final class SignatureUtil
```

### 静态方法

#### stableSignature()

```java
public static String stableSignature(Object value)
public static String stableSignature(List<?> values)
```

生成稳定的签名哈希。

**参数**：
| 参数名  | 类型     | 说明         |
| ------- | -------- | ------------ |
| `value` | Object   | 待签名对象   |
| `values`| List<?>  | 待签名对象列表 |

**返回值**：`String` 签名字符串

**用途**：用于缓存验证，检测数据是否发生变化

---

#### combine()

```java
public static String combine(String... signatures)
```

合并多个签名。

**返回值**：合并后的签名字符串

---

## EmakiNamespaceRegistry - 命名空间注册表

### 类定义

```java
package emaki.jiuwu.craft.corelib.assembly;

public final class EmakiNamespaceRegistry
```

### register()

```java
public void register(EmakiNamespaceDefinition definition)
```

注册命名空间定义。

**参数**：
| 参数名       | 类型                      | 说明         |
| ------------ | ------------------------- | ------------ |
| `definition` | EmakiNamespaceDefinition  | 命名空间定义 |

**示例**：

```java
namespaceRegistry.register(new EmakiNamespaceDefinition("forge", 100, "Forge"));
namespaceRegistry.register(new EmakiNamespaceDefinition("attribute", 200, "Attribute"));
```

---

### orderNamespaces()

```java
public List<String> orderNamespaces(Collection<String> ids)
```

按优先级排序命名空间。

**返回值**：排序后的命名空间ID列表

---

## EmakiItemLayerSnapshot - 物品层快照

### 类定义

```java
package emaki.jiuwu.craft.corelib.assembly;

public record EmakiItemLayerSnapshot(String namespaceId, Map<String, Object> data)
```

### 访问器方法

| 方法           | 返回类型             | 说明         |
| -------------- | -------------------- | ------------ |
| `namespaceId()`| String               | 命名空间ID   |
| `data()`       | Map<String, Object>  | 层数据映射   |

### toMap()

```java
public Map<String, Object> toMap()
```

转换为可序列化的映射。

---

## 下一步

- [常见问题](Emaki_CoreLib-常见问题) - 查看常见问题解答
- [使用示例](Emaki_CoreLib-使用示例) - 查看完整示例代码
