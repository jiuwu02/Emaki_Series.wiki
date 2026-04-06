# EmakiCoreLib 经济与占位符

本页文档涵盖 EmakiCoreLib 的两大基础设施能力：**经济系统抽象层**和**占位符解析链**。

---

## 目录

- [EmakiCoreLib 经济与占位符](#emakicorelib-经济与占位符)
  - [目录](#目录)
  - [经济系统 (EconomyManager)](#经济系统-economymanager)
    - [EconomyProvider 接口](#economyprovider-接口)
    - [内置提供商](#内置提供商)
      - [VaultProvider](#vaultprovider)
      - [CoinsEngineProvider](#coinsengineprovider)
    - [自动选择逻辑](#自动选择逻辑)
    - [使用方式](#使用方式)
      - [通过动作系统（YAML）](#通过动作系统yaml)
      - [通过 Java API](#通过-java-api)
  - [占位符系统 (PlaceholderRegistry)](#占位符系统-placeholderregistry)
    - [三层解析器链](#三层解析器链)
    - [ActionContextPlaceholderResolver](#actioncontextplaceholderresolver)
    - [ActionInlineTokenResolver](#actioninlinetokenresolver)
    - [PlaceholderApiResolver](#placeholderapiresolver)

---

## 经济系统 (EconomyManager)

``EconomyManager`` 是经济操作的统一入口，屏蔽了不同经济插件（Vault、CoinsEngine）的实现差异。

### EconomyProvider 接口

所有经济后端都必须实现 `EconomyProvider` 接口：


| 方法            | 返回值                       | 说明                           |
| --------------- | ---------------------------- | ------------------------------ |
| `id()`          | String                       | 提供商标识，用于日志和配置引用 |
| `isAvailable()` | boolean                      | 检查依赖的插件是否已安装并可用 |
| `getBalance()`  | `CompletableFuture<Double>`  | 异步获取余额                   |
| `give()`        | `CompletableFuture<Void>`    | 给予货币                       |
| `take()`        | `CompletableFuture<Void>`    | 扣除货币                       |
| `set()`         | `CompletableFuture<Void>`    | 设置余额                       |
| `has()`         | `CompletableFuture<Boolean>` | 检查余额是否足够               |

> **注意：** 所有操作均为异步返回 `CompletableFuture`，避免阻塞主线程。

### 内置提供商

#### VaultProvider

基于 **Vault** API 的标准经济提供商。

| 特性          | 说明                                                  |
| ------------- | ----------------------------------------------------- |
| ID            | `"vault"`                                             |
| currency 参数 | 忽略（Vault 只支持单一货币）                          |
| 前置要求      | 安装了 Vault + 任一经济插件（如 EssentialsX、CMI 等） |
| 可用性检查    | 检测 `RegisteredServiceProvider<Economy>` 是否注册    |

#### CoinsEngineProvider

基于 **CoinsEngine** 插件的多货币提供商。

| 特性          | 说明                                                          |
| ------------- | ------------------------------------------------------------- |
| ID            | `"coinsengine"`                                               |
| currency 参数 | **必需**，指定具体的货币标识符（如 "coins", "diamond_coins"） |
| 前置要求      | 安装了 CoinsEngine 插件                                       |
| 多货币支持    | ✅ 支持 CoinsEngine 注册的所有自定义货币                       |

### 自动选择逻辑

当动作中指定 `provider: auto` 时，``EconomyManager`` 按以下规则选择提供商：

```
1. 如果请求中指定了 currency 参数
   → 优先尝试 CoinsEngine（因为只有它支持多货币）
   → 回退到 Vault

2. 如果未指定 currency
   → 尝试 Vault
   → 回退到 CoinsEngine

3. 都不可用
   → 返回 PROVIDER_UNAVAILABLE 错误
```

### 使用方式

#### 通过动作系统（YAML）

```yaml
# 自动选择
'givemoney amount=100'

# 显式指定 Vault
'givemoney amount=500 provider=vault'

# 指定 CoinsEngine 及其货币
'givemoney amount=200 provider=coinsengine currency=diamond_coins'
```

#### 通过 Java API

常规 Wiki 不再放 Java 调用片段。如果你需要从插件代码里主动调经济或占位符，请查看 [EmakiCoreLib API](EmakiCoreLib-API)。

---

## 占位符系统

占位符文本会按固定顺序被处理：

1. 先解析系统上下文占位符。
2. 再解析行内特殊标记。
3. 最后再交给 PlaceholderAPI（如果服务器安装了它）。

### 三层解析器链

所有解析器实现统一的 `PlaceholderResolver` 接口：


占位符会按**固定顺序**串联处理，前一个阶段的输出会作为下一个阶段的输入。

**注册顺序（默认）：**

| 优先级 | 解解器类                           | 处理内容                        |
| ------ | ---------------------------------- | ------------------------------- |
| 1      | `ActionContextPlaceholderResolver` | `%key%` 格式的上下文占位符      |
| 2      | `ActionInlineTokenResolver`        | `<show_item>` 等行内标记        |
| 3      | `PlaceholderApiResolver`           | `%papi_key%` 格式的 PAPI 占位符 |

### ActionContextPlaceholderResolver

``ActionContextPlaceholderResolver`` 是第一层解析器，处理 `%key%` 格式的占位符。

**工作原理：**
1. 使用正则 `%([^%]+)%` 匹配所有 `%...%` 占位符
2. 对每个匹配到的 key，从 `ActionContext.placeholders()` Map 中查找值
3. 找到则替换为对应值；找不到则保留原文本不变

**内置上下文占位符（无需外部注入）：**

| 占位符           | 来源                                    | 示例值                      |
| ---------------- | --------------------------------------- | --------------------------- |
| `%player_name%`  | `context.player().getName()`            | `Steve`                     |
| `%player_uuid%`  | `context.player().getUniqueId()`        | `550e8400-...`              |
| `%player_world%` | `context.player().getWorld().getName()` | `world`                     |
| `%player_x%`     | `context.player().getLocation().getX()` | `123.45`                    |
| `%player_y%`     | `context.player().getLocation().getY()` | `64.0`                      |
| `%player_z%`     | `context.player().getLocation().getZ()` | `-789.0`                    |
| `%phase%`        | `context.phase()`                       | `success`, `failure`, `pre` |

**外部注入示例（Forge 模块）：**


### ActionInlineTokenResolver

``ActionInlineTokenResolver`` 是第二层解析器，处理特殊的行内标记。

**当前支持的标记：**

| 标记          | 替换来源                           | 用途                                       |
| ------------- | ---------------------------------- | ------------------------------------------ |
| `<show_item>` | `context.placeholder("show_item")` | 在消息中插入物品悬浮展示组件（HoverEvent） |

**使用场景：**
```yaml
- 'broadcastmessage text="%player_name% 获得了 <show_item>"'
```

### PlaceholderApiResolver

``PlaceholderApiResolver`` 是第三层（可选）解析器，仅在服务端安装了 **PlaceholderAPI** 时激活。

**激活条件：**
- Bukkit Server 中存在 PlaceholderAPI 插件实例
- `PlaceholderAPIPlugin.getInstance() != null`

**行为：**
- 将文本传递给 `PlaceholderAPI.setPlaceholders(player, text)` 进行解析
- 支持所有已安装的 PAPI 扩展插件的占位符

**示例：**
```yaml
# PAPI 占位符可以直接在动作中使用
- 'sendmessage text="你的金币余额: %vault_eco_balance%"'

# 与 CoreLib 占位符混用（CoreLib 先解析，PAPI 后解析）
- 'sendmessage text="%player_name% 的 VIP 等级: %luckperms_rank%"'
```

**解析优先级保证：** 如果你定义了一个与 PAPI 同名的上下文占位符（如同时定义了 `%player_name%`），CoreLib 内置版本会在第 1 层被解析并替换掉，PAPI 在第 3 层不会再看到这个占位符。


