# Forge 配方系统

本页按当前 `Recipe`、`ForgeMaterial`、`BlueprintRequirement` 和默认示例 `flame_sword.yml` 说明 Forge 的现行 DSL。重点不是“给你一个简化概览”，而是明确哪些字段当前真正生效。

## 当前配方骨架

```yaml
id: "flame_sword"
display_name: "<gold>烈焰之剑锻造配方</gold>"

forge_capacity: 35

blueprint_requirements:
  - item: "minecraft-enchanted_book"
    amount: 1

materials:
  - item: "minecraft-iron_ingot"
    amount: 3
    capacity_cost: 5
    effects: []

optional_material_limit: 3

condition_type: "all_of"
conditions: []

quality:
  enabled: true
  custom_pool: []
  guarantee:
    enabled: true
    attempts: 60
    minimum: "无暇"

result:
  output_item: "minecraft-diamond_sword"
  meta_actions:
    structured_presentation: {}
  action: []

action:
  pre: []
  success: []
  failure: []
```

## 当前字段级说明

### `id`

- 配方唯一标识
- 也是品质保底计数和编辑器操作的重要主键

### `display_name`

- 玩家在 GUI、图鉴等位置看到的配方名
- 支持 MiniMessage 文本

### `forge_capacity`

- 根级容量上限
- Forge 当前直接从 `Recipe.forgeCapacity()` 读取它
- 所有可选材料的容量消耗总和不能超过这个值，再叠加 `capacity_bonus` 类效果提供的扩容

### `blueprint_requirements`

当前蓝图需求是一个简单列表，每项由 `BlueprintRequirement` 解析：

| 字段 | 说明 |
| ---- | ---- |
| `item` | 需要的图纸物品源 |
| `amount` | 需要数量，必须大于 0 |

### `materials`

当前材料直接写在配方中，每个条目由 `ForgeMaterial` 解析：

| 字段 | 说明 |
| ---- | ---- |
| `item` | 材料物品源 |
| `amount` | 材料数量，当前不能为 `0` |
| `optional` | 是否属于可选材料 |
| `capacity_cost` | 占用容量 |
| `effects` | 材料效果列表 |

### `optional_material_limit`

- 控制本次最多可使用多少个可选材料条目
- 与容量系统是两条并行限制线
- 默认示例中为 `3`

### `condition_type` / `condition_required_count` / `conditions`

这三项共同决定锻造前的条件校验：

| 字段 | 说明 |
| ---- | ---- |
| `condition_type` | 条件组合方式，只允许 `all_of`、`any_of`、`at_least`、`exactly` |
| `condition_required_count` | `at_least` / `exactly` 模式下需要满足的数量 |
| `conditions` | 条件表达式列表 |

当前 `condition_type` 的合法枚举如下：

| 值 | 含义 |
| ---- | ---- |
| `all_of` | 所有条件都必须通过 |
| `any_of` | 任一条件通过即可 |
| `at_least` | 至少满足 `condition_required_count` 个条件 |
| `exactly` | 恰好满足 `condition_required_count` 个条件 |

非法 `condition_type` 现在会在加载期直接拒绝配方，不会再静默回退成 `all_of`。

### `quality`

配方级品质配置由 `Recipe.QualityConfig` 解析，字段如下：

| 字段 | 说明 |
| ---- | ---- |
| `enabled` | 是否启用品质系统 |
| `custom_pool` | 是否覆盖全局品质池 |
| `guarantee.enabled` | 是否启用该配方保底 |
| `guarantee.attempts` | 连续多少次后触发保底 |
| `guarantee.minimum` | 保底最低品质名 |

### `result`

结果配置由 `Recipe.ResultConfig` 解析，当前支持：

| 字段 | 说明 |
| ---- | ---- |
| `output_item` | 结果物品源；为空时表示运行期依赖玩家实际放入的目标物品 |
| `action` | 结果阶段动作列表 |
| `meta_actions.name_modifications` | 名称修改 |
| `meta_actions.lore_actions` | Lore 操作 |
| `meta_actions.structured_presentation` | 推荐的结果展示结构 |

### `action`

当前阶段动作拆成三段：

| 阶段 | 作用 |
| ---- | ---- |
| `pre` | 开始锻造前的表现或前置动作 |
| `success` | 额外成功动作 |
| `failure` | 失败动作 |

> [!NOTE]
> 默认示例中真正的成功反馈更多放在 `result.action`，而 `action.success` 为空，这是当前配置允许的。

## 当前结果基础物品的判定规则



### 实际判定逻辑

`Recipe.configuredOutputSource()` 当前返回：

1. `result.output_item`
2. 否则返回 `null`

`Recipe.requiresTargetInput()` 只有在 `result.output_item` 为空时才为 `true`。

### 结果矩阵

| `result.output_item` | 是否必须放目标装备 | 说明 |
| ---- | ---- | ---- |
| 有 | 否 | 直接使用 `result.output_item` 作为输出基底 |
| 无 | 是 | 需要玩家在运行期提供基础物品 |

## 当前材料效果类型

`ForgeMaterial.MaterialEffect` 现在以 `type + data` 的形式处理。当前可见主路径包括：

| `type` | 作用 |
| ---- | ---- |
| `stat_contribution` | 给 CoreLib 展示层贡献数值 |
| `ea_attribute` | 给 EmakiAttribute PDC 属性贡献数值 |
| `structured_presentation` | 提供当前推荐的结构化展示贡献 |
| `quality_modify` | 修改品质结果 |
| `capacity_bonus` | 扩容 |
| `name_modify` | 名称操作 |
| `lore_action` | Lore 操作 |

## `stat_contribution`

`stat_contribution` 当前会聚合为材料统计映射，并进入结果装配：

```yaml
- type: "stat_contribution"
  stats:
    physical_damage:
      type: "constant"
      value: 5
    max_health:
      type: "constant"
      value: 2
```

### 当前特点

- 支持固定值（`constant`）和随机值（`uniform`）
- `capacity_cost` 也会经过表达式随机配置解析
- 聚合后的值可以被 `structured_presentation` 模板直接引用

### 随机值类型

除了 `constant` 固定值外，还支持 `uniform` 均匀随机：

```yaml
- type: "stat_contribution"
  stats:
    physical_damage:
      type: "constant"
      value: 5
    fire_damage:
      type: "uniform"
      min: 3
      max: 10
```

| 类型 | 字段 | 说明 |
| ---- | ---- | ---- |
| `constant` | `value` | 固定值 |
| `uniform` | `min` / `max` | 在 min 和 max 之间均匀随机 |

## `ea_attribute`

如果安装了 `EmakiAttribute`，材料可以进一步贡献战斗属性：

```yaml
- type: "ea_attribute"
  attributes:
    physical_attack: 5.0
    fire_damage: 10.0
```

如果没装 `EmakiAttribute`，这类数据不会中断 Forge，只是不会进入 PDC 战斗属性层。

## `structured_presentation`

当前推荐把材料的显示贡献写成结构化展示，例如：

```yaml
- type: "structured_presentation"
  name_contributions:
    - slot_id: "forge.material.blaze_powder.badge"
      position: "POSTFIX"
      order: 130
      content_template: "<red> [烈焰]</red>"
  lore_sections:
    - section_id: "forge.material.blaze_powder"
      order: 130
      lines:
        - "<red>火焰伤害: +{fire_damage}"
        - "<yellow>暴击率: +{critical_chance}%"
```

### 为什么这里推荐结构化展示

- 和品质前缀可稳定叠加
- 和 Strengthen / Gem 展示可共存
- 删除 Forge 层时能整体回退

## `quality_modify`

材料可通过品质修正器影响最终品质：

```yaml
- type: "quality_modify"
  mode: "minimum"
  tier: "无暇"
```

当前解析出的 `QualityModifier` 支持两种模式：

| 模式 | 含义 |
| ---- | ---- |
| `force` | 强制指定品质 |
| `minimum` | 至少达到指定品质 |

## 扩容材料

扩容效果使用 `capacity_bonus`：

示例：

```yaml
- type: "capacity_bonus"
  value: 20
```

当前扩容材料的规则是：

- 提供容量加成
- `effectiveCapacityCost()` 视为 `0`

## `result.meta_actions.structured_presentation`

这是当前结果阶段最推荐的展示入口：

```yaml
result:
  meta_actions:
    structured_presentation:
      base_name_policy: "EXPLICIT_TEMPLATE"
      base_name_template: "<gold>烈焰锻剑</gold>"
      lore_sections:
        - section_id: "forge.result.summary"
          order: 100
          lines:
            - "<gray>锻造属性:"
            - "<dark_gray>由 EmakiForge 示例配方锻造"
```

它的责任通常是：

- 给成品定义基础名
- 写锻造摘要头部
- 组织结果说明块

## 当前默认示例 `flame_sword.yml` 的设计拆解

| 区块 | 当前作用 |
| ---- | ---- |
| `forge_capacity` | 配方容量上限 |
| `blueprint_requirements` | 进入配方所需图纸 |
| `materials` | 必需与可选材料、属性与展示贡献 |
| `optional_material_limit` | 可选材料数量上限 |
| `quality` | 开启品质与 60 次保底 |
| `result.output_item` | 固定基础成品 |
| `result.meta_actions.structured_presentation` | 定义结果基础名与锻造摘要 |
| `result.action` | 成功结果动作 |
| `action.pre` | 开始锻造表现 |
| `action.failure` | 失败反馈 |

## 相关页面

- [EmakiForge-Materials-and-Blueprints](./EmakiForge-Materials-and-Blueprints.md)
- [EmakiForge-Quality-System](./EmakiForge-Quality-System.md)
- [EmakiForge-Workflow](./EmakiForge-Workflow.md)
- [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
