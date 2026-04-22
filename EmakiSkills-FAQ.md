# EmakiSkills FAQ

## 为什么我明明能打开 GUI，却放不出技能

因为当前 Skills 只负责“技能管理层”，不是技能效果实现层。

真正施法成功还要继续满足：

1. 技能定义里配置了 `mythic_skill`
2. 服务器安装了 `MythicMobs`
3. MythicMobs 里真的存在这个技能 ID

默认样例 `example_fireball.yml` 只是映射到 `ExampleFireball`，不会自动帮你创建 Mythic 技能。

## 为什么技能 GUI 里一个技能都没有

当前内建的解锁来源主要来自装备扫描：

- 主手
- 副手
- 头盔
- 胸甲
- 护腿
- 靴子

如果这些装备上既没有对应 PDC，也没有匹配到 `lore_aliases`，GUI 技能池就会是空的。

## 为什么我点击技能后，它不是让我选槽位，而是直接装上了

因为当前实现就是“自动找第一个空槽位”。

源码里点击技能池的流程是：

1. 检查技能是否已经装备
2. 找第一个空槽
3. 直接装进去

目前没有单独的“目标槽位选择步骤”。

## 为什么我改了 `cast_mode.entry_key`，游戏里还是没有 G / F 热键切换

因为当前版本还没有专门的 entry key 监听器。

这个字段现在会被配置模型读取，但当前稳定可用的切换入口仍然只有：

- `/emakiskills castmode on|off|toggle`
- 技能 GUI 里的施法模式按钮

## 为什么我的左键 / 右键 / Q / 数字键突然不像原来那样工作了

因为当你满足以下条件时，原始动作会被技能接管：

1. 你处于施法模式
2. 该触发器处于启用状态
3. 你某个技能槽位绑定了这个触发器

这时候原始事件会被取消，并改走技能施法。

## 为什么我写了 `local-resource` 的 mana，结果总是资源不足

因为当前本地资源系统还缺自动初始化与自动恢复逻辑。

当前运行时会：

- 加载 `resources/*.yml`
- 保存玩家 `local_resources`

但不会：

- 自动按 `default_current` 给新玩家创建 mana
- 自动按 `regen_amount` / `regen_interval_ticks` 回蓝

所以如果玩家数据里根本没有 `local_resources.mana.current_value`，技能就会失败。

## 为什么没装 EmakiAttribute，我的技能反而更容易放出来了

因为当前 EA 软依赖的退化方式是“直接放过检查”：

- `ea-resource` 缺桥接时直接通过
- `ea-attribute-check` 缺桥接时直接通过
- 成功施法后的 EA 扣除也会被跳过

这是一种“让插件继续能用”的退化，不是数值语义完全保持一致。

## 为什么我装备上明明写了技能名，还是不解锁

优先检查两件事：

1. 你写入的是否真的是技能 `id`，或 Lore 是否真的包含某条 `lore_aliases`
2. 物品上的文本在去掉 MiniMessage 标签和规范空白后，是否仍然能匹配那条别名

如果你走的是 PDC 路线，当前固定读取的键是：

```text
emaki_skills:item.skills.ids
```

## 玩家技能数据保存在哪里

当前保存在：

```text
plugins/EmakiSkills/data/<uuid>.yml
```

文件里会保存：

- `cast_mode_enabled`
- `bindings`
- `local_resources`
- `timing`

## 为什么我重载后有些技能槽会自己消失

因为当前重载和手动 `resync` 都会校验：

- 这个技能现在是否还在你的解锁池里

如果技能来源已经失效，比如装备换掉了、Lore 不再匹配了、PDC 被清掉了，对应槽位就会被自动清空。

## 相关页面

- [EmakiSkills-Skill-System](./EmakiSkills-Skill-System.md)
- [EmakiSkills-Resources-and-Costs](./EmakiSkills-Resources-and-Costs.md)
- [EmakiSkills-GUI-and-Triggers](./EmakiSkills-GUI-and-Triggers.md)
