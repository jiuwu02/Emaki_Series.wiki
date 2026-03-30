# 材料系统

本文档介绍锻造材料的配置与使用。

## 材料文件位置

材料定义文件位于 `plugins/EmakiForge/materials/` 目录下。

```
materials/
├── iron_essence.yml
├── flame_crystal.yml
└── ...
```

## 材料结构

### 完整示例

```yaml
id: "iron_essence"
display_name: "<white>铁精粹</white>"
description:
  - "<gray>蕴含铁之精华的材料"
  - "<gray>可用于强化武器的基础材料"

item: "ni-material_iron_essence"

capacity_cost:
  type: "constant"
  value: 5

priority:
  type: "constant"
  value: 10

effects:
  - type: "stat_contribution"
    stats:
      physical_damage:
        type: "constant"
        value: 5
      max_health:
        type: "constant"
        value: 2

  - type: "lore_action"
    action:
      - action: "insert_below"
        target_pattern: "锻造属性:"
        content:
          - "<gray>物理攻击: <red>+{physical_damage}"
          - "<gray>生命值: <green>+{max_health}"
```

## 配置项详解

### 基础配置

#### id

| 属性 | 值               |
| ---- | ---------------- |
| 类型 | String           |
| 必需 | 是               |
| 说明 | 材料的唯一标识符 |

---

#### display_name

| 属性 | 值             |
| ---- | -------------- |
| 类型 | String         |
| 必需 | 是             |
| 说明 | 材料的显示名称 |

支持 MiniMessage 富文本格式。

---

#### description

| 属性 | 值             |
| ---- | -------------- |
| 类型 | List           |
| 必需 | 否             |
| 说明 | 材料的描述文本 |

---

#### item

| 属性 | 值           |
| ---- | ------------ |
| 类型 | String       |
| 必需 | 是           |
| 说明 | 材料物品来源 |

支持多种物品来源：
- `minecraft:diamond` - 原版物品
- `mmoitems:MATERIAL_IRON` - MMOItems
- `ni:iron_essence` - NeigeItems
- `craftengine:custom_item` - CraftEngine

### 容量消耗配置 (capacity_cost)

定义材料消耗的锻造容量。

```yaml
capacity_cost:
  type: "constant"
  value: 5
```

**类型**：

| 类型         | 说明   | 格式                          |
| ------------ | ------ | ----------------------------- |
| `constant`   | 固定值 | `value: 5`                    |
| `range`      | 范围值 | `min: 3, max: 7`              |
| `expression` | 表达式 | `expression: "{quality} * 2"` |

### 优先级配置 (priority)

定义材料效果的应用顺序。

```yaml
priority:
  type: "constant"
  value: 10
```

数值越大，效果越后应用（可以覆盖前面的效果）。

### 效果配置 (effects)

材料可以提供多种效果。

#### stat_contribution（属性贡献）

为成品提供属性加成。

```yaml
- type: "stat_contribution"
  stats:
    physical_damage:
      type: "constant"
      value: 5
    physical_crit_rate:
      type: "range"
      min: 1
      max: 5
    max_health:
      type: "expression"
      expression: "{player_level} * 0.5"
```

**值类型**：

| 类型         | 说明       |
| ------------ | ---------- |
| `constant`   | 固定值     |
| `range`      | 随机范围   |
| `expression` | 表达式计算 |

#### lore_action（Lore效果）

在成品Lore中添加描述。

```yaml
- type: "lore_action"
  action:
    - action: "insert_below"
      target_pattern: "锻造属性:"
      content:
        - "<gray>物理攻击: <red>+{physical_damage}"
```

**动作类型**：

| 动作           | 说明             |
| -------------- | ---------------- |
| `insert_below` | 在匹配行下方插入 |
| `insert_above` | 在匹配行上方插入 |
| `replace`      | 替换匹配行       |
| `append`       | 追加到末尾       |
| `prepend`      | 插入到开头       |

## 材料类型示例

### 基础材料

```yaml
id: "iron_essence"
display_name: "<white>铁精粹</white>"
item: "ni-material_iron_essence"

capacity_cost:
  type: "constant"
  value: 5

priority:
  type: "constant"
  value: 10

effects:
  - type: "stat_contribution"
    stats:
      physical_damage:
        type: "constant"
        value: 5
```

### 高级材料

```yaml
id: "dragon_scale"
display_name: "<purple>龙鳞</purple>"
description:
  - "<gold>传说中的龙鳞"
  - "<gray>蕴含强大的力量"

item: "ni-material_dragon_scale"

capacity_cost:
  type: "constant"
  value: 20

priority:
  type: "constant"
  value: 50

effects:
  - type: "stat_contribution"
    stats:
      physical_damage:
        type: "range"
        min: 20
        max: 50
      physical_crit_rate:
        type: "constant"
        value: 10
      physical_crit_damage:
        type: "constant"
        value: 50

  - type: "lore_action"
    action:
      - action: "insert_below"
        target_pattern: "锻造属性:"
        content:
          - "<purple>龙之祝福"
          - "<gray>物理攻击: <red>+{physical_damage}"
          - "<gray>暴击率: <yellow>+{physical_crit_rate}%"
```

### 特殊效果材料

```yaml
id: "cursed_stone"
display_name: "<dark_red>诅咒之石</dark_red>"
description:
  - "<red>蕴含诅咒力量的石头"
  - "<dark_red>使用需谨慎..."

item: "ni-material_cursed_stone"

capacity_cost:
  type: "constant"
  value: 15

priority:
  type: "constant"
  value: 100

effects:
  - type: "stat_contribution"
    stats:
      physical_damage:
        type: "constant"
        value: 100
      max_health:
        type: "constant"
        value: -50

  - type: "lore_action"
    action:
      - action: "insert_below"
        target_pattern: "锻造属性:"
        content:
          - "<dark_red>诅咒效果"
          - "<gray>物理攻击: <red>+100"
          - "<gray>生命值: <dark_red>-50"
```

## 创建自定义材料

### 步骤1：创建文件

在 `materials/` 目录下创建新的YAML文件。

### 步骤2：定义基础信息

```yaml
id: "custom_material"
display_name: "<aqua>自定义材料</aqua>"
description:
  - "<gray>这是一个自定义材料"
item: "ni-custom_material"
```

### 步骤3：配置容量和优先级

```yaml
capacity_cost:
  type: "constant"
  value: 10

priority:
  type: "constant"
  value: 20
```

### 步骤4：配置效果

```yaml
effects:
  - type: "stat_contribution"
    stats:
      physical_damage:
        type: "constant"
        value: 15
      physical_defense:
        type: "constant"
        value: 10
```

### 步骤5：重启服务器

材料配置需要重启服务器才能生效。

## 材料效果叠加

当使用多个材料时，效果会按优先级顺序叠加：

```
材料A (priority: 10) → 物理攻击 +5
材料B (priority: 20) → 物理攻击 +10
材料C (priority: 30) → 物理攻击 +15

最终结果: 物理攻击 +30
```

## 最佳实践

### 1. 合理设置容量消耗

根据材料稀有度设置容量：

```yaml
capacity_cost:
  type: "constant"
  value: 5    # 普通材料
  value: 20   # 稀有材料
  value: 50   # 传说材料
```

### 2. 使用范围值增加随机性

```yaml
stats:
  physical_damage:
    type: "range"
    min: 10
    max: 30
```

### 3. 配置清晰的Lore效果

```yaml
- type: "lore_action"
  action:
    - action: "insert_below"
      target_pattern: "锻造属性:"
      content:
        - "<gray>━━━━━━━━━━━━━━━━━━━━</gray>"
        - "<aqua>材料效果: 铁精粹</aqua>"
        - "<gray>物理攻击: <red>+{physical_damage}</red></gray>"
        - "<gray>━━━━━━━━━━━━━━━━━━━━</gray>"
```

## 下一步

- [配方系统](EmakiForge-Recipe-System) - 学习创建锻造配方
- [蓝图系统](EmakiForge-Blueprint-System) - 蓝图设计说明
