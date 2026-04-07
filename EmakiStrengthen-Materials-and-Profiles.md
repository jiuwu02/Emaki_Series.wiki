# EmakiStrengthen 材料、画像与规则

本页说明 Strengthen 的三套核心 YAML 内容：`profiles/`、`rules/`、`materials/`。

---

## 目录职责

| 目录         | 作用                                   |
| ------------ | -------------------------------------- |
| `profiles/`  | 定义每条强化成长线的数值、展示与里程碑 |
| `rules/`     | 定义物品如何命中某条强化画像           |
| `materials/` | 定义强化材料来源、角色与数值效果       |

---

## 1. 强化画像 `profiles/`

强化画像决定一件装备在不同星级下会获得哪些加成，以及到达里程碑时会追加什么表现。

### 支持字段

| 字段           | 说明 |
| -------------- | ---- |
| `id`           | 画像唯一 ID |
| `display_name` | 画像显示名 |
| `base_cost`    | 该画像的基础货币成本 |
| `stat_lines`   | 属性展示模板 |
| `stars`        | 每个目标星级增加的属性 |
| `milestones`   | 里程碑名称、属性、展示与动作 |

### `stars` 的含义

`stars.<n>.stats` 表示“升到目标星级 `n` 时”新增的属性。

系统最终会把 `1..currentStar` 的所有星级增量累加起来，再叠加已达成里程碑属性。

### 画像示例

```yaml
id: "weapon_physical"
display_name: "<gold>物理武器强化</gold>"
base_cost: 320

stat_lines:
  physical_attack: "<gray>物理伤害: <gold>{sign}{value}</gold></gray>"

stars:
  1: { stats: { physical_attack: 4 } }
  2: { stats: { physical_attack: 4 } }

milestones:
  5:
    name: "<gold>暴击率提升</gold>"
    stats: { physical_crit_rate: 2 }
    presentation:
      - "<gray>强化达到 +5 后，物理武器会额外提供暴击率。</gray>"
    action:
      - 'sendmessage text="<gold>强化达到 +5，解锁额外物理暴击率。</gold>"'
```

### 当前内置画像

| 画像 ID             | 用途 |
| ------------------- | ---- |
| `weapon_physical`   | 物理武器成长线 |
| `weapon_spell`      | 法术武器成长线 |
| `weapon_projectile` | 投射物武器成长线 |
| `armor_guard`       | 防具成长线 |
| `offhand_focus`     | 副手成长线 |
| `generic_visual`    | 纯展示 / 收藏向成长线 |

> 注意
> 默认 `offhand_focus` 目前仍使用 `skill_*` 属性 ID。若你的 Attribute 模块已移除这些属性，请同步改写该画像。

---

## 2. 匹配规则 `rules/`

规则决定一件物品最终命中哪条画像。

### 支持字段

| 字段             | 说明 |
| ---------------- | ---- |
| `id`             | 规则唯一 ID |
| `profile`        | 命中后的画像 ID |
| `source_types`   | 物品来源类型白名单 |
| `source_pattern` | 对来源简写做正则匹配 |
| `slot_group`     | 槽位组限制，如 `weapon`、`armor`、`offhand` |
| `lore_contains`  | Lore 中必须包含的片段 |
| `stats_any`      | 属性痕迹任意命中一项即可 |

### 规则示例

```yaml
id: "spell_keyword"
profile: "weapon_spell"
lore_contains:
  - "法术伤害"
stats_any:
  - "spell_attack"
```

### 当前内置规则

| 规则 ID              | 命中画像             | 主要条件 |
| -------------------- | -------------------- | -------- |
| `armor_default`      | `armor_guard`        | `slot_group: armor` |
| `offhand_default`    | `offhand_focus`      | `slot_group: offhand` |
| `projectile_keyword` | `weapon_projectile`  | Lore 或属性含投射物痕迹 |
| `spell_keyword`      | `weapon_spell`       | Lore 或属性含法术痕迹 |

### 规则顺序

`rules/` 会按文件名字典序加载。

如果你有多条可能同时命中的规则，应该通过文件名和规则条件控制优先级。

---

## 3. 强化材料 `materials/`

材料负责描述“这件物品在强化流程里是什么角色，以及提供什么效果”。

### 支持字段

| 字段                         | 说明 |
| ---------------------------- | ---- |
| `id`                         | 材料唯一 ID |
| `display_name`               | 显示名称 |
| `description`                | 描述 Lore |
| `item`                       | CoreLib 物品来源写法 |
| `role`                       | 材料角色 |
| `success_bonus`              | 成功率加成 |
| `success_cap`                | 该材料自己的成功率封顶 |
| `protection_min_target_star` | 保护材从哪个目标星级开始生效 |
| `required_from_target_star`  | 突破材从哪个目标星级开始必需 |
| `crack_remove`               | 裂痕清除材料每次消除多少裂痕 |

### 材料角色

| 角色            | 说明 |
| --------------- | ---- |
| `BASE`          | 每次强化都必须放入的基础材料 |
| `SUPPORT`       | 可选，提高成功率 |
| `PROTECTION`    | 可选，满足条件时防掉星 |
| `BREAKTHROUGH`  | 高段强化必需材料 |
| `CLEANSE`       | 用于清除裂痕 |

### 材料示例

```yaml
id: "support_catalyst"
display_name: "<yellow>辅助催化剂</yellow>"
item: "gunpowder"
role: "SUPPORT"
success_bonus: 8.0
success_cap: 90.0
```

### 当前内置材料

| 材料 ID                          | 角色           | 默认作用 |
| -------------------------------- | -------------- | -------- |
| `base_catalyst`                  | `BASE`         | 每次强化必需基础材料 |
| `support_catalyst`               | `SUPPORT`      | 固定提高成功率 |
| `protection_catalyst`            | `PROTECTION`   | `+6` 起防掉星 |
| `breakthrough_catalyst_basic`    | `BREAKTHROUGH` | `+8`、`+9` 所需突破材 |
| `breakthrough_catalyst_advanced` | `BREAKTHROUGH` | `+10` 及以上所需突破材 |
| `cleanse_catalyst`               | `CLEANSE`      | 每次去除 `1` 层裂痕 |

---

## 4. 配置设计建议

- 画像只负责“成长线”，不要把来源识别逻辑硬写在画像里。
- 规则优先做准入与分类，不要在一条规则里同时塞太多模糊条件。
- 材料角色尽量保持单一职责，避免一个材料同时承担太多效果。
- 如果你已经重做了 Attribute 属性 ID，请先同步更新 `profiles/`，再去调成功率和经济数值。
- 如果你希望保留纯展示型强化路线，可以参考 `generic_visual` 只写里程碑和 Lore，不写战斗属性。
