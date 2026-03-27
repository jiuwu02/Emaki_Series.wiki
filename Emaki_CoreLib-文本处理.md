# Emaki CoreLib - 文本处理

## 概述

`Emaki_CoreLib` 的文本处理能力主要集中在 `emaki.jiuwu.craft.corelib.text` 包中，用于统一处理字符串清洗、MiniMessage 解析、控制台输出和模板替换。

这一层的目标不是做复杂的聊天系统，而是为 GUI、动作系统、语言文件和日志输出提供一致、可复用的文本基础设施。

## 组成模块

| 类名             | 作用                                                       |
| ---------------- | ---------------------------------------------------------- |
| `Texts`          | 通用字符串工具、模板替换、列表归一化、MiniMessage 标签剥离 |
| `MiniMessages`   | MiniMessage 解析、序列化、纯文本转换                       |
| `ConsoleOutputs` | 控制台渐变 ASCII 输出                                      |

## Texts

`Texts` 提供了最常用的文本工具方法，适合在配置解析、消息渲染和参数处理时复用。

### 常见能力

- `toStringSafe`：安全转字符串
- `isBlank` / `isNotBlank`：空白判断
- `trim` / `lower` / `upper`：基础格式处理
- `contains` / `startsWith` / `endsWith`：字符串匹配
- `stripMiniTags`：去除 MiniMessage 标签
- `formatTemplate`：按 `{key}` 占位符替换模板
- `asStringList`：把单值或集合统一转为字符串列表

### 示例

```java
String message = Texts.formatTemplate(
    "<green>欢迎你, {player}</green>",
    Map.of("player", player.getName())
);

boolean enabled = Texts.isNotBlank(message);
String plain = Texts.stripMiniTags(message);
```

## MiniMessages

`MiniMessages` 是对 Adventure `MiniMessage` 的统一封装，用来减少业务层直接处理底层解析器的重复代码。

### 主要能力

- `parse(String)`：把文本解析成 `Component`
- `serialize(Component)`：把组件重新序列化为 MiniMessage 文本
- `plain(Component)`：提取纯文本

### 示例

```java
Component component = MiniMessages.parse("<gold>锻造成功</gold>");
String plain = MiniMessages.plain(component);
```

## ConsoleOutputs

`ConsoleOutputs` 主要用于插件启动阶段的控制台表现，目前提供渐变 ASCII 输出能力。

### 示例

```java
ConsoleOutputs.sendGradientAscii(plugin, """
  _____                 _ 
 | ____|_ __ ___   __ _| |
 |  _| | '_ ` _ \\ / _` | |
 | |___| | | | | | (_| | |
 |_____|_| |_| |_|\\__,_|_|
""");
```

## 适用场景

- 语言文件消息渲染
- GUI 物品名和 Lore 模板替换
- Action System 中的消息动作
- 控制台启动和调试输出
- 将复杂组件文本回退为纯文本日志

## 相关文档

- [项目概述](Emaki_CoreLib-项目概述)
- [动作系统](Emaki_CoreLib-动作系统)
- [GUI系统](Emaki_CoreLib-GUI系统)
- [API接口文档](Emaki_CoreLib-API接口文档)
