# EmakiStrengthen FAQ

## 为什么某件装备放进去还是提示不能强化

优先检查两件事：

1. 这件物品能不能被 CoreLib 识别出有效来源
2. 它能不能命中某条可用的强化**配方**

如果来源没识别到，会报 `no_source`；如果来源存在但没有匹配到任何配方，会报 `no_recipe`。

## 为什么失败了没有碎装备

这是当前版本的明确设计。

Strengthen 走的是"掉星 + 锻印 + 复冲"的路线，而不是直接碎装或清空物品。

## 为什么锻印越高，反而感觉越容易成功

因为锻印本来就会提供成功率补正。

默认每层锻印额外提供 `+5%` 成功率（由 `limits.temper_chance_bonus_per_level` 控制），这就是它存在的核心意义之一。

## 为什么到了 +8 以后材料需求突然增加

因为默认配方中高段强化被设计成"里程碑阶段"：

- **+5 级**：解锁暴击率属性
- **+8 级**：解锁增伤属性，增加 `paper` 材料
- **+10 级**：解锁暴击伤害属性，使用 `echo_shard`
- **+12 级**：满星里程碑，解锁穿透属性，支持 `potion` 锻印加成

每个星级的材料和属性都在配方的 `stars` 字段中定义，服主可以自由调整。

## 为什么我改了配方文件却没马上生效

因为在线玩家背包里已有的强化物品需要重建。

改完 `recipes/` 或 `gui/` 下的配置后，建议直接执行：

```text
/emakistrengthen reload
```

它会重新加载资源并刷新在线玩家背包中的强化层。

## 为什么副手配方好像没有真正加成

检查你当前 `recipes/offhand_focus.yml` 里是不是还在使用已移除的属性 ID：

- ~~`skill_damage_bonus`~~
- ~~`skill_cdr`~~
- ~~`skill_crit_rate`~~

如果你的 `EmakiAttribute` 已经移除了 `skill_*` 属性，这个默认副手配方就需要你自己改成现在仍存在的属性 ID（如 `spell_attack`、`spell_crit_rate` 等）。

## 为什么我看不到 Strengthen 的独立占位符文档

因为当前版本没有独立的 Strengthen PlaceholderAPI 扩展实现。

也就是说，Strengthen 目前不是靠一套对外 PAPI 占位符来工作，而是主要通过：
- 物品装配层（Item Assembly）
- GUI 系统（显示预览信息）
- 动作系统（执行成功/失败反馈）

强化相关的占位符（如 `{star}`、`{temper}` 等）在动作系统和 GUI 模板中可用。

## 强化保护材料是如何工作的

在配方中，某些材料可以标记为保护材料：

```yaml
materials:
  - item: "minecraft:NETHER_STAR"
    amount: 1
    optional: true
    protection: true     # 放入后强化失败时防止降级
```

当前实现请这样理解：

- 保护材料通常会带 `optional: true`
- 但**只要它声明在 `stars.<N>.materials` 中，当前运行时仍会把它纳入材料校验**
- 也就是说，旧文档里“保护材料可完全不放也能正常强化”的理解已经不适用于当前实现

当玩家放入保护材料后：
- 如果强化失败，不会掉星（防止降级）
- 保护材料**会被消耗 1 个**（无论成败与否，只要触发了保护效果）
- 如果强化成功，保护材料**不会被消耗**

如果你希望真正做到“可放可不放”的额外保护机制，当前需要按源码行为重新设计，而不能继续沿用旧版说明。

## 什么是锻印加成材料

锻印加成材料是一种特殊的可选材料：

```yaml
materials:
  - item: "potion"
    amount: -1
    optional: true
    temper_boost: 1      # 放入后额外增加的锻印数
```

工作原理：
- 放入后，本次强化失败时会额外累积锻印
- 锻印越高，下次强化的成功率越高
- 适合想要快速累积锻印的玩家

同样需要注意：

- 当前实现里，这类材料如果被声明在 `stars.<N>.materials` 中，也会参与材料缺失校验
- `optional: true` 不应再被理解成“可以完全不放”

## 如何自定义强化成功率曲线

每个配方都可以定义自己的成功率：

```yaml
# 方式一：在配方内定义（覆盖全局配置）
success_rates:
  0: 100.0    # +0 → +1: 100%
  1: 95.0     # +1 → +2: 95%
  2: 90.0     # +2 → +3: 90%
  # ... 更多级别

# 方式二：使用 limits 配置递减规则
limits:
  max_star: 12
  max_temper: 4
  temper_chance_bonus_per_level: 5.0   # 每点锻印 +5%
  success_chance_cap: 90.0             # 成功率上限 90%
```

## 如何添加新的强化配方

1. 在 `EmakiStrengthen/src/main/resources/recipes/` 下创建新文件（如 `my_custom.yml`）
2. 参照现有配方结构编写配置
3. 执行 `/emakistrengthen reload` 加载新配方

最小可用的配方示例：

```yaml
id: "my_custom_recipe"
display_name: "<aqua>自定义强化</a>"
gui_template: "strengthen_gui"

economy:
  enabled: false

limits:
  max_star: 10
  max_temper: 3
  temper_chance_bonus_per_level: 5.0
  success_chance_cap: 95.0

match:
  slot_groups:
    - "weapon"

stat_lines:
  physical_attack:
    template: "<gray>攻击力: <gold>{sign}{value}</gold></gray>"
    section_id: "strengthen.stats.primary"
    section_order: 210

stars:
  1:
    stats:
      physical_attack: 5
    ea_attributes:
      physical_attack: 5.0
    materials:
      - item: "iron_ingot"
        amount: 3
  2:
    stats:
      physical_attack: 8
    ea_attributes:
      physical_attack: 8.0
    materials:
      - item: "iron_ingot"
        amount: 5
  # ... 继续定义更多星级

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
```
