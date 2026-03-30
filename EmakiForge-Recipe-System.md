# 配方系统

本文档介绍如何创建和配置锻造配方。

## 配方文件位置

配方定义文件位于 `plugins/EmakiForge/recipes/` 目录下。

```
recipes/
├── flame_sword.yml
├── ice_armor.yml
└── ...
```

## 配方结构

### 完整示例

```yaml
id: "flame_sword"
display_name: "<gold>烈焰之剑锻造配方</gold>"

target_item:
  item: "ni-base_sword_iron"
  forge_capacity: 50

blueprint_requirements:
  - requirement_mode: "all_of"
    blueprint_options:
      - selector:
          kind: "id"
          value: "weapon_sword"
        count: 1
  - requirement_mode: "any_of"
    blueprint_options:
      - selector:
          kind: "id"
          value: "universal_blueprint"
        count: 1

required_materials:
  - id: "iron_essence"
    count: 3
  - id: "flame_crystal"
    count: 1

optional_materials:
  enabled: true
  whitelist: []
  blacklist:
    - "cursed_stone"
  max_count: 5

condition_type: "all_of"
conditions:
  - "%player_level% >= 10"

quality:
  enabled: true
  guarantee:
    enabled: true
    attempts: 60
    minimum: "无暇"

gui:
  template: "forge_gui"
  slots:
    blueprint_inputs: [10, 11]
    target_item: [13]
    required_materials: [19, 20, 21]
    optional_materials: [28, 29, 30, 31, 32]
    capacity_display: [22]
    confirm: [40]
    result_preview: [24]

result:
  output_item:
    item: "ni-flame_sword"
  action:
    - 'send_message text="<green>锻造成功! 获得了 %forge_result_item_name%</green>"'
    - 'play_sound sound=minecraft:block.anvil.use volume=1 pitch=1'

action:
  pre:
    - 'send_actionbar text="<gray>烈焰之力正在熔铸...</gray>"'
  success: []
  failure:
    - '@if="%forge_error_key% == forge.error.action_failed" send_message text="<red>锻造前置操作失败</red>"'

permission: "emakiforge.recipe.flame_sword"
```

## 配置项详解

### 基础配置

#### id

| 属性 | 值               |
| ---- | ---------------- |
| 类型 | String           |
| 必需 | 是               |
| 说明 | 配方的唯一标识符 |

---

#### display_name

| 属性 | 值             |
| ---- | -------------- |
| 类型 | String         |
| 必需 | 是             |
| 说明 | 配方的显示名称 |

---

#### permission

| 属性 | 值                       |
| ---- | ------------------------ |
| 类型 | String                   |
| 必需 | 否                       |
| 说明 | 使用此配方所需的权限节点 |

### 目标物品配置 (target_item)

```yaml
target_item:
  item: "ni-base_sword_iron"    # 物品来源ID
  forge_capacity: 50            # 锻造容量上限
```

| 参数             | 类型   | 说明         |
| ---------------- | ------ | ------------ |
| `item`           | String | 基础物品来源 |
| `forge_capacity` | int    | 锻造容量上限 |

### 蓝图需求配置 (blueprint_requirements)

定义使用配方所需的蓝图。

```yaml
blueprint_requirements:
  - requirement_mode: "all_of"
    blueprint_options:
      - selector:
          kind: "id"
          value: "weapon_sword"
        count: 1
```

**requirement_mode**：

| 模式     | 说明             |
| -------- | ---------------- |
| `all_of` | 必须满足所有选项 |
| `any_of` | 满足任一选项即可 |

**selector**：

| 类型  | 说明           |
| ----- | -------------- |
| `id`  | 按蓝图ID匹配   |
| `tag` | 按蓝图标签匹配 |

### 必需材料配置 (required_materials)

```yaml
required_materials:
  - id: "iron_essence"
    count: 3
  - id: "flame_crystal"
    count: 1
```

| 参数    | 类型   | 说明     |
| ------- | ------ | -------- |
| `id`    | String | 材料ID   |
| `count` | int    | 所需数量 |

### 可选材料配置 (optional_materials)

```yaml
optional_materials:
  enabled: true
  whitelist: []           # 白名单，空表示允许所有
  blacklist:              # 黑名单
    - "cursed_stone"
  max_count: 5            # 最大数量
```

| 参数        | 类型    | 说明             |
| ----------- | ------- | ---------------- |
| `enabled`   | Boolean | 是否启用可选材料 |
| `whitelist` | List    | 允许的材料ID列表 |
| `blacklist` | List    | 禁止的材料ID列表 |
| `max_count` | int     | 最大可选材料数量 |

### 条件配置 (conditions)

```yaml
condition_type: "all_of"
conditions:
  - "%player_level% >= 10"
  - "%vault_eco_balance% >= 100"
```

**condition_type**：

| 类型     | 说明             |
| -------- | ---------------- |
| `all_of` | 必须满足所有条件 |
| `any_of` | 满足任一条件即可 |

### 品质配置 (quality)

```yaml
quality:
  enabled: true
  custom_pool: []         # 自定义品质池
  guarantee:
    enabled: true
    attempts: 60
    minimum: "无暇"
```

| 参数                 | 说明             |
| -------------------- | ---------------- |
| `enabled`            | 是否启用品质系统 |
| `custom_pool`        | 自定义品质概率池 |
| `guarantee.enabled`  | 是否启用保底     |
| `guarantee.attempts` | 保底触发次数     |
| `guarantee.minimum`  | 保底最低品质     |

### GUI配置 (gui)

```yaml
gui:
  template: "forge_gui"
  slots:
    blueprint_inputs: [10, 11]
    target_item: [13]
    required_materials: [19, 20, 21]
    optional_materials: [28, 29, 30, 31, 32]
    capacity_display: [22]
    confirm: [40]
    result_preview: [24]
```

### 结果配置 (result)

```yaml
result:
  output_item:
    item: "ni-flame_sword"
  action:
    - 'send_message text="<green>锻造成功!</green>"'
    - 'play_sound sound=minecraft:block.anvil.use volume=1 pitch=1'
```

| 参数               | 说明             |
| ------------------ | ---------------- |
| `output_item.item` | 成品物品来源     |
| `action`           | 成功后的动作列表 |

### 动作配置 (action)

```yaml
action:
  pre:                    # 锻造前动作
    - 'send_actionbar text="<gray>正在锻造...</gray>"'
  success: []             # 成功动作
  failure:                # 失败动作
    - 'send_message text="<red>锻造失败!</red>"'
```

## 创建自定义配方

### 步骤1：创建文件

在 `recipes/` 目录下创建新的YAML文件。

### 步骤2：定义基础信息

```yaml
id: "custom_weapon"
display_name: "<gold>自定义武器</gold>"
permission: "emakiforge.recipe.custom_weapon"
```

### 步骤3：配置目标物品

```yaml
target_item:
  item: "ni-base_sword_diamond"
  forge_capacity: 100
```

### 步骤4：配置材料需求

```yaml
required_materials:
  - id: "diamond_essence"
    count: 5
  - id: "magic_core"
    count: 2

optional_materials:
  enabled: true
  max_count: 3
```

### 步骤5：配置结果

```yaml
result:
  output_item:
    item: "ni-custom_weapon"
  action:
    - 'send_message text="<green>锻造成功!</green>"'
    - 'play_sound sound=minecraft:entity.player.levelup volume=1 pitch=1'
```

### 步骤6：重启服务器

配方配置需要重启服务器才能生效。

## 配方变量

在动作和消息中可以使用以下变量：

| 变量                         | 说明     |
| ---------------------------- | -------- |
| `%forge_result_item_name%`   | 成品名称 |
| `%forge_result_item_id%`     | 成品ID   |
| `%forge_quality%`            | 锻造品质 |
| `%forge_quality_multiplier%` | 品质系数 |
| `%player_name%`              | 玩家名称 |
| `%forge_error_key%`          | 错误标识 |
| `%forge_failure_reason%`     | 失败原因 |

## 最佳实践

### 1. 合理设置锻造容量

根据配方稀有度设置容量：

```yaml
target_item:
  forge_capacity: 30   # 普通配方
  forge_capacity: 100  # 高级配方
```

### 2. 使用条件限制

```yaml
conditions:
  - "%player_level% >= 50"           # 等级限制
  - "%emaki_physical_attack% >= 100" # 属性限制
```

### 3. 配置丰富的反馈

```yaml
result:
  action:
    - 'send_title title="<gold>锻造成功!</gold>" subtitle="<yellow>品质: %forge_quality%</yellow>"'
    - 'play_sound sound=minecraft:block.anvil.use volume=1 pitch=1'
    - '@if="%forge_quality% == 完美" broadcast_message text="<gold>%player_name%锻造出了完美品质的武器!</gold>"'
```

## 下一步

- [材料系统](EmakiForge-Material-System) - 了解材料配置
- [蓝图系统](EmakiForge-Blueprint-System) - 蓝图设计说明
