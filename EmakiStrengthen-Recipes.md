# EmakiStrengthen 强化配方

本页说明 Strengthen 的核心配置结构：`recipes/` 目录下的强化配方文件。

每个配方文件将匹配规则、星级成长、材料需求、经济配置和展示模板整合在一起，不再需要分开管理画像、规则和材料。

---

## 配方文件结构

配方文件存放在 `recipes/` 目录下，每个 `.yml` 文件定义一条完整的强化成长线。

### 顶层字段

| 字段            | 必填 | 说明                                       |
| --------------- | ---- | ------------------------------------------ |
| `id`            | ✅    | 配方唯一 ID                                |
| `display_name`  | ✅    | 配方显示名（支持 MiniMessage）             |
| `gui_template`  | ❌    | 使用的 GUI 模板 ID                         |
| `economy`       | ❌    | 经济配置                                   |
| `limits`        | ❌    | 上限配置                                   |
| `success_rates` | ❌    | 覆盖全局成功率（按星级）                   |
| `match`         | ✅    | 物品匹配规则                               |
| `stat_lines`    | ❌    | 属性展示模板                               |
| `stars`         | ✅    | 每个目标星级的配置                         |

### 完整示例

```yaml
id: "weapon_physical"
display_name: "<gold>物理武器强化</gold>"
gui_template: "strengthen_gui"

economy:
  enabled: true
  currencies:
    - provider: "vault"
      currency_id: ""
      base_cost: 320
      cost_formula: "{base_cost} * {star}"
      display_name: "<gold>金币</gold>"

limits:
  max_star: 12
  max_temper: 4
  temper_chance_bonus_per_level: 5.0
  success_chance_cap: 90.0

match:
  slot_groups: ["weapon"]

stat_lines:
  physical_attack:
    template: "<gray>物理伤害: <gold>{sign}{value}</gold></gray>"
    lore_operations:
      - type: "lore_search_insert"
        anchor: "强化等级"
        position: "below"
      - type: "lore_append"

stars:
  1:
    stats: { physical_attack: 4 }
    materials:
      - item: "copper_ingot"
        amount: 1
      - item: "gunpowder"
        amount: 2
  5:
    name: "<gold>暴击率提升</gold>"
    stats: { physical_attack: 6, physical_crit_rate: 2 }
    materials:
      - item: "copper_ingot"
        amount: 3
      - item: "gunpowder"
        amount: 6
      - item: "gold_nugget"
        amount: -1
        optional: true
        protection: true
    presentation:
      - "<gray>强化达到 +5 后，物理武器会额外提供暴击率。</gray>"
    success_actions:
      - 'sendmessage text="<gold>强化达到 +5，解锁额外物理暴击率。</gold>"'
      - "playsound sound=minecraft:block.anvil.use volume=1 pitch=1.15"
```

---

## 1. 匹配规则 `match`

匹配规则决定一件物品最终命中哪条配方。

### 支持字段

| 字段             | 说明                                       |
| ---------------- | ------------------------------------------ |
| `source_types`   | 物品来源类型白名单                         |
| `source_ids`     | 物品来源 ID 白名单                         |
| `source_patterns`| 对来源简写做正则匹配                       |
| `slot_groups`    | 槽位组限制，如 `weapon`、`armor`、`offhand` |
| `lore_contains`  | Lore 中必须包含的片段                       |
| `stats_any`      | 属性痕迹任意命中一项即可                   |

### 匹配示例

```yaml
match:
  slot_groups: ["weapon"]
  lore_contains: ["法术伤害"]
  stats_any: ["spell_attack"]
```

### 配方命中顺序

系统按以下顺序解析配方：

1. 物品上已存储的显式配方 ID
2. `recipes/` 中按文件名字典序加载后的配方逐一匹配
3. 代码内置启发式回退

如果所有配方的 `match` 都没命中，会按装备槽位和 Lore / 属性痕迹回退到默认配方。

---

## 2. 经济配置 `economy`

每个配方可以独立配置经济花费，支持多货币。

### 字段说明

| 字段                  | 必填 | 说明                                     |
| --------------------- | ---- | ---------------------------------------- |
| `enabled`             | ✅    | 是否启用经济花费                         |
| `currencies`          | ❌    | 货币列表（可配置多种货币同时扣除）       |

### CurrencyEntry 字段

| 字段           | 必填 | 说明                                           |
| -------------- | ---- | ---------------------------------------------- |
| `provider`     | ✅    | 经济提供者（`vault` 或 `coinsengine`）         |
| `currency_id`  | ❌    | 货币 ID（CoinsEngine 时必填）                  |
| `base_cost`    | ✅    | 基础花费                                       |
| `cost_formula` | ❌    | 花费公式，默认 `{base_cost}`                   |
| `display_name` | ❌    | 货币显示名                                     |

### 公式可用变量

| 变量           | 说明         |
| -------------- | ------------ |
| `{base_cost}`  | 基础花费     |
| `{star}`       | 目标星级     |

### 示例

```yaml
economy:
  enabled: true
  currencies:
    - provider: "vault"
      currency_id: ""
      base_cost: 320
      cost_formula: "{base_cost} * {star}"
      display_name: "<gold>金币</gold>"
```

---

## 3. 上限配置 `limits`

每个配方可以独立配置上限参数。

| 字段                          | 默认值 | 说明                       |
| ----------------------------- | ------ | -------------------------- |
| `max_star`                    | 12     | 最大星级                   |
| `max_temper`                  | 4      | 最大锻印层数               |
| `temper_chance_bonus_per_level` | 5.0  | 每层锻印提供的成功率加成   |
| `success_chance_cap`          | 90.0   | 成功率上限                 |

---

## 4. 成功率覆盖 `success_rates`

配方可以覆盖 `config.yml` 中的全局成功率。只需列出需要覆盖的星级：

```yaml
success_rates:
  10: 20.0
  11: 12.0
  12: 6.0
```

未列出的星级会使用全局配置中的成功率。

---

## 5. 属性展示模板 `stat_lines`

`stat_lines` 定义了强化属性在 Lore 中的展示方式。

### 字段说明

| 字段              | 必填 | 说明                                     |
| ----------------- | ---- | ---------------------------------------- |
| `template`        | ✅    | 展示模板（支持 `{sign}`、`{value}` 变量） |
| `lore_operations` | ❌    | Lore 写入操作列表                        |
| `name_operations` | ❌    | 物品名称修改操作列表                     |

### 可用模板变量

| 变量      | 说明                                     |
| --------- | ---------------------------------------- |
| `{sign}`  | 正号 `+` 或空字符串                      |
| `{value}` | 格式化后的属性值                         |

### Lore 操作类型

| 类型                  | 说明                                       |
| --------------------- | ------------------------------------------ |
| `lore_search_insert`  | 在指定锚点文本的上方或下方插入             |
| `lore_append`         | 追加到 Lore 末尾                           |

### 示例

```yaml
stat_lines:
  physical_attack:
    template: "<gray>物理伤害: <gold>{sign}{value}</gold></gray>"
    lore_operations:
      - type: "lore_search_insert"
        anchor: "强化等级"
        position: "below"
      - type: "lore_append"
  physical_crit_rate:
    template: "<gray>物理暴击率: <gold>{sign}{value}</gold></gray>"
    lore_operations:
      - type: "lore_append"
```

---

## 6. 星级配置 `stars`

`stars` 是配方的核心，定义每个目标星级的属性增量、材料需求和里程碑表现。

### StarStage 字段

| 字段              | 必填 | 说明                                       |
| ----------------- | ---- | ------------------------------------------ |
| `stats`           | ❌    | 本星级新增的属性（属性ID: 增量值）         |
| `materials`       | ❌    | 本星级需要的材料列表                       |
| `name`            | ❌    | 里程碑名称（支持 MiniMessage）             |
| `presentation`    | ❌    | 里程碑说明 Lore 列表                       |
| `success_actions` | ❌    | 成功时执行的 CoreLib 动作链                |
| `failure_actions` | ❌    | 失败时执行的 CoreLib 动作链                |
| `economy_override`| ❌    | 本星级的经济覆盖                           |

### `stars` 的含义

`stars.<n>.stats` 表示"升到目标星级 `n` 时"新增的属性。

系统最终会把 `1..currentStar` 的所有星级增量累加起来，再叠加已达成里程碑属性。

### 材料字段 (StarStageMaterial)

| 字段           | 必填 | 说明                                       |
| -------------- | ---- | ------------------------------------------ |
| `item`         | ✅    | CoreLib 物品来源写法                       |
| `amount`       | ✅    | 数量（`-1` 表示从背包中尽可能消耗）        |
| `optional`     | ❌    | 是否为可选材料（默认 `false`）             |
| `protection`   | ❌    | 是否为保护材料（默认 `false`）             |
| `temper_boost` | ❌    | 该材料额外提供的锻印成功率加成             |

### 里程碑示例

```yaml
stars:
  5:
    name: "<gold>暴击率提升</gold>"
    stats: { physical_attack: 6, physical_crit_rate: 2 }
    materials:
      - item: "copper_ingot"
        amount: 3
      - item: "gunpowder"
        amount: 6
      - item: "gold_nugget"
        amount: -1
        optional: true
        protection: true
    presentation:
      - "<gray>强化达到 +5 后，物理武器会额外提供暴击率。</gray>"
    success_actions:
      - 'sendmessage text="<gold>强化达到 +5，解锁额外物理暴击率。</gold>"'
      - "playsound sound=minecraft:block.anvil.use volume=1 pitch=1.15"
  8:
    name: "<gold>伤害提升</gold>"
    stats: { physical_attack: 9, physical_damage_bonus: 4 }
    materials:
      - item: "copper_ingot"
        amount: 6
      - item: "gunpowder"
        amount: 12
      - item: "paper"
        amount: 2
      - item: "gold_nugget"
        amount: -1
        optional: true
        protection: true
    presentation:
      - "<gray>强化达到 +8 后，物理武器会额外提供增伤。</gray>"
    success_actions:
      - 'sendtitle title="<gold><bold>+8 物理增伤提升</bold></gold>" subtitle="<yellow>额外增伤已解锁</yellow>"'
      - "playsound sound=minecraft:entity.player.levelup volume=1.1 pitch=1.2"
```

---

## 7. 当前内置配方

| 配方 ID             | 用途         | 主要匹配条件           |
| ------------------- | ------------ | ---------------------- |
| `weapon_physical`   | 物理武器成长线 | `slot_group: weapon` |
| `weapon_spell`      | 法术武器成长线 | Lore 或属性含法术痕迹 |
| `weapon_projectile` | 投射物武器成长线 | Lore 或属性含投射物痕迹 |
| `armor_guard`       | 防具成长线   | `slot_group: armor`    |
| `offhand_focus`     | 副手成长线   | `slot_group: offhand`  |
| `generic_visual`    | 纯展示 / 收藏向成长线 | 无战斗属性 |

---

## 8. 配置设计建议

- 配方只负责"成长线"，匹配规则尽量简洁，不要在一条规则里同时塞太多模糊条件。
- 材料角色通过 `optional` 和 `protection` 标记区分，保持单一职责。
- 如果你已经重做了 Attribute 属性 ID，请先同步更新配方中的 `stats`，再去调成功率和经济数值。
- 如果你希望保留纯展示型强化路线，可以参考 `generic_visual` 只写里程碑和 Lore，不写战斗属性。
- 使用 `success_actions` 和 `failure_actions` 为关键星级添加反馈效果，而不是在外部重复监听。
