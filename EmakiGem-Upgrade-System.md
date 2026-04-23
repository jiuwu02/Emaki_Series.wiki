# EmakiGem 升级系统

本页说明当前 Gem 的宝石升级实现，包括：

- 玩家默认 GUI 流程
- 升级配置字段
- 成功率优先级
- 失败惩罚优先级
- GUI 材料与背包回退的差异

## 当前玩家主流程

当前玩家默认应该这样升级宝石：

1. 执行 `/emakigem gui upgrade`
2. 打开独立升级 GUI
3. 手动把目标宝石放入 `target_gem` 槽
4. 手动把升级材料放入升级 GUI 的材料槽
5. 点击确认

## 当前升级 GUI 槽位

默认模板 `gui/upgrade/default.yml` 当前关键槽位如下：

| 逻辑槽位 | 物理槽位 | 作用 |
| ---- | ---- | ---- |
| `target_gem` | `10` | 目标宝石 |
| `level_info` | `19` | 当前等级信息 |
| `material_slots` | `12`、`13`、`14`、`21`、`22`、`23` | 升级材料 |
| `preview` | `16` | 升级预览 |
| `success_rate` | `25` | 成功率展示 |
| `confirm` | `30` | 确认升级 |

## 当前一个重要实现细节

升级 GUI 默认不会从主手自动带入宝石。当前 `GemGuiService.openUpgradeFromHand(player)` 实际调用：

```text
openUpgrade(player, null)
```

所以当前用户流程必须手动把宝石放进 `target_gem` 槽。

## 当前升级配置结构

Gem 的升级数据由三层共同决定：

### 1. 全局 `config.yml`

```yaml
upgrade:
  global_success_rates:
    2: 100.0
    3: 80.0
    4: 60.0
  global_failure_penalty: "none"
```

### 2. 宝石级 `upgrade`

```yaml
upgrade:
  enabled: true
  max_level: 4
  gui_template: "upgrade/default"
  economy:
    currencies: []
  success_rates:
    2: 100.0
    3: 80.0
  failure_penalty: "none"
  levels: {}
```

### 3. 等级级 `levels.<N>`

```yaml
levels:
  2:
    display_name: "<red>红宝石 II</red>"
    stats: {}
    ea_attributes: {}
    structured_presentation: {}
    materials: []
    success_rate: 100.0
    failure_actions: []
```

## 当前 `UpgradeConfig` 字段

`GemDefinition.UpgradeConfig` 当前包含：

| 字段 | 说明 |
| ---- | ---- |
| `enabled` | 是否启用升级 |
| `max_level` | 最大等级 |
| `currencies` | 宝石级默认货币 |
| `success_rates` | 宝石级默认成功率映射 |
| `gui_template` | 升级 GUI 模板 ID |
| `failure_penalty` | 宝石级默认失败惩罚 |
| `levels` | 各等级详细定义 |

## 当前 `GemUpgradeLevel` 字段

每个等级当前支持：

| 字段 | 说明 |
| ---- | ---- |
| `display_name` | 该级显示名 |
| `stats` | CoreLib 展示属性 |
| `ea_attributes` | EmakiAttribute 战斗属性 |
| `structured_presentation` | 当前推荐展示路径 |
| `success_rate` / `success_chance` | 该级显式成功率 |
| `currencies` | 该级货币覆盖 |
| `failure_penalty` | 该级失败惩罚覆盖 |
| `materials` | 升级材料 |
| `success_actions` | 成功动作 |
| `failure_actions` | 失败动作 |

## 当前升级预览判定

`GemUpgradeService.preview(...)` 当前会先检查：

1. 当前物品是否可识别为宝石实例
2. 目标等级 = 当前等级 + 1
3. `upgrade.enabled` 是否为真
4. 当前目标等级是否存在 `levels.<targetLevel>`
5. 目标等级是否未超过 `max_level`

若任一失败，升级预览直接返回不可升级。

## 当前成功率优先级

这是升级系统最重要的一条规则。

`GemUpgradeService.effectiveSuccessChance(...)` 当前的取值优先级是：

1. `levels.<N>.success_rate` 或 `levels.<N>.success_chance`
2. `upgrade.success_rates.<N>`
3. `config.yml -> upgrade.global_success_rates.<N>`
4. 都没有时回退到 `100`

### 为什么这一点很重要

如果你在 `levels.<N>` 已经显式写了 `success_rate`，那宝石级 `success_rates` 和全局配置都不会再参与该级的成功率决定。

## 当前货币优先级

当前 `effectiveCurrencies(...)` 的优先级是：

1. `levels.<N>.currencies`
2. `upgrade.economy.currencies`

如果等级级没写，就回退到宝石级默认货币。

## 当前失败惩罚优先级

`effectiveFailurePenalty(...)` 当前按以下顺序取值：

1. `levels.<N>.failure_penalty`
2. `upgrade.failure_penalty`
3. `config.yml -> upgrade.global_failure_penalty`

## 当前支持的失败惩罚

| 值 | 含义 |
| ---- | ---- |
| `none` | 不降级、不销毁 |
| `downgrade` | 降 1 级 |
| `destroy` | 销毁宝石 |

### 对独立宝石的影响

当升级的是独立宝石时：

- `destroy` -> 宝石被销毁，不会再返还
- `downgrade` -> 生成一颗低一级的新宝石，并在 GUI 关闭时返还给玩家

### 对装备内宝石的影响

底层仍保留 `upgradeEquippedGem(...)` 能力。当升级的是装备内宝石时：

- `destroy` -> 清空该槽位中的宝石实例
- `downgrade` -> 把该槽位实例降一级

## 当前 GUI 升级与服务层升级的材料行为差异

`GemUpgradeService` 当前区分两类调用方式：

### 1. GUI 材料模式

升级 GUI 会调用“只认 GUI 材料”的路径，不会从玩家背包自动补齐材料。

### 2. 服务层通用模式

底层仍保留可选的背包回退能力，方便后台逻辑、命令扩展或未来其他入口调用。

### 文档层该怎么理解

面向玩家的 Wiki 当前应始终按：

> “升级材料必须手动放入升级 GUI 材料槽”

来写。

## 当前 GUI 返还规则

升级 GUI 当前的返还规则如下：

- 升级成功时，新的高等级宝石会立即返还到玩家背包；如果背包已满则直接掉落
- 升级失败且惩罚为 `downgrade` 时，GUI 内会保留降级后的宝石，关闭 GUI 后返还给玩家
- 升级失败且惩罚为 `none` 时，GUI 内保留原宝石，关闭 GUI 后返还给玩家
- 升级失败且惩罚为 `destroy` 时，不会返还宝石

## 当前推荐展示写法

等级展示当前更推荐：

```yaml
structured_presentation:
  name_contributions:
    - slot_id: "gem.slot.{slot_index}.badge"
      position: "POSTFIX"
      order: 300
      content_template: " <red>[{display_name}]</red>"
  lore_sections:
    - section_id: "gem.slot.{slot_index}.detail"
      order: 200
      lines:
        - "<red>◆ {display_name}: 物理攻击+{physical_attack} 暴击率+{physical_crit_rate}%</red>"
```

原因：

- 可以稳定叠加到装备上的 `gem` 层
- 清理宝石层时可以整体回退
- 不会无限堆叠难以回滚的后缀文本

## 当前默认样例 `ruby_attack.yml`

默认红宝石展示了这些能力：

- 基础等级属性
- 镶嵌成本
- 取出成本
- 原样返还模式
- 升级到 `IV`
- 等级级材料、等级级货币覆盖、等级级成功率

## 当前策划建议

1. 先确定“是否允许等级级单独写成功率”，再决定把数据放在 `success_rates` 还是 `levels.<N>.success_rate`。
2. 需要做高阶等级的特殊成本时，用等级级 `currencies` 覆盖。
3. 需要做稀有宝石等级广播时，把动作写进等级级 `success_actions`。

## 相关页面

- [EmakiGem-Gem-System](./EmakiGem-Gem-System.md)
- [EmakiGem-GUI-Templates](./EmakiGem-GUI-Templates.md)
- [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
