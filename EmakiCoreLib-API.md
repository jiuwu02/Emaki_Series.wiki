# EmakiCoreLib API

本页只讨论当前代码层面对外可用的扩展面，不承担功能介绍。

## 插件入口

当前最直接的入口是 `EmakiCoreLibPlugin`。

### 常用获取方式

```java
EmakiCoreLibPlugin coreLib = EmakiCoreLibPlugin.getInstance();
```

### 当前可从插件实例拿到的核心服务

| Getter | 作用 |
| --- | --- |
| `actionRegistry()` | 注册或移除动作 |
| `actionTemplateRegistry()` | 访问动作模板 |
| `actionExecutor()` | 执行动作批次 |
| `placeholderRegistry()` | 注册占位符解析器 |
| `itemSourceService()` | 注册物品源解析器 |
| `namespaceRegistry()` | 注册装配命名空间 |
| `itemLayerCodecRegistry()` | 注册层快照编解码 |
| `itemAssemblyService()` | 预览、发放、重建装配物品 |
| `pdcService()` | 访问持久化数据工具 |
| `asyncTaskScheduler()` | 提交异步任务 |
| `asyncYamlFiles()` | 异步 YAML 文件处理 |
| `performanceMonitor()` | 记录性能数据 |

## 动作扩展 SPI

### 核心接口

- `Action`
- `ActionParameter`
- `ActionExecutionMode`
- `ActionContext`

### 最小动作示例

```java
public final class ExampleAction implements Action {

    @Override
    public String id() {
        return "example";
    }

    @Override
    public String description() {
        return "Example action";
    }

    @Override
    public String category() {
        return "demo";
    }

    @Override
    public List<ActionParameter> parameters() {
        return List.of(
                ActionParameter.required("text", ActionParameterType.STRING, "Message text")
        );
    }

    @Override
    public ActionResult execute(ActionContext context, Map<String, String> arguments) {
        return ActionResult.ok();
    }
}
```

### 注册方式

```java
coreLib.actionRegistry().register(new ExampleAction());
```

## 物品源扩展 SPI

### 核心接口

- `ItemSource`
- `ItemSourceResolver`

### 解析器职责

| 方法 | 作用 |
| --- | --- |
| `id()` | 解析器唯一 ID |
| `priority()` | 优先级，数值越高越先匹配 |
| `supports(source)` | 是否支持创建某类来源 |
| `identify(itemStack)` | 从物品识别来源 |
| `create(source, amount)` | 从来源创建物品 |

### 注册方式

```java
coreLib.itemSourceService().registerResolver(myResolver);
```

## 装配扩展 SPI

### 核心类型

- `EmakiItemAssemblyRequest`
- `EmakiItemLayerSnapshot`
- `AssemblyFeedbackHandler`

### 常见使用方式

```java
ItemStack preview = coreLib.itemAssemblyService().preview(request);
ItemStack result = coreLib.itemAssemblyService().give(player, request);
```

### 反馈处理器用途

`AssemblyFeedbackHandler` 适合把 Lore 搜索失败、正则错误、配置错误转成业务层可读提示。

## 占位符扩展 SPI

### 核心接口

- `PlaceholderResolver`

### 注册方式

```java
coreLib.placeholderRegistry().register((context, text) -> text);
```

## 经济扩展 SPI

### 核心接口

- `EconomyProvider`

它定义了：

- `getBalance`
- `add`
- `remove`
- `set`

如果需要自定义货币后端，应该围绕这个抽象实现。

## 使用建议

- 只把真正可复用的能力注册到 CoreLib
- 业务插件扩展前先确认该点是否已经有稳定接口
- 不要把纯内部实现细节误当成长期公共 API 依赖
