# EmakiCoreLib API 文档

> **面向读者：** 插件开发者、需要进行二次开发的人员
>
> 如果你只是想配置或使用插件，请查看[使用文档](./EmakiCoreLib.md)。本页包含代码接口和技术实现细节。

## 插件入口

获取插件实例：

```java
EmakiCoreLibPlugin coreLib = EmakiCoreLibPlugin.getInstance();
```

## 核心服务接口

通过插件实例可以访问以下核心服务：

| Getter                     | 返回类型                    | 用途                           |
| -------------------------- | --------------------------- | ------------------------------ |
| `actionRegistry()`         | ActionRegistry              | 注册或移除动作                 |
| `actionTemplateRegistry()` | ActionTemplateRegistry      | 访问和管理动作模板             |
| `actionExecutor()`         | ActionExecutor              | 执行动作批次                   |
| `placeholderRegistry()`    | PlaceholderRegistry         | 注册自定义占位符解析器         |
| `itemSourceService()`      | ItemSourceService           | 注册解析器、识别来源并创建物品 |
| `namespaceRegistry()`      | EmakiNamespaceRegistry      | 注册装配命名空间               |
| `itemLayerCodecRegistry()` | EmakiItemLayerCodecRegistry | 注册层快照编解码器             |
| `itemAssemblyService()`    | EmakiItemAssemblyService    | 预览、发放、重建装配物品       |
| `pdcService()`             | PdcService                  | 访问持久化数据工具（PDC）      |
| `asyncTaskScheduler()`     | AsyncTaskScheduler          | 提交异步任务                   |
| `asyncYamlFiles()`         | AsyncYamlFiles              | 异步 YAML 文件处理             |
| `performanceMonitor()`     | PerformanceMonitor          | 记录性能数据                   |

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

### 内建物品源桥

CoreLib 当前内建以下来源桥：

- `vanilla`
- `mmoitems`
- `itemsadder`
- `nexo`

其中 `ItemsAdder` 与 `Nexo` 的桥接会等待对应官方加载事件完成后再进入可用状态。

### 常用服务方法

```java
ItemSource source = coreLib.itemSourceService().identifyItem(itemStack);
ItemStack rebuilt = coreLib.itemSourceService().createItem(source, 1);
```

### 与装配系统的关系

物品源层只负责拿到基础 `ItemStack`。

- 需要继续做名称修改和 Lore 修改时，交给 `ItemAssemblyService`
- 在动作系统里，继续使用 `createitem` / `edititem` / `senditem`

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

## Lore 操作系统 API

> **版本说明：** 以下 API 基于字段标准化后的最新版本（2026-04-08）。所有字段名已统一为 snake_case 风格，旧版字段名已被移除。

### 核心类与 Record 类型

#### SearchInsertConfig - 搜索插入配置

```java
public record SearchInsertConfig(
    String actionType,           // 动作类型（如 "search_insert_below"）
    SearchMode searchMode,       // 搜索模式
    InsertPosition insertPosition, // 插入位置
    int matchIndex,              // 匹配索引（第几个命中）
    String searchPattern,        // 搜索模式/目标文本
    boolean caseInsensitive,     // 是否忽略大小写
    List<String> contentLines,   // 要插入的内容行列表
    boolean styleInheritance,    // 是否继承锚点行样式
    OnNotFoundPolicy onNotFoundPolicy // 未找到时的处理策略
)
```

**字段访问示例：**

```java
SearchInsertConfig config = new SearchInsertConfig(
    "exact_search_insert_below",
    SearchMode.EXACT,
    InsertPosition.BELOW,
    1,
    "锻造属性:",
    false,
    List.of("火焰伤害: +10"),
    true,
    OnNotFoundPolicy.APPEND_TO_END
);

// 使用标准化的 getter 方法
String pattern = config.searchPattern();       // "锻造属性:"
List<String> lines = config.contentLines();     // ["火焰伤害: +10"]
boolean ignoreCase = config.caseInsensitive(); // false
```

#### LoreSearchInsertResult - 操作结果

```java
public record LoreSearchInsertResult(
    List<String> modifiedLore,      // 修改后的 Lore 列表
    LoreSearchInsertStatus executionStatus, // 执行状态
    String statusMessage,           // 状态消息
    boolean mutationApplied         // 是否实际应用了修改
)
```

**使用示例：**

```java
LoreSearchInsertResult result = processor.apply(config, currentLore);

if (result.mutationApplied()) {
    List<String> newLore = result.modifiedLore();
    System.out.println("Lore 已更新");
} else {
    System.out.println(result.statusMessage());
}
```

#### EmakiPresentationEntry - 展示条目

```java
public record EmakiPresentationEntry(
    String entryType,            // 条目类型（如 "name_append", "lore_insert"）
    String searchPattern,        // 搜索锚点
    String contentTemplate,      // 内容模板
    int sequenceOrder,           // 序列顺序
    String sourceNamespace       // 来源命名空间
)
```

**从 Map 反序列化（仅支持标准化字段名）：**

```java
Map<String, Object> map = Map.of(
    "entry_type", "lore_append",
    "search_pattern", "属性:",
    "content_template", "{damage} 伤害",
    "sequence_order", 5,
    "source_namespace", "attribute"
);

EmakiPresentationEntry entry = EmakiPresentationEntry.fromMap(map);
```

### 枚举类型

#### SearchMode - 搜索模式

| 枚举值     | 说明             |
| ---------- | ---------------- |
| `CONTAINS` | 包含匹配（默认） |
| `EXACT`    | 完全相等匹配     |
| `REGEX`    | 正则表达式匹配   |

#### InsertPosition - 插入位置

| 枚举值  | 说明             |
| ------- | ---------------- |
| `ABOVE` | 在命中行上方插入 |
| `BELOW` | 在命中行下方插入 |

#### OnNotFoundPolicy - 未找到策略

| 枚举值          | 说明             |
| --------------- | ---------------- |
| `SKIP`          | 跳过操作，不报错 |
| `ERROR`         | 记录配置错误反馈 |
| `APPEND_TO_END` | 追加到 Lore 末尾 |

#### LoreSearchInsertStatus - 执行状态

| 枚举值                | 说明             |
| --------------------- | ---------------- |
| `APPLIED`             | 成功应用修改     |
| `SKIPPED_NOT_FOUND`   | 未找到目标，跳过 |
| `ERROR_NOT_FOUND`     | 未找到目标，报错 |
| `ERROR_INVALID_REGEX` | 正则表达式无效   |

### 配置文件格式（YAML）

#### 标准化后的完整配置示例

```yaml
# lore_actions 配置（使用标准化字段名）
lore_actions:
  # 示例 1：精确搜索并插入
  - action: "exact_search_insert_below[1]"
    search_mode: exact
    insert_position: below
    match_index: 1
    search_pattern: "稀有度：传说"
    case_insensitive: false
    content_lines:
      - "{damage} 物理伤害"
      - "{critical_chance}% 暴击率"
    style_inheritance: true
    on_not_found_policy: append_to_end

  # 示例 2：正则搜索
  - action: "regex_search_insert_above[2]"
    search_pattern: ".*属性.*"
    case_insensitive: true
    content_lines:
      - "<gold>稀有词条</gold>"
    on_not_found_policy: skip

  # 示例 3：固定位置追加
  - action: "append"
    content_lines:
      - "<gray>由锻造获得</gray>"
```

### 完整代码示例

#### 场景 1：程序化创建 Lore 操作

```java
import emaki.jiuwu.craft.corelib.assembly.lore.*;
import java.util.List;

public class LoreExample {

    public void addAttributeLine(List<String> currentLore) {
        // 创建配置（使用新的标准化 API）
        SearchInsertConfig config = new SearchInsertConfig(
            "exact_search_insert_below",
            SearchMode.EXACT,
            InsertPosition.BELOW,
            1,
            "基础属性:",
            false,
            List.of("<red>火焰伤害: +10</red>"),
            true,
            OnNotFoundPolicy.APPEND_TO_END
        );

        // 获取处理器实例
        LoreSearchInsertProcessor processor = /* 从 CoreLib 获取 */;

        // 执行操作
        LoreSearchInsertResult result = processor.apply(config, currentLore);

        // 处理结果
        switch (result.executionStatus()) {
            case APPLIED -> System.out.println("✓ Lore 已更新");
            case SKIPPED_NOT_FOUND -> System.out.println("⚠ 未找到目标行，已跳过");
            case ERROR_NOT_FOUND -> System.err.println("✗ 错误：未找到目标行");
            default -> System.err.println("未知状态：" + result.statusMessage());
        }
    }
}
```

#### 场景 2：批量处理多个操作

```java
public void applyMultipleActions(List<String> originalLore) {
    List<String> workingLore = new ArrayList<>(originalLore);

    List<SearchInsertConfig> actions = List.of(
        new SearchInsertConfig(
            "append", SearchMode.CONTAINS, InsertPosition.BELOW,
            0, "", false,
            List.of("<gray>--- 物品信息 ---</gray>"),
            false, OnNotFoundPolicy.SKIP
        ),
        new SearchInsertConfig(
            "exact_search_insert_below", SearchMode.EXACT, InsertPosition.BELOW,
            1, "攻击力:", false,
            List.of("<red>+12</red>"),
            true, OnNotFoundPolicy.ERROR
        )
    );

    for (SearchInsertConfig config : actions) {
        LoreSearchInsertResult result = processor.apply(config, workingLore);
        if (result.mutationApplied()) {
            workingLore = result.modifiedLore();
        }
    }

    return workingLore;
}
```

### 字段命名规范总结

| 类别         | Java 字段名（camelCase） | YAML 配置键（snake_case） |
| ------------ | ------------------------ | ------------------------- |
| 动作类型     | `actionType`             | `action_type`             |
| 搜索模式     | `searchMode`             | `search_mode`             |
| 插入位置     | `insertPosition`         | `insert_position`         |
| 匹配索引     | `matchIndex`             | `match_index`             |
| 搜索模式文本 | `searchPattern`          | `search_pattern`          |
| 大小写敏感   | `caseInsensitive`        | `case_insensitive`        |
| 内容行列表   | `contentLines`           | `content_lines`           |
| 样式继承     | `styleInheritance`       | `style_inheritance`       |
| 未找到策略   | `onNotFoundPolicy`       | `on_not_found_policy`     |
| 条目类型     | `entryType`              | `entry_type`              |
| 内容模板     | `contentTemplate`        | `content_template`        |
| 序列顺序     | `sequenceOrder`          | `sequence_order`          |
| 来源命名空间 | `sourceNamespace`        | `source_namespace`        |

### 迁移指南

如果你正在从旧版本升级：

1. **配置文件迁移**：将所有 YAML 配置中的旧字段名替换为新名称
2. **代码重构**：更新所有 Java 代码中的方法调用和字段访问
3. **测试验证**：确保所有 Lore 操作在升级后正常工作

详细的迁移步骤和前后对比请参考 [EmakiCoreLib-Lore-Migration-Guide](./EmakiCoreLib-Lore-Migration-Guide.md)。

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
