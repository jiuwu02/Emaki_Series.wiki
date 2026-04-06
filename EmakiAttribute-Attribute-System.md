# EmakiAttribute 属性系统

属性系统是 EmakiAttribute 的核心功能。它让你可以通过 YAML 文件定义各种 RPG 属性，然后通过物品 Lore 赋予给玩家。

## 什么是属性

属性就是影响游戏数值的参数，比如：

- **物理攻击** - 增加近战伤害
- **暴击率** - 触发暴击的概率
- **闪避率** - 完全躲避攻击的概率
- **生命恢复** - 每秒回复的生命值
- **法力值** - 技能消耗的资源上限

每个属性都可以配置在物品上，当玩家装备该物品时自动生效。

## 属性定义文件

所有属性定义都存放在 `attributes/` 目录下，每个属性一个 `.yml` 文件。

### 基本结构

```yaml
id: "physical_attack"           # 属性ID（唯一标识）
display_name: "物理伤害"        # 显示名称
value_kind: FLAT               # 数值类型
target_type: DAMAGE            # 影响领域
default_value: 0.0             # 默认值
min_value: -999999.0          # 最小值
max_value: 999999.0           # 最大值
allow_negative: true           # 允许负数
priority: 100                  # Lore 中显示顺序
lore_format_id: default_flat   # 使用哪种Lore格式
attribute_power: 1.0           # 平衡系数
description: "增加物理伤害"    # 描述文本
```

### 字段说明

| 字段                      | 必填 | 说明                                |
| ------------------------- | ---- | ----------------------------------- |
| `id`                      | ✅    | 属性的唯一标识符，会自动转为小写    |
| `display_name`            | ❌    | 显示名称，支持颜色代码（默认同 id） |
| `value_kind`              | ❌    | 数值类型（见下方说明）              |
| `target_type`             | ❌    | 属性影响的领域                      |
| `default_value`           | ✅    | 新实体/物品的初始值                 |
| `min_value` / `max_value` | ❌    | 数值范围限制                        |
| `allow_negative`          | ❌    | 是否允许负值（默认 false）          |
| `priority`                | ❌    | Lore 显示顺序，数字越小越靠前       |
| `lore_format_id`          | ❌    | 关联的 Lore 格式模板                |
| `attribute_power`         | ❌    | 用于平衡计算的系数（默认 1.0）      |
| `description`             | ❌    | 功能描述                            |

## 数值类型 (value_kind)

不同类型的属性在 Lore 中的显示方式不同：

| 类型       | 显示示例         | 适用场景           |
| ---------- | ---------------- | ------------------ |
| `FLAT`     | 物理攻击: +15    | 固定数值加成       |
| `PERCENT`  | 吸血: +8.5%      | 百分比加成         |
| `CHANCE`   | 闪避率: 12.5%    | 概率相关（0-100%） |
| `REGEN`    | 生命恢复: +2.5/s | 每秒恢复量         |
| `RESOURCE` | 法力值: 500/500  | 资源池容量         |

**实际使用示例：**

FLAT 类型：
```yaml
id: physical_attack
display_name: "物理伤害"
value_kind: FLAT
default_value: 0.0
allow_negative: true
```
物品 Lore 显示：`物理伤害: +15`

CHANCE 类型：
```yaml
id: dodge_chance
display_name: "闪避率"
value_kind: CHANCE
default_value: 0.0
max_value: 100.0
```
物品 Lore 显示：`闪避率: 15.5%`

RESOURCE 类型：
```yaml
id: mana
display_name: "法力值"
value_kind: RESOURCE
default_value: 0.0
max_value: 1000000.0
```
物品 Lore 显示：`法力值: 500`

## Lore 格式模板

Lore 格式决定了属性值在物品描述中的显示样式。

内置格式模板位于 `lore_formats/` 目录：

| 模板文件               | ID               | 适用类型        | 显示格式          |
| ---------------------- | ---------------- | --------------- | ----------------- |
| `default_flat.yml`     | default_flat     | FLAT            | `名称: ±值`       |
| `default_percent.yml`  | default_percent  | PERCENT, CHANCE | `名称: ±值%`      |
| `default_regen.yml`    | default_regen    | REGEN           | `名称: ±值/s`     |
| `default_resource.yml` | default_resource | RESOURCE        | `名称: 当前/最大` |

你可以创建自定义格式模板来改变显示方式。

## 高级功能：自定义解析规则

如果你想让系统能读取其他插件写入的 Lore 格式，可以使用 `lore_patterns` 字段：

```yaml
id: attack_speed
display_name: "攻击速度"
lore_patterns:
  - "{Key}.*?: ?{Value} Hit/s$"
```

这个正则表达式会让系统识别形如 `攻击速度: 2.5 Hit/s` 的 Lore 行。

**语法说明：**
- `{Key}` - 匹配属性显示名称
- `{Value}` - 捕获数值部分
- `$` - 表示行尾

**更多示例：**
```yaml
# 匹配带心形符号的格式
lore_patterns:
  - "❤ {Key}: ?\\+?{Value}$"
```

## 默认属性组

默认属性组定义了新实体或新物品的基础属性值。配置文件在 `profiles/global.yml`。

```yaml
id: global
priority: 0

resources:                    # 资源定义（如生命值、法力值）
  health:
    display_name: "生命值"
    default_max: 20.0         # 初始最大值
    min_max: 1.0              # 允许的最小上限
    max_max: 2048.0           # 允许的最大上限
    sync_to_bukkit: true      # 同步到原版血量
    full_on_init: true        # 初始化时满状态

  mana:
    display_name: "法力值"
    default_max: 100.0
    sync_to_bukkit: false     # 不同步（自定义资源）

attributes:                   # 各属性的默认值
  physical_attack: 0.0
  physical_defense: 0.0
  health_regen: 0.0
  mana_regen: 0.0
  # ... 更多属性
```

**关键字段：**

| 字段                         | 说明                                   |
| ---------------------------- | -------------------------------------- |
| `resources.*.sync_to_bukkit` | 是否同步到原版属性（仅对 health 有效） |
| `resources.*.full_on_init`   | 新实体是否以满状态初始化               |
| `attributes.*`               | 各属性的默认初始值                     |

## 属性平衡配置

`attribute_balance.yml` 文件用于控制属性间的数值平衡关系，包括缩放系数和转换比率等参数。这个文件主要影响伤害计算中的数值处理方式。

一般情况下不需要修改此文件，除非你要调整整体数值平衡。

## 条件绑定（高级）

条件绑定可以让属性只在特定条件下生效。配置文件在 `conditions/default_bind.yml`。

这个功能比较复杂，通常用于特殊场景。如果需要使用，可以参考动作系统的条件表达式语法。

## 实际应用示例

### 创建一个自定义属性

1. 在 `attributes/` 目录新建 `crit_resistance.yml`：

```yaml
id: crit_resistance
display_name: "暴击抗性"
value_kind: PERCENT
target_type: GENERIC
default_value: 0.0
min_value: 0.0
max_value: 80.0
priority: 85
lore_format_id: default_percent
description: "减少受到的暴击伤害"
```

2. 使用 `/emakiattribute reload` 重载配置

3. 给物品添加 Lore：`暴击抗性: 25%`

4. 装备后即可生效（前提是你有对应的伤害处理逻辑）

### 批量修改属性默认值

编辑 `profiles/global.yml`，调整 `attributes` 部分：

```yaml
attributes:
  physical_attack: 5.0       # 所有实体基础+5物理攻击
  physical_defense: 3.0      # 基础+3防御
  health_regen: 1.0          # 每秒回1点血
```

这样新生成的实体会带有这些基础属性值。

## 常见问题

**Q: 修改属性定义后需要重启吗？**

A: 不需要，使用 `/emakiattribute reload` 即可热重载。

**Q: 可以添加多少个属性？**

A: 理论上没有限制，但建议控制在合理范围内（50-100个），以免影响性能。

**Q: 属性ID有什么要求？**

A: 只能包含小写字母、数字和下划线，且必须以字母开头。系统会自动转换为小写。

**Q: 如何让属性显示在其他位置？**

A: 通过 PlaceholderAPI，可以使用 `%emakiattribute_属性ID%` 占位符在记分板、标题栏等位置显示。
