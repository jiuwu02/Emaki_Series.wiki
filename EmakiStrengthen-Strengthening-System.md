# EmakiStrengthen 强化系统

本页只说明 Strengthen 的核心机制：哪些物品能强化、成功率怎么结算、失败会发生什么、里程碑和展示层如何落地。

---

## 快速跳转

- [EmakiStrengthen Materials and Profiles](EmakiStrengthen-Materials-and-Profiles)
- [EmakiStrengthen Workflow](EmakiStrengthen-Workflow)
- [CoreLib Item Assembly](CoreLib-Item-Assembly)
- [CoreLib Action System](CoreLib-Action-System)

---

## 1. 强化层是怎么挂到物品上的

Strengthen 不直接把结果硬写成一段固定 Lore，而是通过 CoreLib 物品装配系统生成独立的 `strengthen` 层。

这层会记录：

- `profile_id`
- `current_star`
- `crack_level`
- `success_count`
- `failure_count`
- `first_reach_flags`
- `last_attempt_at`
- `materials_signature`
- `base_source_signature`

因此它有两个重要特点：

- 可以在重载后重新构建，而不是只能依赖旧 Lore 留痕
- 可以与已有 `forge` 层并存，不会把锻造层覆盖掉

## 2. 哪些物品可以进入强化

一件物品要进入强化流程，至少要满足两件事：

1. 能被 CoreLib 识别出有效的物品来源
2. 能命中一个可用的强化画像 `profile`

如果来源无法识别，会得到 `strengthen.error.no_source`。
如果来源存在但没有命中画像，会得到 `strengthen.error.no_profile`。

## 3. 画像是怎么命中的

系统会按以下顺序解析画像：

1. 物品上已存储的显式 `profile_id`
2. `rules/` 中按文件名字典序加载后的规则
3. 代码内置启发式回退

规则层目前支持：

- `source_types`
- `source_pattern`
- `slot_group`
- `lore_contains`
- `stats_any`

如果规则都没命中，会按装备槽位和 Lore / 属性痕迹回退到：

- `weapon_spell`
- `weapon_projectile`
- `offhand_focus`
- `armor_guard`
- `weapon_physical`
- `generic_visual`

## 4. 星级、裂痕与失败逻辑

### 星级上限

默认 `max_star = 12`。

### 裂痕上限

默认 `max_crack = 4`。

### 成功时

- 星级提升到目标星级
- 裂痕直接清零
- 首次达成的里程碑会被记录并触发动作

### 失败时

- 不会碎裂物品
- 目标星级 `<= +8` 时，裂痕 `+1`
- 目标星级 `>= +9` 时，裂痕 `+2`
- 当目标星级 `>= +6` 且没有保护材料时，会掉 `1` 星
- 有效保护材料生效时，失败只加裂痕，不掉星

## 5. 成功率公式

当前成功率计算可以概括为：

```text
最终成功率
  = 基础成功率(targetStar)
  + 裂痕层数 * crack_chance_bonus_per_level
  + 辅助材料 success_bonus
```

然后再受上限约束：

```text
最终成功率 = clamp(0, min(全局上限, 辅助材料上限), 结果值)
```

默认配置下：

- 全局成功率上限为 `90%`
- 每层裂痕提供 `+5%`
- `support_catalyst` 提供固定 `+8%`

## 6. 货币花费公式

花费由画像 `base_cost` 与目标星级共同决定：

```text
cost = base_cost * (targetStar + 1)^2
```

这意味着越高星级，货币成本增长越快。

## 7. 突破材料门槛

Strengthen 会检查当前目标星级是否需要突破材料。

默认示例里：

- `+8`、`+9` 需要 `breakthrough_catalyst_basic`
- `+10` 及以上需要 `breakthrough_catalyst_advanced`

如果目标星级需要突破材而你没有放，预览阶段就会直接失败，不会进入实际扣费。

## 8. 里程碑与动作

画像可以为某些星级定义里程碑：

- 额外属性
- 额外 Lore 展示
- CoreLib 动作链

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
- `裂痕层数`
- 已解锁里程碑名称与说明
- 累计强化属性条目

这些内容来自 `StrengthenSnapshotBuilder`，不是散落在多个地方的临时字符串拼接。

## 10. 当前要特别注意的一点

默认 `offhand_focus` 画像仍使用：

- `skill_damage_bonus`
- `skill_cdr`
- `skill_crit_rate`

如果你的 `EmakiAttribute` 当前已经清掉这组属性，Strengthen 不会自动帮你映射成新属性。

你需要自行修改 `profiles/offhand_focus.yml`，否则这个画像虽然能被命中，但对应属性加成可能不会真正参与战斗系统。
