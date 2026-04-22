# EmakiForge 占位符

本页列出 EmakiForge 在锻造流程中注入的所有上下文占位符。这些占位符可以在配方的动作配置中使用。

## 使用范围

这些占位符**仅在锻造流程的动作执行阶段可用**，包括：

- **pre 阶段** - 点击确认后、消耗材料前
- **result 阶段** - 结果物品生成后
- **success 阶段** - 整体流程成功完成后
- **failure 阶段** - 任何步骤失败时
- **quality 阶段** - 品质相关元数据处理时

## 语法格式

Forge 动作中的占位符支持两种写法：

- `%forge_quality%` — 百分号语法（CoreLib 标准格式）
- `{forge_quality}` — 花括号语法

两种写法等价，可以混用。

## 占位符列表

### 配方信息

| 占位符                | 返回值类型 | 说明                             | 示例                            |
| --------------------- | ---------- | -------------------------------- | ------------------------------- |
| `%forge_recipe_id%`   | String     | 当前配方的ID                     | `flame_sword`                   |
| `%forge_recipe_name%` | String     | 当前配方的显示名称（含颜色代码） | `<gold>烈焰之剑锻造配方</gold>` |

### 物品信息

| 占位符                     | 返回值类型 | 说明                                       | 示例                    |
| -------------------------- | ---------- | ------------------------------------------ | ----------------------- |
| `%forge_source_item_name%` | String     | 基础物品的显示名称                         | `Diamond Sword`         |
| `%forge_result_item_name%` | String     | 最终成品物品的显示名称（含品质前缀等修改） | `<gold>烈焰锻剑</gold>` |

### 品质信息

| 占位符                   | 返回值类型 | 说明                         | 示例                   |
| ------------------------ | ---------- | ---------------------------- | ---------------------- |
| `%forge_quality%`        | String     | 本次锻造获得的品质等级名称   | `精良`、`无暇`、`完美` |
| `%forge_multiplier%`     | String     | 品质倍率（格式化后的字符串） | `1.10`、`1.20`         |
| `%forge_multiplier_raw%` | String     | 品质倍率的原始数值           | `1.1`、`1.2`           |

### 错误信息（仅失败阶段可用）

| 占位符                   | 返回值类型 | 说明         | 示例                        |
| ------------------------ | ---------- | ------------ | --------------------------- |
| `%forge_error_key%`      | String     | 错误标识键   | `forge.error.action_failed` |
| `%forge_failure_reason%` | String     | 失败原因描述 | `材料不足`、`权限不足`      |

### 物品展示

| 占位符                              | 返回值类型 | 说明                                |
| ----------------------------------- | ---------- | ----------------------------------- |
| `%forge_show_item%` / `%show_item%` | String     | 成品的Hover事件文本（鼠标悬停显示） |

## 使用示例

### 在配方配置中使用

```yaml
# recipes/flame_sword.yml
action:
  pre:
    - 'sendmessage text="<gray>正在锻造: %forge_recipe_name%</gray>"'

  result:
    - 'sendmessage text="<green>锻造成功! 获得: %forge_result_item_name% (品质: %forge_quality%)</green>"'
    - 'title title="<green>锻造完成</green>" subtitle="%forge_quality%" duration=40'

  success:
    - 'sendmessage text="<aqua>恭喜! 你获得了 <bold>%forge_result_item_name%</bold> (倍率: x%forge_multiplier%)</aqua>"'
    - "playsound sound=minecraft:block.anvil.use"
    - '@if="%forge_quality% == 完美" broadcast text="<gold><player_name> 锻造出了完美品质装备!</gold>"'

  failure:
    - 'sendmessage text="<red>锻造失败: %forge_failure_reason%</red>"'
    - '@if="%forge_error_key% == forge.error.material_insufficient" sendmessage text="<red>材料不足，请检查背包</red>"'
```

### 条件判断示例

```yaml
# 根据品质执行不同动作
action:
  result:
    # 普通品质
    - '@if="%forge_quality% == 平庸" sendmessage text="<gray>获得平庸品质装备</gray>"'

    # 精良及以上
    - '@if="%forge_quality% == 精良" sendmessage text="<yellow>获得精良品质装备!</yellow>"'

    # 稀有品质（有缺/优质）
    - '@if="%forge_quality% == 有缺 || %forge_quality% == 优质" sendmessage text="<gold>获得稀有品质!</gold>"'

    # 高级品质（无暇/完美）
    - '@if="%forge_quality% == 无暇 || %forge_quality% == 完美" '
      - 'broadcast text="<gold><player_name> 锻造出 %forge_quality% 品质的 %forge_result_item_name%!</gold>"'
      - "playsound sound=minecraft:entity.player.levelup volume=2 pitch=1"

    # 根据倍率给予额外奖励
    - '@if="%forge_multiplier_raw% > 1.15 givemoney amount=1000 currency=coins"'
```

### 物品展示示例

```yaml
# 在消息中嵌入成品预览
result:
  action:
    - 'sendmessage text="<green>你的成品:</green>\n%forge_show_item%"'
    - 'sendmessage text="品质: <aqua>%forge_quality%</aqua> | 倍率: <yellow>x%forge_multiplier%</yellow>"'
```

## 注意事项

1. **作用域限制** - 这些占位符只在锻造动作中有效，不能在记分板或聊天格式中使用
2. **错误信息的时效性** - `%forge_error_key%` 和 `%forge_failure_reason%` 仅在失败阶段有值，其他阶段为空字符串
3. **品质信息的时机** - `%forge_quality%` 和 `%forge_multiplier%` 在 result/success/quality 阶段可用，pre 阶段可能为空
4. **与CoreLib占位符的关系** - Forge占位符可以和CoreLib内置占位符（如 `%player_name%`）在同一行混用

## 与 CoreLib 内置占位符的配合使用

在锻造动作中，除了 Forge 专属占位符外，还可以使用 CoreLib 提供的基础占位符：

| 占位符          | 说明                                                     |
| --------------- | -------------------------------------------------------- |
| `%player_name%` | 执行锻造的玩家名称                                       |
| `%phase%`       | 当前执行的阶段名称（pre/result/success/failure/quality） |

完整列表请查看 [EmakiCoreLib 占位符文档](./EmakiCoreLib-Placeholders.md)。
