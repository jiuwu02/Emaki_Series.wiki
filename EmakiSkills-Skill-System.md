# EmakiSkills 技能系统

本页只讨论当前源码里“技能是怎么定义、怎么解锁、怎么装配、怎么实际进入施法流水线”的部分。

## 当前技能系统总流程

```mermaid
flowchart TD
    equip["装备上的 PDC / Lore"] --> unlock["收集解锁技能"]
    provider["外部 SkillSourceProvider"] --> unlock
    unlock --> gui["技能 GUI 装配"]
    gui --> slot["技能槽位绑定"]
    slot --> trigger["触发器绑定"]
    trigger --> cast["CastAttemptService"]
    cast --> mythic["MythicMobs 技能释放"]
```

## 技能定义文件位置

当前技能定义目录为：

```text
plugins/EmakiSkills/skills/
```

源码默认自带一份样例：

```text
skills/example_fireball.yml
```

## 技能定义字段

当前 `SkillDefinitionLoader` 会读取以下字段：

| 字段 | 说明 |
| ---- | ---- |
| `id` | 技能唯一 ID |
| `enabled` | 是否启用；`false` 时加载器直接跳过 |
| `display_name` | 技能显示名 |
| `description` | GUI 描述行 |
| `icon_source` | GUI 图标来源，当前按原版材质解析 |
| `mythic_skill` | 对应 MythicMobs 技能 ID |
| `cooldown_ticks` | 技能独立冷却 |
| `global_cooldown_ticks` | 技能成功后触发的公冷 |
| `resource_costs` | 资源与门槛检查列表 |
| `lore_aliases` | 用于 Lore 扫描解锁的别名列表 |
| `pdc_skill_id` | 当前会加载进模型，但本轮实现未直接使用 |
| `ui_category` | 当前会加载进模型，但本轮实现未直接使用 |
| `sort_order` | 当前会加载进模型，但本轮实现未直接使用 |

## 当前默认样例

```yaml
id: fireball
display_name: "<gradient:#FF6B35:#FF4500>火球术</gradient>"
description:
  - "<gray>向前方发射一颗炽热的火球</gray>"
  - "<gray>对命中目标造成火焰伤害</gray>"
icon_source: "FIRE_CHARGE"
mythic_skill: "ExampleFireball"
cooldown_ticks: 100
global_cooldown_ticks: 20
lore_aliases:
  - "火球术"
  - "烈焰弹"
ui_category: "attack"
sort_order: 1
enabled: true
resource_costs:
  - type: "local-resource"
    target_id: "mana"
    amount: 30.0
    operation: "consume"
    failure_message: "魔力不足，需要 30 点魔力"
```

> [!IMPORTANT]
> 这份样例只是 Skills 格式示例，不包含 MythicMobs 那边的 `ExampleFireball` 技能定义。若你不在 MythicMobs 中补齐对应技能，施法会在 Mythic 检查阶段失败。

## 当前技能是怎么解锁的

### 1. 装备 PDC

`EquipmentSkillCollector` 当前固定读取：

```text
NamespacedKey("emaki_skills", "item.skills.ids")
```

它期待的值是分号分隔的技能 ID 列表，例如：

```text
fireball;dash;ice_blast
```

### 2. 装备 Lore

如果物品 Lore 中包含某个技能定义的 `lore_aliases` 任一项，也会解锁对应技能。

当前匹配逻辑会：

1. 去掉 MiniMessage 标签
2. 规范空白字符
3. 检查是否包含别名文本

### 3. 外部提供者

当前还预留了：

```text
SkillSourceRegistry
```

给二开或其他插件注册 `SkillSourceProvider`，把技能加入玩家解锁池。

## 当前解锁池的去重规则

`SkillRegistryService.collectUnlockedSkills(...)` 当前会：

1. 先收集装备来源
2. 再收集所有外部 provider
3. 以 `skillId` 去重
4. 保留第一条来源

这意味着：

- 同一个技能即使同时来自主手和头盔，GUI 里也只会出现一条
- 当前 GUI 顺序不按 `sort_order` 排，而是按收集顺序排

## 槽位装配当前怎么工作

### 槽位数量

默认来自：

```yaml
slots:
  default_count: 3
```

玩家档案加载时会按这个数量创建技能槽。

### 技能池点击行为

当前点击技能池里的技能时，源码会：

1. 检查技能是否已经装备
2. 查找第一个空槽
3. 直接装配到那个空槽

当前不会先让玩家选择“装到 1 号槽还是 2 号槽”。

### 槽位点击行为

当前已装配槽位的点击逻辑是：

- 普通点击：卸下技能
- Shift 点击：打开触发器选择 GUI

## 触发器绑定当前怎么工作

`PlayerSkillStateService.bindTrigger(...)` 当前会：

1. 检查玩家档案
2. 检查该槽是否已有技能
3. 检查目标触发器是否与其他已绑定槽位冲突
4. 通过后写入 `slotIndex + skillId + triggerId`

如果冲突，绑定会直接失败。

## 技能实际施法的检查顺序

当前 `CastAttemptService` 的顺序非常固定：

1. 玩家必须处于施法模式
2. 必须能找到该触发器绑定的槽位
3. 槽位里的 `SkillDefinition` 必须存在
4. 该技能必须仍在当前解锁池中
5. 强制全局延迟必须结束
6. 公共冷却必须结束
7. 技能独立冷却必须结束
8. 资源与门槛检查必须通过
9. `mythic_skill` 必须配置且能在 MythicMobs 中找到
10. 调用 MythicMobs 释放技能
11. 成功后再扣资源并记录冷却与延迟

## 什么情况下会自动掉技能

当前在这些时机，系统会重新校验绑定：

- `/emakiskills reload`
- `/emakiskills resync`
- 在线玩家重载后校验
- GUI 手动刷新技能池时校验

如果某个槽位里的技能已经不在当前解锁池里，它会被自动清空。

## 当前最容易写错的三个地方

1. MythicMobs 里没有对应的 `mythic_skill`，结果 GUI 正常、触发器正常，但一施法就失败。
2. 以为 `sort_order` 和 `ui_category` 已经在 GUI 生效，实际上当前还没有。
3. 以为 `pdc_skill_id` 会自动替代 `id` 参与装备匹配，实际上当前扫描器直接读装备里写入的技能 ID 字符串。

## 相关页面

- [EmakiSkills-Resources-and-Costs](./EmakiSkills-Resources-and-Costs.md)
- [EmakiSkills-GUI-and-Triggers](./EmakiSkills-GUI-and-Triggers.md)
- [EmakiSkills-FAQ](./EmakiSkills-FAQ.md)
