# EmakiAttribute 属性系统

属性系统是 EmakiAttribute 插件的核心模块，提供了一套完整的**可配置属性定义框架**。通过 YAML 文件定义属性，系统自动处理属性的存储、计算、Lore 格式化以及与战斗引擎的集成。

---

## 目录

- [EmakiAttribute 属性系统](#emakiattribute-属性系统)
  - [目录](#目录)
  - [属性定义 (AttributeDefinition)](#属性定义-attributedefinition)
    - [完整字段说明](#完整字段说明)
    - [AttributeValueKind — 值类型枚举](#attributevaluekind--值类型枚举)
    - [AttributeTargetType — 目标类型枚举](#attributetargettype--目标类型枚举)
  - [属性定义文件](#属性定义文件)
    - [YAML 文件结构](#yaml-文件结构)
    - [实际示例：各值类型的属性定义](#实际示例各值类型的属性定义)
      - [FLAT 类型 — 攻击速度 (attack\_speed.yml)](#flat-类型--攻击速度-attack_speedyml)
      - [FLAT 类型（允许负值）— 物理伤害 (physical\_attack.yml)](#flat-类型允许负值-物理伤害-physical_attackyml)
      - [CHANCE 类型 — 闪避率 (dodge\_chance.yml)](#chance-类型--闪避率-dodge_chanceyml)
      - [PERCENT 类型 — 百分比吸血 (lifesteal.yml)](#percent-类型--百分比吸血-lifestealyml)
      - [RESOURCE 类型 — 法力值 (mana.yml)](#resource-类型--法力值-manayml)
  - [Lore 格式化系统](#lore-格式化系统)
    - [内置格式模板](#内置格式模板)
    - [lore\_patterns 高级用法](#lore_patterns-高级用法)
  - [默认属性组 (Profile)](#默认属性组-profile)
    - [全局默认组 (global.yml)](#全局默认组-globalyml)
  - [属性平衡配置](#属性平衡配置)
    - [attribute\_balance.yml](#attribute_balanceyml)
  - [条件绑定](#条件绑定)
    - [默认绑定 (conditions/default\_bind.yml)](#默认绑定-conditionsdefault_bindyml)

---

## 属性定义 (AttributeDefinition)

每个属性文件最终都会整理成一条统一的属性定义，配置含义如下：


### 完整字段说明

| 字段               | 类型           | 必填 | 默认值    | 说明                                               |
| ------------------ | -------------- | ---- | --------- | -------------------------------------------------- |
| `id`               | String         | ✅    | —         | 唯一标识符，自动规范化为小写+下划线                |
| `display_name`     | String         | ❌    | 同 `id`   | 人可读显示名称（支持 MiniMessage）                 |
| `value_kind`       | Enum           | ❌    | `FLAT`    | 数值语义类型（见下方枚举）                         |
| `target_type`      | Enum           | ❌    | `GENERIC` | 属性的目标应用域（见下方枚举）                     |
| `target_id`        | String         | ❌    | `""`      | 具体目标标识（如 Vanilla 属性名）                  |
| `mmoitems_stat_id` | String         | ❌    | `""`      | MMOItems 统计 ID（兼容性）                         |
| `default_value`    | double         | ✅    | —         | 新实体/物品的初始值                                |
| `min_value`        | Double         | ❌    | null      | 最小值约束（clamp 下界）                           |
| `max_value`        | Double         | ❌    | null      | 最大值约束（clamp 上界）                           |
| `allow_negative`   | boolean        | ❌    | `false`   | 是否允许负数值                                     |
| `priority`         | int            | ❌    | `0`       | Lore 中属性的排列顺序（数字越小越靠前）            |
| `lore_format_id`   | String         | ❌    | `""`      | 关联的 Lore 格式模板 ID                            |
| `lore_patterns`    | List\<String\> | ❌    | `[]`      | 自定义正则表达式模式（用于从已有 Lore 解析属性值） |
| `description`      | String         | ❌    | `""`      | 属性的功能描述文本                                 |
| `attribute_power`  | double         | ❌    | `1.0`     | 属性威力系数（用于平衡计算）                       |

### AttributeValueKind — 值类型枚举

``AttributeValueKind`` 决定属性值的**语义含义**和 **Lore 显示方式**：

| 枚举值     | 含义                         | Lore 显示风格       | 典型属性                         |
| ---------- | ---------------------------- | ------------------- | -------------------------------- |
| `FLAT`     | 固定数值（绝对值）           | `攻击力: +15`       | physical_attack, health_regen    |
| `PERCENT`  | 百分比（乘法加成）           | `暴击伤害: +25%`    | lifesteal, skill_damage_bonus    |
| `CHANCE`   | 概率（0~100%）               | `闪避率: 12.5%`     | dodge_chance, physical_crit_rate |
| `REGEN`    | 每秒恢复量                   | `生命恢复: +2.5/s`  | health_regen, mana_regen         |
| `RESOURCE` | 资源池容量                   | `法力值: 500/500`   | mana, max_health                 |
| `SKILL`    | 技能相关数值                 | `技能冷却缩减: 10%` | skill_cdr, skill_damage_bonus    |
| `DERIVED`  | 派生值（由其他属性计算得出） | 由公式动态生成      | derived attributes               |

**辅助判断方法（AttributeDefinition 内置）：**


**clamp 方法：**


### AttributeTargetType — 目标类型枚举

``AttributeTargetType`` 决定属性影响的游戏领域：

| 枚举值     | 含义     | target_id 示例            | 典型属性                      |
| ---------- | -------- | ------------------------- | ----------------------------- |
| `DAMAGE`   | 伤害计算 | `"physical"`, `"spell"`   | physical_attack, spell_attack |
| `RESOURCE` | 资源管理 | `"mana"`, `"health"`      | mana, max_health              |
| `SKILL`    | 技能系统 | `"cdr"`, `"damage_bonus"` | skill_cdr, skill_crit_rate    |
| `GENERIC`  | 通用属性 | `"dodge"`, `"lifesteal"`  | dodge_chance, lifesteal       |
| `VANILLA`  | 原生映射 | `"generic.attack_damage"` | 映射到 Bukkit Attribute       |

---

## 属性定义文件

所有属性定义存放在 `EmakiAttribute/src/main/resources/attributes/` 目录下，每个属性一个 `.yml` 文件。

### YAML 文件结构

```yaml
id: "属性唯一标识"
display_name: "显示名称"
value_kind: FLAT               # 值类型（见上方枚举）
target_type: GENERIC            # 目标类型（见上方枚举）
target_id: "目标标识"
default_value: 0.0             # 默认值
min_value: 0.0                 # 最小值（可选）
max_value: 999999.0            # 最大值（可选）
allow_negative: false          # 是否允许负数
priority: 35                   # Lore 排序优先级
lore_format_id: default_flat   # Lore 格式模板 ID
lore_patterns:                  # 自定义解析正则（高级用法）
  - "{Key}.*?: ?{Value} Hit/s$"
attribute_power: 1.0            # 属性威力系数
description: "功能描述文本"
```

### 实际示例：各值类型的属性定义

#### FLAT 类型 — 攻击速度 (attack_speed.yml)

```yaml
id: attack_speed
display_name: "攻击速度"
value_kind: FLAT
target_type: GENERIC
target_id: attack_speed
default_value: 0.0
min_value: 0.0
max_value: 999999.0
allow_negative: false
priority: 35
lore_format_id: default_flat
lore_patterns:
  - "{Key}.*?: ?{Value} Hit/s$"
attribute_power: 1.0
description: "Adds attack rate in hits per second; cooldown is the inverse."
```

**Lore 输出示例：** `攻击速度: +2.5 Hit/s`

#### FLAT 类型（允许负值）— 物理伤害 (physical_attack.yml)

```yaml
id: physical_attack
display_name: "物理伤害"
value_kind: FLAT
target_type: DAMAGE
target_id: physical
default_value: 0.0
min_value: -999999.0
max_value: 999999.0
allow_negative: true        # ← 允许负值（减益效果）
priority: 100
lore_format_id: default_flat
attribute_power: 1.0
description: "Adds flat physical damage."
```

#### CHANCE 类型 — 闪避率 (dodge_chance.yml)

```yaml
id: dodge_chance
display_name: "闪避率"
value_kind: CHANCE
target_type: GENERIC
target_id: dodge
default_value: 0.0
min_value: 0.0
max_value: 100.0         # ← 概率类通常限制在 0~100
allow_negative: false
priority: 77
lore_format_id: default_percent
attribute_power: 1.0
description: "Dodge chance used by combat logic."
```

**Lore 输出示例：** `闪避率: 15.5%`

#### PERCENT 类型 — 百分比吸血 (lifesteal.yml)

```yaml
id: lifesteal
display_name: "百分比吸血"
value_kind: PERCENT
target_type: GENERIC
target_id: lifesteal
default_value: 0.0
min_value: -100.0
max_value: 10000.0      # ← 允许超 100%（如某些特殊效果）
allow_negative: true
priority: 60
lore_format_id: default_percent
attribute_power: 1.0
description: "Heals a percentage of dealt damage."
```

**Lore 输出示例：** `百分比吸血: +8.5%`

#### RESOURCE 类型 — 法力值 (mana.yml)

```yaml
id: mana
display_name: "法力值"
value_kind: RESOURCE
target_type: RESOURCE
target_id: mana
default_value: 0.0
min_value: 0.0
max_value: 1000000.0
allow_negative: false
priority: 100
lore_format_id: default_resource
attribute_power: 1.0
description: "Adds maximum mana."
```

**Lore 输出示例：** `法力值: 500`

---

## Lore 格式化系统

属性值通过 ``LoreFormatDefinition`` 和 ``LoreParser`` 转换为玩家可见的文本。

### 内置格式模板

位于 `lore_formats/` 目录：

| 格式文件               | lore_format_id     | 适用 value_kind            | 输出格式                         |
| ---------------------- | ------------------ | -------------------------- | -------------------------------- |
| `default_flat.yml`     | `default_flat`     | `FLAT`, `SKILL`, `DERIVED` | `{displayName}: ±{value}`        |
| `default_percent.yml`  | `default_percent`  | `PERCENT`, `CHANCE`        | `{displayName}: ±{value}%`       |
| `default_regen.yml`    | `default_regen`    | `REGEN`                    | `{displayName}: ±{value}/s`      |
| `default_resource.yml` | `default_resource` | `RESOURCE`                 | `{displayName}: {current}/{max}` |

### lore_patterns 高级用法

`lore_patterns` 字段允许定义自定义正则表达式模式，用于从**已有的 Lore 行中反向解析**属性值（例如读取其他插件写入的 Lore）。

**语法规则：**
- `{Key}` — 匹配属性显示名称
- `{Value}` — 捕获数值部分
- `$` — 行尾锚点

```yaml
# 示例：匹配形如 "Attack Speed: 2.5 Hit/s" 的 Lore 行
lore_patterns:
  - "{Key}.*?: ?{Value} Hit/s$"

# 示例：匹配形如 "❤ 生命值: +100" 的 Lore 行  
lore_patterns:
  - "❤ {Key}: ?\\+?{Value}$"
```

---

## 默认属性组 (Profile)

``DefaultProfileRegistry`` 管理新实体/物品的默认属性值。

### 全局默认组 (global.yml)

```yaml
# EmakiAttribute/src/main/resources/profiles/global.yml
id: global
priority: 0

resources:
  health:
    display_name: "生命值"
    default_max: 20.0
    min_max: 1.0
    max_max: 2048.0
    sync_to_bukkit: true       # 同步到 Bukkit 原生血量
    full_on_init: true         # 初始化时满状态

  mana:
    display_name: "法力值"
    default_max: 100.0
    min_max: 0.0
    max_max: 99999.0
    sync_to_bukkit: false      # 法力值是自定义的，不同步到 Bukkit
    full_on_init: true

attributes:
  physical_attack: 0.0
  physical_defense: 0.0
  physical_damage_bonus: 0.0
  physical_crit_rate: 0.0
  physical_crit_damage: 0.0
  projectile_attack: 0.0
  projectile_damage_bonus: 0.0
  projectile_crit_rate: 0.0
  projectile_crit_damage: 0.0
  projectile_defense: 0.0
  spell_attack: 0.0
  spell_damage_bonus: 0.0
  spell_crit_rate: 0.0
  spell_crit_damage: 0.0
  spell_defense: 0.0
  health_regen: 0.0
  mana_regen: 0.0
  skill_damage_bonus: 0.0
  skill_crit_rate: 0.0
  skill_crit_damage: 0.0
  skill_cdr: 0.0
```

**字段说明：**

| 字段                         | 说明                                         |
| ---------------------------- | -------------------------------------------- |
| `resources.*.display_name`   | 资源的显示名称                               |
| `resources.*.default_max`    | 新实体的默认最大值                           |
| `resources.*.min_max`        | 允许的最小最大值                             |
| `resources.*.max_max`        | 允许的最大最大值上限                         |
| `resources.*.sync_to_bukkit` | 是否同步到 Bukkit 原生属性（仅 health 有效） |
| `resources.*.full_on_init`   | 初始化时是否设为满值                         |
| `attributes.*`               | 各属性的默认值                               |

---

## 属性平衡配置

``AttributeBalanceRegistry`` 管理属性间的平衡关系。

### attribute_balance.yml

此文件控制属性值的**缩放系数、转换比率**等平衡参数，确保不同来源的属性加成在合理的数值范围内运作。

---

## 条件绑定

条件绑定系统允许将属性与特定条件关联——只有满足条件时属性才生效。

### 默认绑定 (conditions/default_bind.yml)

```yaml
# 示例：某些属性仅在持有特定物品时生效
# 或者在特定生物群系/世界中有不同的倍率
```

条件绑定使用 ``ConditionEvaluator`` 进行求值，支持与动作系统相同的条件表达式语法。



