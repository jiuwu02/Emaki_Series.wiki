# EmakiSkills 实现附录

本页是 `EmakiSkills` 的技术附录，重点记录当前实现已经落地的结构、桥接方式和已知保留位。它不是给服主的第一阅读入口；如果你先关心怎么用，建议先看 [EmakiSkills](./EmakiSkills.md)。

## 当前版本范围

当前源码已经实现的核心能力包括：

- 技能定义与本地资源定义按目录 YAML 加载
- 六个装备槽位的 Lore / PDC 技能来源扫描
- 玩家主动槽装配、触发器绑定与 YAML 持久化
- 施法模式切换、触发事件分发、独立冷却 / 公冷 / 强制延迟
- 本地资源、EA 资源与 EA 属性门槛检查
- MythicMobs 技能释放桥接
- ActionBar 状态反馈
- GUI 装配与触发器选择界面
- `/emakiskills gui|castmode|reload|inspect|debug|clearslot|resync`

## 当前运行时组件

```mermaid
graph TD
    config["config.yml / lang / gui / skills / resources"] --> lifecycle["SkillsLifecycleCoordinator"]
    lifecycle --> registry["SkillDefinitionLoader / TriggerRegistry / GuiTemplateLoader"]
    lifecycle --> state["PlayerSkillDataStore / PlayerSkillStateService"]
    lifecycle --> cast["CastAttemptService"]
    lifecycle --> gui["SkillsGuiService"]
    state --> cast
    registry --> cast
    registry --> gui
    gui --> state
    cast --> mythic["MythicBridge"]
    cast -.-> ea["EaBridge"]
```

## 桥接方式已经改为两条不同路线

### EmakiAttribute 桥接

当前 `EaBridge` 不再靠对方内部类名做反射。它走的是：

1. 依赖 `EmakiCoreLib` 中公开的 `EmakiAttributeBridge` 接口
2. 通过 `Bukkit.getServicesManager().getRegistration(EmakiAttributeBridge.class)` 取服务
3. 由 `EmakiAttributePlugin` 在启动时注册 `ServiceBackedEmakiAttributeBridge`

这意味着当前 EA 侧的接入边界已经是稳定接口，而不是“猜对方实现类长什么样”。

### MythicMobs 桥接

当前 `MythicBridge` 仍然是直接使用 MythicBukkit API 类：

- `MythicBukkit.inst().getAPIHelper()`
- `getSkillManager().getSkill(...)`

所以它的退化方式是“插件缺失时整体关闭”，不是通过 Bukkit 服务接口抽象出来。

## 技能来源当前怎么收集

当前解锁池来自两部分：

1. `EquipmentSkillCollector`
   从主手、副手、头盔、胸甲、护腿、靴子扫描技能
2. `SkillSourceRegistry`
   收集外部注册的 `SkillSourceProvider`

然后 `SkillRegistryService.collectUnlockedSkills(...)` 会按收集顺序去重：

- 以 `skillId` 去重
- 保留第一条命中的来源

## 装备扫描的两个真实入口

### 1. PDC

当前固定读取的键是：

```text
namespace = emaki_skills
key       = item.skills.ids
```

值格式为以分号分隔的技能 ID，例如：

```text
fireball;ice_blast;dash
```

### 2. Lore 别名

如果物品 Lore 中包含某个技能定义的 `lore_aliases` 任一条目，也会解锁该技能。

匹配前会做两步清洗：

- 去掉 MiniMessage 标签
- 规范空白字符

## 当前实现里已经加载、但尚未落到下游行为的字段

下面这些字段当前会被读取进模型，但在本轮源码里还看不到真正消费它们的运行时逻辑：

- `config.yml -> cast_mode.entry_key`
- `skills/*.yml -> pdc_skill_id`
- `skills/*.yml -> ui_category`
- `skills/*.yml -> sort_order`
- `resources/*.yml -> default_current`
- `resources/*.yml -> regen_amount`
- `resources/*.yml -> regen_interval_ticks`
- `resources/*.yml -> clamp_min`
- `resources/*.yml -> clamp_max`

这几个点的具体含义是：

- `entry_key` 当前只是配置语义，源码里没有真正的 G / F 键切换监听。
- `pdc_skill_id` 当前不会替代 `id` 去参与装备扫描；PDC 收集器直接读物品里的原始技能 ID 字符串。
- `ui_category` 与 `sort_order` 当前没有参与技能池分组或排序。
- 本地资源定义虽然会被加载，但当前没有自动初始化玩家默认值，也没有独立的回蓝 / 回能定时服务。

## 本地资源为什么现在更像“预留结构”

当前 `LocalResourceDefinitionLoader` 会加载资源定义，`PlayerSkillDataStore` 也会保存 `local_resources`，但问题在于：

1. 新玩家默认档案不会自动按 `default_current` 填充本地资源
2. 当前没有任何服务按 `regen_amount` / `regen_interval_ticks` 做自动恢复
3. `CastAttemptService` 检查 `LOCAL_RESOURCE` 时，只看玩家档案里是否已有这条状态

因此在当前版本里，如果你完全依赖 `LOCAL_RESOURCE`：

- 没有外部代码先写入玩家资源状态
- 或没有手动修改玩家数据文件

那技能通常会直接因为资源状态不存在而判失败。

## 触发器系统的实际边界

当前真正注册到 Bukkit 事件的触发来源只有三类：

- 交互触发：左键 / 右键 / Shift + 左键 / Shift + 右键
- 丢弃触发：`Q`
- 物品栏切换触发：数字键 `1-9`

也就是说：

- 当前没有 G / F 专门监听器
- 当前没有滚轮切换、双击、长按之类扩展触发器
- 触发器 GUI 里展示的是启用中的定义，不代表每个配置字段都已有完整行为实现

## 技能池 GUI 的几个实现细节

当前 `SkillsGuiHandler` 有几个很容易被文档写错的点：

1. 点击技能池条目时，不会让玩家先选择目标槽位。
2. 当前逻辑会自动寻找“第一个空槽”进行装配。
3. Shift 点击已装配槽位时，会打开触发器选择 GUI。
4. 普通点击已装配槽位时，会直接卸下技能。

## 软依赖退化当前怎么走

### 缺少 MythicMobs

- 模块仍可启动
- GUI、技能槽、触发器、ActionBar 都还能工作
- 但技能实际释放会在 Mythic 检查阶段失败

### 缺少 EmakiAttribute

- 模块仍可启动
- `EA_RESOURCE` 与 `EA_ATTRIBUTE_CHECK` 当前会直接视为通过
- 成功施法后的 EA 资源扣除会被跳过

这是一种“保证插件能跑”的退化，而不是“数值语义保持完全一致”的退化。

## 适合二开时优先看的源码入口

- `EmakiSkillsPlugin`
- `SkillsLifecycleCoordinator`
- `SkillsCommandRouter`
- `SkillDefinitionLoader`
- `LocalResourceDefinitionLoader`
- `PlayerSkillStateService`
- `CastAttemptService`
- `SkillsGuiService`
- `EaBridge`
- `MythicBridge`

## 对应使用文档

- [EmakiSkills](./EmakiSkills.md)
- [EmakiSkills-Installation](./EmakiSkills-Installation.md)
- [EmakiSkills-Commands-and-Permissions](./EmakiSkills-Commands-and-Permissions.md)
- [EmakiSkills-Skill-System](./EmakiSkills-Skill-System.md)
- [EmakiSkills-Resources-and-Costs](./EmakiSkills-Resources-and-Costs.md)
- [EmakiSkills-GUI-and-Triggers](./EmakiSkills-GUI-and-Triggers.md)
- [EmakiSkills-FAQ](./EmakiSkills-FAQ.md)
