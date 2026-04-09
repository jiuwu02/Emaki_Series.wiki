# EmakiAttribute 属性系统

属性系统是 EmakiAttribute 的核心功能。它让你可以通过 YAML 文件定义各种 RPG 属性，然后通过物品 Lore 赋予给玩家。

## 什么是属性

属性就是影响游戏数值的参数，比如：

- **物理伤害** - 增加近战伤害
- **暴击率** - 触发暴击的概率
- **闪避率** - 完全躲避攻击的概率
- **生命恢复** - 每秒回复的生命值
- **法力值** - 技能消耗的资源上限

每个属性都可以配置在物品上，当玩家装备该物品时自动生效。

## 属性定义文件

所有属性定义都存放在 `attributes/` 目录下，每个属性一个 `.yml` 文件。

### 基本结构

```yaml
id: "physical_attack"
display_name: "物理伤害"
value_kind: FLAT
target_type: DAMAGE
target_id: physical
default_value: 0.0
min_value: -999999.0
max_value: 999999.0
allow_negative: true
priority: 100
lore_format_id: default_flat
attribute_power: 1.0
description: "Adds flat physical damage."
```

### 字段说明

| 字段                      | 必填 | 说明                                |
| ------------------------- | ---- | ----------------------------------- |
| `id`                      | ✅    | 属性的唯一标识符，会自动转为小写    |
| `display_name`            | ❌    | 显示名称，支持颜色代码（默认同 id） |
| `value_kind`              | ❌    | 数值类型（见下方说明）              |
| `target_type`             | ❌    | 属性影响的领域                      |
| `target_id`               | ❌    | 目标子领域标识                      |
| `default_value`           | ✅    | 新实体/物品的初始值                 |
| `min_value` / `max_value` | ❌    | 数值范围限制                        |
| `allow_negative`          | ❌    | 是否允许负值（默认 false）          |
| `priority`                | ❌    | Lore 显示顺序，数字越小越靠前       |
| `lore_format_id`          | ❌    | 关联的 Lore 格式模板                |
| `attribute_power`         | ❌    | 用于平衡计算的系数（默认 1.0）      |
| `lore_patterns`           | ❌    | 自定义 Lore 解析正则                |
| `description`             | ❌    | 功能描述                            |

## 数值类型 (value_kind)

不同类型的属性在 Lore 中的显示方式不同：

| 类型       | 显示示例         | 适用场景           |
| ---------- | ---------------- | ------------------ |
| `FLAT`     | 物理伤害: +15    | 固定数值加成       |
| `PERCENT`  | 吸血: +8.5%      | 百分比加成         |
| `CHANCE`   | 闪避率: 12.5%    | 概率相关（0-100%） |
| `REGEN`    | 生命恢复: +2.5/s | 每秒恢复量         |
| `RESOURCE` | 法力值: 500/500  | 资源池容量         |

## 目标领域 (target_type)

| target_type | 说明           | 典型 target_id                         |
| ----------- | -------------- | -------------------------------------- |
| `DAMAGE`    | 伤害相关       | `physical`/`spell`/`projectile`/`real` |
| `RESOURCE`  | 资源池         | `health`/`mana`                        |
| `GENERIC`   | 通用           | `lifesteal`/`dodge`/`speed` 等         |
| `VANILLA`   | 映射到原版属性 | `max_health`/`attack_speed`/`scale` 等 |

## 内置属性一览（共 42 个）

### 物理伤害系

| 属性 ID                               | 显示名       | 数值类型 | 说明                   |
| ------------------------------------- | ------------ | -------- | ---------------------- |
| `physical_attack`                     | 物理伤害     | FLAT     | 基础物理伤害           |
| `physical_damage_bonus`               | 物理伤害加成 | PERCENT  | 物理伤害百分比加成     |
| `physical_crit_rate`                  | 暴击率       | CHANCE   | 物理暴击概率           |
| `physical_crit_damage`                | 暴击伤害     | PERCENT  | 物理暴击伤害倍率       |
| `physical_defense`                    | 物理防御     | FLAT     | 物理减伤               |
| `physical_armor_penetration`          | 物理护甲穿透 | PERCENT  | 无视物理防御比例       |
| `physical_crit_evasion`               | 物理暴击闪避 | CHANCE   | 降低被物理暴击概率     |
| `physical_crit_multiplier_resistance` | 物理暴伤抗性 | PERCENT  | 降低受到的物理暴击倍率 |

### 法术伤害系

| 属性 ID                            | 显示名       | 数值类型 | 说明                   |
| ---------------------------------- | ------------ | -------- | ---------------------- |
| `spell_attack`                     | 法术伤害     | FLAT     | 基础法术伤害           |
| `spell_damage_bonus`               | 法术伤害加成 | PERCENT  | 法术伤害百分比加成     |
| `spell_crit_rate`                  | 法术暴击率   | CHANCE   | 法术暴击概率           |
| `spell_crit_damage`                | 法术暴击伤害 | PERCENT  | 法术暴击伤害倍率       |
| `spell_defense`                    | 法术防御     | FLAT     | 法术减伤               |
| `magic_penetration`                | 法术穿透     | PERCENT  | 无视法术防御比例       |
| `magic_crit_evasion`               | 法术暴击闪避 | CHANCE   | 降低被法术暴击概率     |
| `magic_crit_multiplier_resistance` | 法术暴伤抗性 | PERCENT  | 降低受到的法术暴击倍率 |

### 投射物伤害系

| 属性 ID                                 | 显示名         | 数值类型 | 说明                     |
| --------------------------------------- | -------------- | -------- | ------------------------ |
| `projectile_attack`                     | 投射物伤害     | FLAT     | 基础投射物伤害           |
| `projectile_damage_bonus`               | 投射物伤害加成 | PERCENT  | 投射物伤害百分比加成     |
| `projectile_crit_rate`                  | 投射物暴击率   | CHANCE   | 投射物暴击概率           |
| `projectile_crit_damage`                | 投射物暴击伤害 | PERCENT  | 投射物暴击伤害倍率       |
| `projectile_defense`                    | 投射物防御     | FLAT     | 投射物减伤               |
| `projectile_penetration`                | 投射物穿透     | PERCENT  | 无视投射物防御比例       |
| `projectile_crit_evasion`               | 投射物暴击闪避 | CHANCE   | 降低被投射物暴击概率     |
| `projectile_crit_multiplier_resistance` | 投射物暴伤抗性 | PERCENT  | 降低受到的投射物暴击倍率 |

### 真实伤害

| 属性 ID       | 显示名   | 数值类型 | 说明                   |
| ------------- | -------- | -------- | ---------------------- |
| `real_damage` | 真实伤害 | FLAT     | 绕过常规减伤的真实伤害 |

### 生存与恢复系

| 属性 ID        | 显示名   | 数值类型 | 说明             |
| -------------- | -------- | -------- | ---------------- |
| `health`       | 生命值   | RESOURCE | 最大生命值       |
| `health_regen` | 生命恢复 | REGEN    | 每秒生命恢复     |
| `mana`         | 法力值   | RESOURCE | 最大法力值       |
| `mana_regen`   | 法力恢复 | REGEN    | 每秒法力恢复     |
| `dodge_chance` | 闪避率   | CHANCE   | 完全闪避攻击概率 |

### 吸血系

| 属性 ID                | 显示名     | 数值类型 | 说明             |
| ---------------------- | ---------- | -------- | ---------------- |
| `lifesteal`            | 百分比吸血 | PERCENT  | 按伤害百分比回血 |
| `percentage_lifesteal` | 固定吸血   | FLAT     | 固定数值回血     |
| `lifesteal_resistance` | 吸血抗性   | PERCENT  | 降低被吸血效果   |

### 通用系

| 属性 ID           | 显示名   | 数值类型 | 说明              |
| ----------------- | -------- | -------- | ----------------- |
| `attack_speed`    | 攻击速度 | FLAT     | 每秒攻击次数      |
| `movement_speed`  | 移动速度 | FLAT     | 移动速度（格/秒） |
| `speed`           | 移速加成 | PERCENT  | 移动速度百分比    |
| `attribute_power` | 战斗力   | FLAT     | 综合战力评估      |

### 原版映射系

| 属性 ID                    | 显示名       | 数值类型 | 映射目标                        |
| -------------------------- | ------------ | -------- | ------------------------------- |
| `max_health_vanilla`       | 原版生命上限 | FLAT     | Bukkit MAX_HEALTH               |
| `attack_speed_vanilla`     | 原版攻击速度 | FLAT     | Bukkit ATTACK_SPEED             |
| `entity_scale`             | 实体体型     | PERCENT  | Bukkit SCALE                    |
| `block_interaction_range`  | 方块交互距离 | FLAT     | Bukkit BLOCK_INTERACTION_RANGE  |
| `entity_interaction_range` | 实体交互范围 | FLAT     | Bukkit ENTITY_INTERACTION_RANGE |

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

## 默认属性组

默认属性组定义了新实体或新物品的基础属性值。配置文件在 `profiles/global.yml`。

```yaml
id: global
priority: 0

resources:
  health:
    display_name: "生命值"
    default_max: 20.0
    min_max: 1.0
    max_max: 2048.0
    sync_to_bukkit: true
    full_on_init: true

  mana:
    display_name: "法力值"
    default_max: 100.0
    sync_to_bukkit: false

attributes:
  physical_attack: 0.0
  physical_defense: 0.0
  health_regen: 0.0
  mana_regen: 0.0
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

## 实际应用示例

### 创建一个自定义属性

1. 在 `attributes/` 目录新建 `my_attribute.yml`：

```yaml
id: my_attribute
display_name: "自定义属性"
value_kind: PERCENT
target_type: GENERIC
target_id: custom
default_value: 0.0
min_value: 0.0
max_value: 80.0
priority: 85
lore_format_id: default_percent
description: "自定义属性描述"
```

2. 使用 `/emakiattribute reload` 重载配置

3. 给物品添加 Lore：`自定义属性: 25%`

4. 装备后即可生效（前提是你有对应的伤害处理逻辑）

### 批量修改属性默认值

编辑 `profiles/global.yml`，调整 `attributes` 部分：

```yaml
attributes:
  physical_attack: 5.0
  physical_defense: 3.0
  health_regen: 1.0
```

## 常见问题

**Q: 修改属性定义后需要重启吗？**

A: 不需要，使用 `/emakiattribute reload` 即可热重载。

**Q: 可以添加多少个属性？**

A: 理论上没有限制，但建议控制在合理范围内（50-100个），以免影响性能。

**Q: 属性ID有什么要求？**

A: 只能包含小写字母、数字和下划线，且必须以字母开头。系统会自动转换为小写。

**Q: 如何让属性显示在其他位置？**

A: 通过 PlaceholderAPI，可以使用 `%emakiattribute_属性ID%` 占位符在记分板、标题栏等位置显示。
