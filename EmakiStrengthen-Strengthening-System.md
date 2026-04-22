# Strengthen 强化系统

本页聚焦当前运行时的强化结算规则，也就是“当玩家点击确认后，Strengthen 实际怎么算成功率、怎么判定失败、怎么处理锻印、怎么重建层”的部分。

## 当前强化系统总览

```mermaid
flowchart TD
    state["读取当前装备状态"] --> recipe["解析匹配配方"]
    recipe --> preview["生成 AttemptPreview"]
    preview --> confirm["玩家确认强化"]
    confirm --> charge["扣除经济与材料"]
    charge --> roll["按当前成功率进行判定"]
    roll --> success["成功：目标星级 +1"]
    roll --> failure["失败：计算掉星与锻印"]
    success --> snapshot["构建 strengthen 层快照"]
    failure --> snapshotFail["按失败结果重建状态"]
    snapshot --> assembly["CoreLib 重建物品"]
    snapshotFail --> assembly
```

## 当前状态模型里最关键的几个值

Strengthen 在结算时最关心：

- 当前星级 `currentStar`
- 当前锻印 `temperLevel`
- 当前命中的配方
- 本次 GUI 中实际放入的材料
- 本次材料中是否有保护
- 本次材料带来的额外锻印加成

## 当前成功率计算

`ChanceCalculator.calculateSuccessRate(...)` 当前采用如下流程：

```text
targetStar = currentStar + 1
baseChance = recipe.successRateForTargetStar(...) 或全局 success_rates
effectiveTemper = clamp(temperLevel + appliedTemperBonus, 0, maxTemper)
finalChance = clamp(baseChance + effectiveTemper * temperChanceBonusPerLevel, 0, successChanceCap)
```

### 当前相关字段来源

| 数据 | 来源 |
| ---- | ---- |
| `baseChance` | `recipe.success_rates.<targetStar>` 或全局 `config.yml -> success_rates.<targetStar>` |
| `maxTemper` | `limits.max_temper` |
| `temperChanceBonusPerLevel` | `limits.temper_chance_bonus_per_level` |
| `successChanceCap` | `limits.success_chance_cap` |
| `appliedTemperBonus` | GUI 中实际放入并命中的 `temper_boost` 材料 |

## 当前失败判定规则

`ChanceCalculator.resolveFailure(...)` 当前的失败逻辑不是“统一 -1 星”，而是按目标星级和保护状态计算：

### 掉星判定

```text
targetStar = currentStar + 1
downgrade = targetStar >= 6 && !protectionApplied
resultingStar = downgrade ? max(0, currentStar - 1) : currentStar
```

### 锻印增长

```text
crackGain = targetStar <= 8 ? 1 : 2
effectiveTemper = clamp(temperLevel + appliedTemperBonus, 0, maxTemper)
resultingTemper = clamp(effectiveTemper + crackGain, 0, maxTemper)
```

### 当前直接可得出的结论

- `+1` 到 `+5` 的目标星级失败时不会掉星
- 从尝试升到 `+6` 开始，若没有保护，失败就可能掉星
- 目标星级大于 `8` 时，失败锻印增加更快
- 保护材料只影响“是否掉星”，不影响失败后是否增长锻印

## 当前保护材料如何生效

在运行时，当前系统会根据材料计划得出 `protectionApplied`。

### 触发条件

- 该材料在 `stars.<N>.materials` 中声明了 `protection: true`
- 玩家在 GUI 对应材料槽中实际放入了命中的材料

### 当前影响

- 失败时可阻止掉星
- 当前逻辑中保护材料消耗按 `1` 个处理

## 当前锻印加成材料如何生效

如果某材料声明了：

```yaml
temper_boost: 1
```

并且玩家在 GUI 中放入了它，系统会把它的值计入 `appliedTemperBonus`，影响本次强化成功率计算。

### 这意味着什么

- 锻印药剂类材料不是纯展示道具
- 它会直接改变本次强化几率
- 同时它不会改变“当前持久锻印”的定义，只影响本次有效值

## 当前为什么说“只认 GUI 里实际放入的材料”

Strengthen 的当前结算是围绕材料计划生成的。系统会：

1. 收集 GUI 4 个材料槽里的实际物品
2. 将其与 `stars.<N>.materials` 做匹配
3. 计算保护是否触发、锻印加成是否触发、应消耗多少

这就是为什么当前文档必须明确写：

- 保护材料要真的放进去
- 锻印材料要真的放进去
- 不会从玩家背包自动补扣

## 当前阶段性经济消耗

Strengthen 会先尝试读取目标星级阶段是否配置了 `economy_override`：

- 若有，则使用阶段级货币配置
- 若没有，则回退到配方级 `economy`

### 当前配方级货币条目支持

- `provider`
- `currency_id`
- `base_cost`
- `cost_formula`
- `display_name`

## 当前强化展示的生成方式

Strengthen 现在推荐把展示拆成两部分：

### 1. 属性展示

通过 `stat_lines` 与累计属性生成：

- `template`
- `section_id`
- `section_order`

### 2. 强化层整体展示

通过配方级：

```yaml
structured_presentation:
  name_contributions: ...
  lore_sections: ...
```

当前默认示例把：

- ` [+{star}]`
- “强化等级 +{star}”
- “锻印: {temper}/{max_temper}”

都放在了结构化展示里。

## 当前强化结果如何写回物品

成功或失败后，Strengthen 都不会只改几行文本，而是：

1. 根据结果星级与锻印构建新的强化状态
2. 生成新的 `strengthen` 层快照
3. 交给 CoreLib 重建整件物品

这意味着：

- 设置星级是重建
- 清空锻印是重建
- 清理强化层也是重建

## 当前管理员运维命令与层回退

### `clearstate`

- 删除主手物品上的强化层
- 调用重建逻辑

### `clearcrack`

- 不删除整层
- 仅把锻印重置为 `0`
- 再重建展示

### `setstar`

- 直接修改主手物品强化状态
- 再重建整件物品

这三者都符合当前“分层回退 / 分层重建”的实现思路。

## 当前最常见的理解误区

### 误区 1：掉星从高星才开始，但高星的定义是当前星级

当前不是看当前星级，而是看本次的**目标星级**。

### 误区 2：锻印加成材料只是描述文本

当前不是，它会直接影响成功率。

### 误区 3：保护材料不放也只是少一个可选效果

当前不是。只要配方阶段写进材料列表，当前实现就会把它纳入材料计划。

## 相关页面

- [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)
- [EmakiStrengthen-Workflow](./EmakiStrengthen-Workflow.md)
- [EmakiStrengthen-Commands-and-Permissions](./EmakiStrengthen-Commands-and-Permissions.md)
- [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
