# API参考

本文档面向插件开发者，介绍如何在您的插件中集成和使用 EmakiCoreLib 提供的API。

## 依赖配置

### Maven

在 `pom.xml` 中添加依赖：

```xml
<dependency>
    <groupId>emaki.jiuwu.craft</groupId>
    <artifactId>EmakiCoreLib</artifactId>
    <version>1.3.0</version>
    <scope>provided</scope>
</dependency>
```

### Gradle

在 `build.gradle` 中添加依赖：

```groovy
dependencies {
    compileOnly 'emaki.jiuwu.craft:EmakiCoreLib:1.3.0'
}
```

### plugin.yml 配置

在您的 `plugin.yml` 中声明依赖：

```yaml
name: MyPlugin
depend:
  - EmakiCoreLib
softdepend:
  - PlaceholderAPI
```

## 获取插件实例

### 通过Bukkit获取

```java
EmakiCoreLibPlugin coreLib = (EmakiCoreLibPlugin) Bukkit.getPluginManager().getPlugin("EmakiCoreLib");
```

### 通过服务管理器

```java
ServicesManager servicesManager = Bukkit.getServicesManager();
ActionExecutor actionExecutor = servicesManager.load(ActionExecutor.class);
```

## 核心API

### 动作系统 API

#### ActionExecutor

动作执行器是动作系统的核心入口。

```java
public interface ActionExecutor {
    ActionResult execute(ActionContext context, String actionLine);
    ActionBatchResult executeBatch(ActionContext context, List<String> actionLines);
}
```

**使用示例**：

```java
public class MyPlugin extends JavaPlugin {
    
    private ActionExecutor actionExecutor;
    
    @Override
    public void onEnable() {
        actionExecutor = Bukkit.getServicesManager().load(ActionExecutor.class);
    }
    
    public void executeActions(Player player, List<String> actions) {
        ActionContext context = ActionContext.of(player);
        ActionBatchResult result = actionExecutor.executeBatch(context, actions);
        
        if (!result.isSuccess()) {
            getLogger().warning("动作执行失败: " + result.getErrors());
        }
    }
}
```

#### ActionContext

动作上下文包含动作执行所需的环境信息。

```java
public class ActionContext {
    public static ActionContext of(Player player);
    public static ActionContext of(Player player, Map<String, Object> variables);
    
    public Player getPlayer();
    public LivingEntity getEntity();
    public Map<String, Object> getVariables();
    public ActionContext withVariable(String key, Object value);
}
```

**使用示例**：

```java
ActionContext context = ActionContext.of(player)
    .withVariable("custom_value", 100)
    .withVariable("target_name", target.getName());

actionExecutor.execute(context, "send_message text=\"Hello {target_name}!\"");
```

#### 注册自定义动作

您可以通过API注册自定义动作类型。

```java
public class CustomAction implements Action {
    
    @Override
    public String getName() {
        return "custom_action";
    }
    
    @Override
    public ActionResult execute(ActionContext context, ActionParameter parameter) {
        Player player = context.getPlayer();
        String value = parameter.getString("value", "default");
        
        return ActionResult.success();
    }
}

// 注册动作
ActionRegistry registry = Bukkit.getServicesManager().load(ActionRegistry.class);
registry.register(new CustomAction());
```

### GUI系统 API

#### GuiService

GUI服务提供界面打开和管理功能。

```java
public interface GuiService {
    void openGui(Player player, GuiOpenRequest request);
    void closeGui(Player player);
    Optional<GuiSession> getSession(Player player);
}
```

**使用示例**：

```java
public void openCustomGui(Player player) {
    GuiService guiService = Bukkit.getServicesManager().load(GuiService.class);
    
    GuiOpenRequest request = GuiOpenRequest.builder()
        .templateId("my_gui_template")
        .variable("title", "自定义标题")
        .variable("player_name", player.getName())
        .build();
    
    guiService.openGui(player, request);
}
```

#### GuiSession

GUI会话代表玩家当前打开的界面状态。

```java
public interface GuiSession {
    Player getPlayer();
    GuiTemplate getTemplate();
    Map<String, Object> getVariables();
    void setVariable(String key, Object value);
    void refresh();
    void close();
}
```

### 物品来源 API

#### ItemSourceService

物品来源服务提供统一的物品获取接口。

```java
public interface ItemSourceService {
    Optional<ItemStack> resolveItem(String source);
    void registerSource(String prefix, ItemSourceResolver resolver);
}
```

**使用示例**：

```java
ItemSourceService itemService = Bukkit.getServicesManager().load(ItemSourceService.class);

// 解析物品
Optional<ItemStack> item = itemService.resolveItem("ni:flame_sword");
if (item.isPresent()) {
    player.getInventory().addItem(item.get());
}
```

#### 注册自定义物品来源

```java
public class MyItemResolver implements ItemSourceResolver {
    
    @Override
    public String getPrefix() {
        return "myplugin";
    }
    
    @Override
    public Optional<ItemStack> resolve(String identifier) {
        // 根据identifier创建并返回物品
        return Optional.ofNullable(createMyItem(identifier));
    }
}

// 注册
ItemSourceService itemService = Bukkit.getServicesManager().load(ItemSourceService.class);
itemService.registerSource("myplugin", new MyItemResolver());
```

### PDC服务 API

#### PdcService

PDC服务提供类型安全的数据持久化功能。

```java
public interface PdcService {
    <T> void set(PersistentDataHolder holder, NamespacedKey key, T value, SnapshotCodec<T> codec);
    <T> Optional<T> get(PersistentDataHolder holder, NamespacedKey key, SnapshotCodec<T> codec);
    <T> void setPartition(PersistentDataHolder holder, String partition, String key, T value, SnapshotCodec<T> codec);
    <T> Optional<T> getPartition(PersistentDataHolder holder, String partition, String key, SnapshotCodec<T> codec);
}
```

**使用示例**：

```java
PdcService pdcService = Bukkit.getServicesManager().load(PdcService.class);
NamespacedKey key = new NamespacedKey(myPlugin, "custom_data");

// 存储数据
pdcService.set(player, key, myData, MyData.CODEC);

// 读取数据
Optional<MyData> data = pdcService.get(player, key, MyData.CODEC);
```

### 经济系统 API

#### EconomyManager

经济管理器提供统一的经济操作接口。

```java
public interface EconomyManager {
    boolean hasAccount(Player player);
    double getBalance(Player player);
    boolean withdraw(Player player, double amount);
    boolean deposit(Player player, double amount);
}
```

**使用示例**：

```java
EconomyManager economy = Bukkit.getServicesManager().load(EconomyManager.class);

// 检查余额
if (economy.getBalance(player) >= 100) {
    economy.withdraw(player, 100);
    giveReward(player);
}
```

### 表达式引擎 API

#### ExpressionEngine

表达式引擎提供数学表达式计算功能。

```java
public interface ExpressionEngine {
    double evaluate(String expression);
    double evaluate(String expression, Map<String, Double> variables);
}
```

**使用示例**：

```java
ExpressionEngine engine = Bukkit.getServicesManager().load(ExpressionEngine.class);

Map<String, Double> variables = Map.of(
    "base_damage", 100.0,
    "multiplier", 1.5
);

double result = engine.evaluate("base_damage * multiplier + 10", variables);
```

### 条件评估器 API

#### ConditionEvaluator

条件评估器提供条件判断功能。

```java
public interface ConditionEvaluator {
    boolean evaluate(String condition, Player player);
    boolean evaluate(String condition, Player player, Map<String, Object> context);
}
```

**使用示例**：

```java
ConditionEvaluator evaluator = Bukkit.getServicesManager().load(ConditionEvaluator.class);

boolean canForge = evaluator.evaluate("%player_level% >= 10 && %vault_eco_balance% >= 100", player);
if (canForge) {
    startForge(player);
}
```

## 事件系统

### 监听动作执行事件

```java
@EventHandler
public void onActionExecute(ActionExecuteEvent event) {
    String actionName = event.getActionName();
    Player player = event.getPlayer();
    
    getLogger().info("玩家 " + player.getName() + " 执行了动作: " + actionName);
}
```

### 监听GUI事件

```java
@EventHandler
public void onGuiOpen(GuiOpenEvent event) {
    Player player = event.getPlayer();
    String templateId = event.getTemplate().getTemplateId();
    
    getLogger().info("玩家 " + player.getName() + " 打开了GUI: " + templateId);
}

@EventHandler
public void onGuiClick(GuiClickEvent event) {
    Player player = event.getPlayer();
    int slot = event.getSlot();
    String slotId = event.getSlotId();
    
    getLogger().info("玩家 " + player.getName() + " 点击了槽位: " + slot + " (" + slotId + ")");
}
```

## 最佳实践

### 1. 使用服务管理器

始终通过Bukkit服务管理器获取服务实例，而不是直接访问插件实例：

```java
// 推荐
ActionExecutor executor = Bukkit.getServicesManager().load(ActionExecutor.class);

// 不推荐
EmakiCoreLibPlugin plugin = (EmakiCoreLibPlugin) Bukkit.getPluginManager().getPlugin("EmakiCoreLib");
```

### 2. 检查服务可用性

在使用服务前检查是否可用：

```java
ActionExecutor executor = Bukkit.getServicesManager().load(ActionExecutor.class);
if (executor == null) {
    getLogger().warning("EmakiCoreLib 服务不可用");
    return;
}
```

### 3. 使用try-with-resources

对于需要清理的资源，使用try-with-resources：

```java
try (GuiSession session = guiService.getSession(player).orElse(null)) {
    if (session != null) {
        session.refresh();
    }
}
```

## 下一步

- [动作系统](EmakiCoreLib-Action-System) - 深入了解动作系统
- [GUI系统](EmakiCoreLib-GUI-System) - 学习界面开发
- [配置说明](EmakiCoreLib-Configuration) - 详细配置参数
