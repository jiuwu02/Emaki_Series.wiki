# EmakiCoreLib 占位符

本页列出 EmakiCoreLib 动作系统中内置的上下文占位符。这些占位符可以在所有使用动作系统的场景中使用。

## 使用范围

这些占位符在以下场景中可用：

- **EmakiForge** - 锻造流程的所有动作阶段
- **EmakiAttribute** - 伤害引擎的动作反馈
- **任何使用 CoreLib 动作系统的自定义插件**

## 玩家信息占位符

| 占位符          | 返回值类型 | 说明                         | 示例                                   |
| --------------- | ---------- | ---------------------------- | -------------------------------------- |
| `%player_name%` | String     | 执行动作的玩家名称（显示名） | `Steve`                                |
| `%player_uuid%` | String     | 玩家的唯一标识符（UUID）     | `550e8400-e29b-41d4-a716-446655440000` |

## 位置信息占位符

| 占位符           | 返回值类型 | 说明                   | 示例                    |
| ---------------- | ---------- | ---------------------- | ----------------------- |
| `%player_world%` | String     | 玩家当前所在的世界名称 | `world`、`world_nether` |
| `%player_x%`     | String     | 玩家当前的 X 坐标      | `123.45`                |
| `%player_y%`     | String     | 玩家当前的 Y 坐标      | `64.0`                  |
| `%player_z%`     | String     | 玩家当前的 Z 坐标      | `-789.12`               |

**坐标说明：**
- 返回值为字符串格式，保留原始精度
- 坐标基于玩家执行动作时的位置，而非目标位置

## 阶段信息占位符

| 占位符    | 返回值类型 | 说明               | 示例                                  |
| --------- | ---------- | ------------------ | ------------------------------------- |
| `%phase%` | String     | 当前执行的阶段名称 | `pre`、`result`、`success`、`failure` |

**典型阶段名称：**
- 在 Forge 中：`pre` / `result` / `success` / `failure` / `quality`
- 在 Attribute 中：根据伤害计算的不同时机
- 自定义插件可以定义自己的阶段名称

## 使用示例

### 基础用法

```yaml
# 发送包含玩家信息的消息
action:
  - 'sendmessage text="玩家: %player_name% 正在执行操作..."'
  - 'sendmessage text="位置: [%player_world%] %player_x%, %player_y%, %player_z%"'
```

### 条件判断

```yaml
# 根据世界限制某些动作
action:
  - '@if="%player_world% == world_pvp" sendmessage text="<red>PvP世界中禁止此操作</red>"'

# 根据坐标范围触发事件
action:
  - '@if="%player_x% > 1000 && player_x < 2000 sendmessage text="<yellow>你已进入危险区域!</yellow>"'
```

### 日志记录

```yaml
# 记录操作日志
action:
  - 'log message="[LOG] %player_name% (%player_uuid%) 在 %player_world%(%player_x%,%player_y%,%player_z%) 执行了 %phase% 阶段"'
```

## 与模块专属占位符的关系

CoreLib 的内置占位符是**基础层**，各模块的专属占位符在此基础上扩展：

### EmakiAttribute 场景

可同时使用：
- CoreLib 占位符：`%player_name%`、`%phase%`
- Attribute 占位符：`%emakiattribute_physical_attack%`

### EmakiForge 场景

可同时使用：
- CoreLib 占位符：`%player_name%`、`%phase%`、`%player_world%`
- Forge 占位符：`%forge_recipe_id%`、`%forge_quality%`

### 混合示例

```yaml
# Forge 配方中的复杂动作
action:
  success:
    - 'sendmessage text="<green>%player_name%</green> 在 <yellow>%player_world%</yellow> 成功锻造了 <aqua>%forge_result_item_name%</aqua>"'
    - 'log message="[FORGE] %player_uuid% 完成配方: %forge_recipe_id% (品质: %forge_quality%)"'
```

## 注意事项

1. **通用性** - 这些占位符不依赖任何特定模块，只要有动作系统的地方就能用
2. **实时性** - 每次执行动作时都会重新解析，获取最新值
3. **安全性** - UUID 和坐标等敏感信息只在动作上下文中可用，不会暴露给其他玩家
4. **性能** - 这些占位符的解析非常轻量，不会造成明显性能开销

## 与 PlaceholderAPI 的关系

**重要区别：**

| 类型                        | 用途                         | 示例                     |
| --------------------------- | ---------------------------- | ------------------------ |
| CoreLib 内置占位符          | 仅在动作配置中可用           | `%player_name%`          |
| PAPI 占位符（如 Attribute） | 可在任何支持 PAPI 的地方使用 | `%emakiattribute_power%` |

CoreLib 的内置占位符是**动作系统的内部变量**，不是通过 PlaceholderAPI 注册的全局占位符。它们只能在 YAML 动作配置中使用。

如果需要在记分板、聊天格式等全局场景中显示信息，应该使用各模块通过 PlaceholderAPI 注册的占位符。

## 扩展机制

如果你开发了自己的模块并使用 CoreLib 的动作系统，可以通过 `ActionContext` 注入自定义占位符：

```java
Map<String, String> placeholders = new LinkedHashMap<>();
placeholders.put("my_custom_value", "some data");

ActionContext context = new ActionContext(plugin, player, phase, false, placeholders, attributes);
```

这样在你的动作配置中就可以使用 `%my_custom_value%` 了。
