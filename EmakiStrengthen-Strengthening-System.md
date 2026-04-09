# EmakiStrengthen 强化系统

本页只说明 Strengthen 的核心机制：哪些物品能强化、成功率怎么结算、失败会发生什么、里程碑和展示层如何落地。

---

## 快速跳转

- [强化配方](./EmakiStrengthen-Recipes.md)
- [强化流程](./EmakiStrengthen-Workflow.md)
- [CoreLib 物品装配](./EmakiCoreLib-Item-Assembly.md)
- [CoreLib 动作系统](./EmakiCoreLib-Action-System.md)

---

## 1. 强化层是怎么挂到物品上的

Strengthen 不直接把结果硬写成一段固定 Lore，而是通过 CoreLib 物品装配系统生成独立的 `strengthen` 层。

这层会记录：

- `recipe_id`
- `current_star`
- `crack_level`（锻印层数）
- `success_count`
- `failure_count`
- `milestone_flags`
- `last_attempt_at`
- `materials_signature`
- `base_source_signature`

因此它有两个重要特点：

- 可以在重载后重新构建，而不是只能依赖旧 Lore 留痕
- 可以与已有 `forge` 层并存，不会把锻造层覆盖掉

## 2. 哪些物品可以进入强化

一件物品要进入强化流程，至少要满足两件事：

1. 能被 CoreLib 识别出有效的物品来源
2. 能命中一个可用的强化配方 `recipe`

如果来源无法识别，会得到 `strengthen.error.no_source`。
如果来源存在但没有命中配方，会得到 `strengthen.error.no_recipe`。

## 3. 配方是怎么命中的

系统会按以下顺序解析配方：

1. 物品上已存储的显式配方 ID
2. `recipes/` 中按文件名字典序加载后的配方逐一匹配 `match` 规则
3. 代码内置启发式回退

匹配规则目前支持：

- `source_types`
- `source_ids`
- `source_patterns`
- `slot_groups`
- `lore_contains`
- `stats_any`

如果所有配方的匹配规则都没命中，会按装备槽位和 Lore / 属性痕迹回退到默认配方。

## 4. 星级、锻印与失败逻辑

### 星级上限

默认 `max_star = 12`，每个配方可以独立配置。

### 锻印上限

默认 `max_temper = 4`，每个配方可以独立配置。

### 成功时

- 星级提升到目标星级
- 锻印直接清零
- 首次达成的里程碑会被记录并触发动作

### 失败时

- 不会碎裂物品
- 目标星级 `<= +8` 时，锻印 `+1`
- 目标星级 `>= +9` 时，锻印 `+2`
- 当目标星级 `>= +6` 且没有保护材料时，会掉 `1` 星
- 有效保护材料生效时，失败只加锻印，不掉星

## 5. 成功率公式

当前成功率计算可以概括为：

```text
最终成功率
  = 基础成功率(targetStar)
  + 锻印层数 * temper_chance_bonus_per_level
  + 材料的 temper_boost
```

然后再受上限约束：

```text
最终成功率 = clamp(0, min(全局上限, 配方上限), 结果值)
```

默认配置下：

- 全局成功率上限为 `90%`
- 每层锻印提供 `+5%`
- 可选保护材料可提供额外加成

### 基础成功率

基础成功率由 `config.yml` 中的 `success_rates` 定义，每个配方也可以通过自己的 `success_rates` 覆盖：

| 目标星级 | 默认成功率 |
| -------- | ---------- |
| +1       | 100%       |
| +2       | 100%       |
| +3       | 95%        |
| +4       | 85%        |
| +5       | 75%        |
| +6       | 60%        |
| +7       | 45%        |
| +8       | 32%        |
| +9       | 22%        |
| +10      | 14%        |
| +11      | 8%         |
| +12      | 4%         |

## 6. 货币花费公式

花费由配方 `economy` 配置决定。每个配方可以独立配置基础花费和花费公式：

```text
cost = cost_formula 的计算结果
```

默认公式为 `{base_cost} * {star}`，其中 `{base_cost}` 是配方定义的基础花费，`{star}` 是目标星级。

每个配方还支持多货币同时扣除，例如同时扣除 Vault 金币和 CoinsEngine 点数。

## 7. 材料体系

当前版本中，材料直接定义在每个星级的 `materials` 列表中，不再使用独立的材料目录。

### 材料属性

| 属性           | 说明                                       |
| -------------- | ------------------------------------------ |
| `item`         | CoreLib 物品来源写法                       |
| `amount`       | 数量（`-1` 表示从背包中尽可能消耗）        |
| `optional`     | 是否为可选材料                             |
| `protection`   | 是否为保护材料（失败时消耗，防止掉星）     |
| `temper_boost` | 该材料额外提供的锻印成功率加成             |

### 保护材料

当材料标记了 `protection: true` 且 `optional: true` 时：

- 如果玩家背包中有该材料，强化失败时会消耗它，防止掉星
- 如果没有该材料，失败时正常掉星

## 8. 里程碑与动作

配方可以为某些星级定义里程碑，通过 `name`、`presentation`、`success_actions`、`failure_actions` 实现：

- `name` - 里程碑名称
- `presentation` - 额外 Lore 展示
- `success_actions` - 成功时执行的 CoreLib 动作链
- `failure_actions` - 失败时执行的 CoreLib 动作链

当前动作执行上下文会注入这些占位数据：

- `strengthen_profile_id`
- `strengthen_star`
- `strengthen_show_item`
- `show_item`

默认广播行为：

- 首次到达 `+8`：局部广播，范围由 `local_broadcast_radius` 控制
- 首次到达 `+10`、`+12`：全服广播

## 9. 展示层如何生成

写回物品时，Strengthen 会在 Lore 顶部追加一整组强化展示内容，包括：

- `强化等级 +星级`
- `锻印层数`
- 已解锁里程碑名称与说明
- 累计强化属性条目

这些内容来自 `StrengthenSnapshotBuilder`，不是散落在多个地方的临时字符串拼接。

展示内容通过配方中的 `stat_lines` 配置控制，每个属性可以独立定义展示模板和 Lore 写入方式。
