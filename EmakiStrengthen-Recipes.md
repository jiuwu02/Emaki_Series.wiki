# Strengthen 配方系统

本页按当前 `StrengthenRecipe` 模型说明 Strengthen 的现行 DSL。重点是把真正会参与解析和结算的字段拆开讲清楚，而不是只给一个“能跑”的示例。

## 当前配方骨架

```yaml
id: "weapon_physical"
display_name: "<gold>物理武器强化</gold>"
gui_template: "strengthen_gui"

economy:
  enabled: true
  currencies: []

limits:
  max_star: 12
  max_temper: 4
  temper_chance_bonus_per_level: 5.0
  success_chance_cap: 90.0

success_rates:
  1: 100.0
  2: 100.0

match:
  slot_groups:
    - "weapon"

stat_lines:
  physical_attack:
    template: "<gray>物理伤害: <gold>{sign}{value}</gold></gray>"
    section_id: "strengthen.stats.primary"
    section_order: 210

stars:
  1:
    stats: {}
    ea_attributes: {}
    materials: []

structured_presentation: {}
```

## 当前字段级说明

### `id`

- 配方唯一标识
- 也是 inspect / setstar 等管理员流程的重要定位键

### `display_name`

- 玩家看到的强化配方名
- 支持 MiniMessage

### `gui_template`

- 当前这条配方使用的 GUI 模板 ID
- 未填写时默认回退到 `strengthen_gui`

### `economy`

当前配方级经济配置由 `EconomyConfig` 解析：

| 字段 | 说明 |
| ---- | ---- |
| `enabled` | 是否启用经济消耗 |
| `currencies` | 货币列表 |

#### `currencies` 子字段

| 字段 | 说明 |
| ---- | ---- |
| `provider` | 提供者，例如 `vault` |
| `currency_id` | 货币 ID |
| `base_cost` | 基础费用 |
| `cost_formula` | 费用公式 |
| `display_name` | 显示名 |

### `limits`

当前 `StrengthenRecipe.Limits` 包含四项：

| 字段 | 说明 |
| ---- | ---- |
| `max_star` | 最大星级 |
| `max_temper` | 最大锻印值 |
| `temper_chance_bonus_per_level` | 每点锻印提供的成功率加成 |
| `success_chance_cap` | 最终成功率上限 |

### `success_rates`

- 键为目标星级
- 值为该级基础成功率
- 若某星级未配置，会回退到全局 `config.yml -> success_rates`

### `match`

当前 `MatchRule` 支持这些维度：

| 字段 | 说明 |
| ---- | ---- |
| `source_types` | 物品源类型 |
| `source_ids` | 物品源 ID |
| `source_patterns` | 物品源模式 |
| `slot_groups` | 槽位组 |
| `lore_contains` | Lore 必含文本 |
| `stats_any` | 命中任意一个属性 ID |

#### 当前匹配规则特点

- 同一字段内通常表现为“满足其一”
- 多个字段之间是叠加过滤

### `stat_lines`

`stat_lines` 定义强化属性如何写入 Lore。

当前每项支持：

| 字段 | 说明 |
| ---- | ---- |
| `template` | 属性行模板 |
| `section_id` | 当前推荐的 Lore 分区 ID |
| `section_order` | 当前推荐的 Lore 分区顺序 |

### `stars`

这是配方中最重要的部分。每个 `stars.<N>` 代表“把物品升到该星级”时的阶段定义。

当前每级支持：

| 字段 | 说明 |
| ---- | ---- |
| `name` | 里程碑名 |
| `stats` | CoreLib 展示层属性 |
| `ea_attributes` | EmakiAttribute 战斗属性 |
| `materials` | 该级材料清单 |
| `economy_override` | 该级货币覆盖配置 |
| `structured_presentation` | 该级结构化展示片段 |
| `success_actions` | 成功动作 |
| `failure_actions` | 失败动作（按失败后的结果星级读取） |

> [!IMPORTANT]
> 当前阶段级货币覆盖字段是 `economy_override`，不是 `economy`。
>
> `success_actions` 绑定的是“目标星级”，例如 `stars.2.success_actions` 表示升到 `+2` 成功后触发。
>
> `failure_actions` 绑定的是“失败后的结果星级”，例如尝试从 `+1` 升到 `+2` 失败且仍留在 `+1` 时，读取的是 `stars.1.failure_actions`，不是 `stars.2.failure_actions`。

### `structured_presentation`

当前配方级总展示支持：

| 字段 | 说明 |
| ---- | ---- |
| `name_contributions` | 名称贡献列表 |
| `lore_sections` | Lore 分区列表 |

## 当前成功率与锻印字段如何协作

Strengthen 当前不是简单读取 `success_rates` 就结束了。实际流程是：

1. 先根据目标星级读取基础成功率
2. 计算 `effectiveTemper = temperLevel + appliedTemperBonus`
3. 按 `temper_chance_bonus_per_level` 增加成功率
4. 最终被 `success_chance_cap` 截断

这就是为什么：

- 配方里的锻印上限很重要
- `temper_boost` 材料不是单纯的展示材料

## 当前材料定义 `stars.<N>.materials`

阶段材料列表中的每项当前支持：

| 字段 | 说明 |
| ---- | ---- |
| `item` | 材料物品源（原版物品使用不带 `minecraft:` 前缀的简写，如 `copper_ingot`；第三方物品源使用对应插件的标识格式） |
| `amount` | 需要数量 |
| `optional` | 标记为可选类别 |
| `protection` | 是否为保护材料 |
| `temper_boost` | 额外锻印加成 |

> [!IMPORTANT]
> `item` 的值必须与 `ItemSourceUtil.toShorthand()` 的输出精确匹配。原版物品不要写 `minecraft:` 前缀，例如应写 `copper_ingot` 而不是 `minecraft:copper_ingot`。写错前缀会导致 GUI 中材料无法被正确计数。

### 当前实现细节

`StarStageMaterial.amount` 在解析时：

- 若写成 `0`，会被矫正为 `1`
- 若为负数，不会在解析阶段被拒绝

默认示例里保护材料和锻印材料正是通过这种方式工作。

## `optional: true` 的当前现实语义

这是当前最容易被旧文档误导的点。

### 当前实现里它不等于什么

它**不等于**：

- “完全可以不放”
- “不会参与材料计划”

### 它当前更接近什么

- GUI 中的材料类别提示
- 常和 `protection: true`、`temper_boost` 搭配出现
- 只要它被写进 `stars.<N>.materials`，当前运行时就会把它纳入阶段材料计划

## `amount: -1` 的当前使用边界

默认示例里：

- 保护材料常写 `amount: -1`
- 锻印药剂也写 `amount: -1`

当前结算逻辑里：

- 保护材料如果被使用，消耗按 `1` 处理
- 其他负数材料会结合当前 GUI 实际可用数量计算消耗

因此文档层面更稳妥的理解是：

> `amount: -1` 表示“由当前实现决定变动消耗策略，但不是完全不需要放”。

## 当前默认示例 `weapon_physical.yml` 的关键设计

### 里程碑设计

- `+5` 解锁物理暴击率
- `+8` 解锁增伤
- `+10` 解锁暴伤
- `+12` 解锁穿透

### 材料设计

- 铜锭与火药作为固定成长材料
- 金粒作为保护材料
- 顶级阶段加入 `potion` 作为 `temper_boost`

### 展示设计

```yaml
structured_presentation:
  name_contributions:
    - slot_id: "strengthen.badge"
      position: "POSTFIX"
      order: 200
      content_template: " [+{star}]"
  lore_sections:
    - section_id: "strengthen.header.primary"
      order: 200
      lines:
        - "<gradient:#F2C46D:#C9703D>强化等级 +{star}</gradient>"
    - section_id: "strengthen.header.secondary"
      order: 220
      lines:
        - "<gray>锻印: {temper_color}{temper}/{max_temper}</gray>"
```

## 当前推荐写法

### 属性行

用 `stat_lines.section_id` / `section_order` 管理属性分区。

### 星级头部与徽记

用顶层 `structured_presentation` 管理。

### 阶段文本

`stars.<N>.structured_presentation` 用来描述该阶段的展示片段，不建议再引入旧的文本手术字段。

## 当前最该避免的旧思路

### 1. 继续保留旧展示壳

当前代码已不再支持，升级时应直接改成 `structured_presentation`。

### 2. 把 `optional: true` 当成“可完全忽略”

当前不是这样。

### 3. 在阶段级写 `economy` 而不是 `economy_override`

当前阶段级货币覆盖解析的是 `economy_override`。

## 相关页面

- [EmakiStrengthen-Strengthening-System](./EmakiStrengthen-Strengthening-System.md)
- [EmakiStrengthen-Workflow](./EmakiStrengthen-Workflow.md)
- [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
