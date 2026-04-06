# EmakiCoreLib API 文档

> **面向读者：** 插件开发者、需要进行二次开发的人员
>
> 如果你只是想配置或使用插件，请查看[使用文档](EmakiCoreLib)。本页包含代码接口和技术实现细节。

## 插件入口

获取插件实例：

```java
EmakiCoreLibPlugin coreLib = EmakiCoreLibPlugin.getInstance();
```

## 核心服务接口

通过插件实例可以访问以下核心服务：

| Getter                     | 返回类型                    | 用途                      |
| -------------------------- | --------------------------- | ------------------------- |
| `actionRegistry()`         | ActionRegistry              | 注册或移除动作            |
| `actionTemplateRegistry()` | ActionTemplateRegistry      | 访问和管理动作模板        |
| `actionExecutor()`         | ActionExecutor              | 执行动作批次              |
| `placeholderRegistry()`    | PlaceholderRegistry         | 注册自定义占位符解析器    |
| `itemSourceService()`      | ItemSourceService           | 注册物品源解析器          |
| `namespaceRegistry()`      | EmakiNamespaceRegistry      | 注册装配命名空间          |
| `itemLayerCodecRegistry()` | EmakiItemLayerCodecRegistry | 注册层快照编解码器        |
| `itemAssemblyService()`    | EmakiItemAssemblyService    | 预览、发放、重建装配物品  |
| `pdcService()`             | PdcService                  | 访问持久化数据工具（PDC） |
| `asyncTaskScheduler()`     | AsyncTaskScheduler          | 提交异步任务              |
| `asyncYamlFiles()`         | AsyncYamlFiles              | 异步 YAML 文件处理        |
| `performanceMonitor()`     | PerformanceMonitor          | 记录性能数据              |

## 动作系统扩展

### 核心接口

- `Action` - 动作接口
- `ActionParameter` - 参数定义
- `ActionExecutionMode` - 执行模式（SYNC/ASYNC_IO）
- `ActionContext` - 执行上下文

### 实现自定义动作

```java
public final class MyCustomAction implements Action {

    @Override
    public String id() {
        return "my_action";  // 动作ID（小写）
    }

    @Override
    public String description() {
        return "My custom action";
    }

    @Override
    public String category() {
        return "custom";  // 分类
    }

    @Override
    public List<ActionParameter> parameters() {
        return List.of(
            ActionParameter.required("text", ActionParameterType.STRING, "Message text")
        );
    }

    @Override
    public ActionResult execute(ActionContext context, Map<String, String> arguments) {
        // 你的逻辑
        String text = arguments.get("text");
        // ...
        return ActionResult.ok();
    }
}
```

### 注册自定义动作

```java
coreLib.actionRegistry().register(new MyCustomAction());
```

### 参数类型

| 类型      | 说明                       |
| --------- | -------------------------- |
| `STRING`  | 字符串                     |
| `INTEGER` | 整数                       |
| `DOUBLE`  | 浮点数                     |
| `BOOLEAN` | 布尔值                     |
| `TIME`    | 时间值（支持 t/s/ms 单位） |

## 物品源扩展

### 核心接口

- `ItemSource` - 物品源标识
- `ItemSourceResolver` - 物品源解析器

### 解析器方法

| 方法                     | 说明                       |
| ------------------------ | -------------------------- |
| `id()`                   | 解析器唯一标识             |
| `priority()`             | 优先级（数值越高越先匹配） |
| `supports(source)`       | 是否支持创建某类来源       |
| `identify(itemStack)`    | 从物品栈识别其来源         |
| `create(source, amount)` | 从来源标识创建物品         |

### 注册解析器

```java
coreLib.itemSourceService().registerResolver(myCustomResolver);
```

## 物品装配扩展

### 核心类型

- `EmakiItemAssemblyRequest` - 装配请求
- `EmakiItemLayerSnapshot` - 层快照
- `AssemblyFeedbackHandler` - 反馈处理器

### 使用装配服务

```java
// 预览（不实际发放）
ItemStack preview = coreLib.itemAssemblyService().preview(request);

// 发放给玩家
ItemStack result = coreLib.itemAssemblyService().give(player, request);

// 重建已有物品
ItemStack rebuilt = coreLib.itemAssemblyService().rebuild(itemStack);
```

### 反馈处理器

`AssemblyFeedbackHandler` 用于将 Lore 搜索失败、正则错误、配置错误转换为业务层可读的提示信息。

## 占位符扩展

### 核心接口

- `PlaceholderResolver` - 占位符解析器接口

### 注册自定义占位符

```java
coreLib.placeholderRegistry().register((context, text) -> {
    // 处理逻辑
    if (text.startsWith("myplugin_")) {
        return resolveMyPlaceholder(text);
    }
    return text;  // 无法识别时返回原文本
});
```

## 经济系统扩展

### 核心接口

- `EconomyProvider` - 经济提供商抽象

**方法：**
- `getBalance(player, currency)` - 查询余额
- `add(player, currency, amount)` - 增加余额
- `remove(player, currency, amount)` - 扣减余额
- `set(player, currency, amount)` - 设置余额

如果需要支持自定义货币后端，可以实现此接口并注册。

## 异步任务

### 提交异步任务

```java
coreLib.asyncTaskScheduler().submit(() -> {
    // 耗时操作（文件IO、网络请求等）
}).thenRunSync(() -> {
    // 回到主线程更新游戏状态
});
```

### 性能监控

```java
// 开始记录
var snapshot = coreLib.performanceMonitor().startOperation("my_operation");

// ... 执行操作 ...

// 结束记录
snapshot.complete();
```

## 开发建议

1. **只注册真正可复用的能力** - 不要把内部实现细节暴露为公共 API
2. **确认接口稳定性** - 扩展前先确认该接入点是否有稳定保证
3. **使用官方 SPI 优先** - 优先使用本页列出的扩展点，避免直接依赖内部类
4. **测试兼容性** - 升级 CoreLib 后测试你的扩展是否仍然正常工作
