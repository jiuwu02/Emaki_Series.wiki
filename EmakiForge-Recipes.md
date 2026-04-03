# EmakiForge Recipes

本页只讲配方结构、配方匹配和配方层的输入规则。

## 配方解决什么问题

配方定义的不是“点一下生成一个物品”，而是：

- 需要什么图纸
- 需要什么必需材料
- 可以带哪些可选材料
- 容量和条件是否满足
- 成品的底材、元数据和动作如何定义

## 当前配方结构

| 字段 | 说明 |
| --- | --- |
| `id` / `display_name` | 配方标识和显示名 |
| `target_item` | 目标底材与锻造容量 |
| `blueprint_requirements` | 图纸要求 |
| `required_materials` | 必需材料 |
| `optional_materials` | 可选材料规则 |
| `condition_type` / `conditions` | 条件判断 |
| `quality` | 配方级品质规则 |
| `gui` | 使用哪个模板以及槽位映射 |
| `result` | 输出物品与元数据动作 |
| `action` | 配方阶段动作 |
| `permission` | 配方权限 |

## `target_item` 的作用

它决定了两件事：

- 锻造目标底材是什么
- 这次锻造的容量上限是多少

如果配方已经能明确确定底材来源，那么玩家未必需要手动再放一个目标物品。

## 图纸要求

当前图纸要求支持：

- 多个蓝图选项
- `any_of` 或 `all_of` 这类匹配模式
- 按 `id` 或 `tag` 选择图纸

这让同一个配方既可以接受专属图纸，也可以接受通用图纸。

## 必需材料与可选材料

### 必需材料

必须全部满足，否则配方无法执行。

### 可选材料

主要用于：

- 增加锻造容量消耗
- 提供属性贡献
- 修改成品名称或 Lore
- 干预品质结果

## 条件判断

配方条件由统一条件计算器处理，当前支持：

- `all_of`
- `any_of`
- 指定最少通过数
- PlaceholderAPI 文本替换

## `result` 段

当前最推荐的写法是用 `meta_actions` 定义名称和 Lore 修改规则，把这些修改交给装配系统统一处理。

示例：

```yaml
result:
  meta_actions:
    name_modifications:
      - action: "replace"
        value: "<gold>烈焰锻剑</gold>"
```

## `action` 段

当前支持的阶段包括：

- `pre`
- `success`
- `failure`

它们都走 CoreLib 动作系统执行。

## 当前示例配方的特点

`flame_sword` 示例展示了：

- 原版底材
- 图纸二选一
- 必需材料 + 可选材料
- 配方级保底
- `meta_actions`
- 动作系统联动

## 阅读建议

- 材料效果如何写： [EmakiForge Materials and Blueprints](EmakiForge-Materials-and-Blueprints)
- 品质如何影响结果： [EmakiForge Quality System](EmakiForge-Quality-System)
