# EmakiForge 材料与图纸

本页专门说明 Forge 的两类输入资源：

- `blueprint_requirements`
- `materials`

当前版本最需要先纠正的一点是：**它们都属于配方内联数据，不是默认独立资源目录。**

## 当前数据位置

在当前默认实现里，图纸与材料写在 `recipes/*.yml` 中：

```yaml
blueprint_requirements:
  - item: "minecraft-enchanted_book"
    amount: 1

materials:
  - item: "minecraft-iron_ingot"
    amount: 3
    capacity_cost: 5
    effects: []
```

因此：

- 你排查材料是否生效，优先看对应配方
- 你排查图纸要求是否正确，优先看对应配方
- 不要再按旧思路去找一个独立 `materials/` 或 `blueprints/` 目录

## 图纸需求 `blueprint_requirements`

### 当前字段

`BlueprintRequirement` 当前只解析两项核心数据：

| 字段 | 说明 |
| ---- | ---- |
| `item` | 图纸物品源 |
| `amount` | 需要数量，必须大于 0 |

### 当前默认示例

```yaml
blueprint_requirements:
  - item: "minecraft-enchanted_book"
    amount: 1
```

### 图纸在 GUI 中的落点

默认锻造台模板 `forge_gui.yml` 中，图纸输入槽位是：

- `10`
- `19`

详见 [EmakiForge-GUI-Templates](./EmakiForge-GUI-Templates.md)。

## 材料 `materials`

### 当前字段

每个材料条目由 `ForgeMaterial` 解析，当前有效字段如下：

| 字段 | 说明 |
| ---- | ---- |
| `item` | 材料物品源 shorthand |
| `amount` | 材料数量，当前不能为 `0` |
| `optional` | 是否为可选材料 |
| `capacity_cost` | 占用容量 |
| `effects` | 材料效果列表 |

### 当前材料分组方式

当前 Forge 没有把必需材料和可选材料拆成两种不同对象，而是通过 `optional` 区分：

- `optional: false` 或未写 -> 必需材料
- `optional: true` -> 可选材料

在运行时：

- `requiredMaterials()` 取所有非可选材料
- `optionalMaterials()` 取所有可选材料

## 默认示例中的材料结构

### 必需材料示例

```yaml
- item: "minecraft-iron_ingot"
  amount: 3
  capacity_cost: 5
  effects:
    - type: "stat_contribution"
      stats:
        physical_damage:
          type: "constant"
          value: 5
        max_health:
          type: "constant"
          value: 2
```

### 可选材料示例

```yaml
- item: "minecraft-fire_charge"
  amount: 1
  optional: true
  capacity_cost: 12
  effects:
    - type: "stat_contribution"
      stats:
        fire_damage:
          type: "constant"
          value: 12
```

### 扩容材料示例

```yaml
- item: "minecraft-nether_star"
  amount: 1
  optional: true
  capacity_cost: 0
  effects:
    - type: "capacity_bonus"
      value: 20
```

## 当前材料效果类型详解

### `stat_contribution`

为 CoreLib 装配层提供数值贡献：

```yaml
- type: "stat_contribution"
  stats:
    fire_damage:
      type: "constant"
      value: 10
    ice_damage:
      type: "uniform"
      min: 3
      max: 8
```

用途：

- 进入 Forge 聚合统计
- 可在结果展示里作为 `{fire_damage}` 一类变量使用
- 会受品质倍率影响
- `constant` 为固定值，`uniform` 为 min~max 之间的均匀随机

### `ea_attribute`

为 EmakiAttribute 提供战斗属性贡献：

```yaml
- type: "ea_attribute"
  attributes:
    physical_attack: 5.0
```

如果服务器未安装 `EmakiAttribute`，Forge 仍可正常运行，只是这部分不会写入战斗属性层。

### `structured_presentation`

当前推荐的材料展示方式：

```yaml
- type: "structured_presentation"
  lore_sections:
    - section_id: "forge.material.iron_ingot"
      order: 120
      lines:
        - "<gray>物理伤害: <red>+{physical_damage}"
```

适合：

- 材料描述块
- 材料徽记
- 结果可回滚展示

### `quality_modify`

用于直接修正品质结果：

```yaml
- type: "quality_modify"
  mode: "force"
  tier: "完美"
```

或：

```yaml
- type: "quality_modify"
  mode: "minimum"
  tier: "优质"
```

### 扩容效果

当前扩容效果的写法：

- `capacity_bonus`

扩容材料的特点是：

- 会贡献容量加成
- `effectiveCapacityCost()` 会按 `0` 处理

## 当前材料与 GUI 槽位的关系

默认锻造台模板中：

### 图纸槽

- `blueprint_inputs`: `10`、`19`

### 必需材料槽

- `required_materials`: `20`、`11`、`29`

### 可选材料槽

- `optional_materials`: `13`、`14`、`22`、`23`、`31`、`32`

当前默认 `forge_gui.yml` 没有单独声明 `target_item` 逻辑槽位，材料投放关系应以图纸槽、必需材料槽和可选材料槽为准。

因此材料设计时，你需要同时考虑：

- 每种材料的 `optional` 分组
- 默认 GUI 给了多少物理槽位
- `optional_material_limit`
- 容量系统

## `optional_material_limit` 与容量的区别

这两个概念不要混为一谈：

| 限制 | 作用 |
| ---- | ---- |
| `optional_material_limit` | 限制可选材料“条目数” |
| `forge_capacity` / `capacity_cost` | 限制可选材料“容量总量” |

这意味着一条配方可能同时满足：

- 可选材料条目数没超
- 但容量超了

此时默认 GUI 会使用 `confirm_blocked` 作为确认按钮展示。

## 当前设计建议

### 图纸应该承担什么

图纸更适合承担：

- 配方准入
- 流程门槛
- 稀有度控制

### 材料应该承担什么

材料更适合承担：

- 数值差异
- 展示差异
- 品质修正
- 容量扩展

### 不建议把一切都堆到一种材料上

如果一个材料同时负责：

- 核心属性
- 品质保底
- 前缀展示
- 扩容

那会让配方调试和策划都变得很难维护。更推荐一类材料一种职责。

## 相关页面

- [EmakiForge-Recipes](./EmakiForge-Recipes.md)
- [EmakiForge-Quality-System](./EmakiForge-Quality-System.md)
- [EmakiForge-GUI-Templates](./EmakiForge-GUI-Templates.md)
