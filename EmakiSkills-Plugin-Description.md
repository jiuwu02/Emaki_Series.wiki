# EmakiSkills 插件描述

本页不是面向开发者的实现说明，而是给资源发布页、论坛介绍帖、整合包说明页准备的描述文案。内容只依据当前 `EmakiSkills 1.0.0` 的源码、`plugin.yml`、默认配置和现有 Wiki 编写，尽量做到“能宣传，但不夸大”。

## 标题建议

- `EmakiSkills - 面向 RPG 服务器的主动技能槽位与触发施法插件`
- `EmakiSkills - 技能解锁、技能槽位、触发器与 MythicMobs 联动`
- `EmakiSkills - 轻量主动技能管理层，适配 MythicMobs 与 EmakiAttribute`

## 短描述

`EmakiSkills` 是一个面向 `Spigot 1.21+` 的主动技能管理插件，负责技能解锁、技能槽位、触发器绑定、施法模式、冷却控制，以及与 `MythicMobs`、`EmakiAttribute` 的协作。它不负责技能效果本体，而是把“技能管理层”和“技能释放层”清晰拆开，适合做 RPG 服务器中的武器主动技、职业技能、装备附带技能和流派技能系统。

## 超短摘要

- 一个专门负责“技能槽位 + 触发器 + 施法控制”的主动技能插件。
- 适合把装备解锁技能、玩家技能栏和 MythicMobs 技能释放串成一整套流程。
- 需要 `EmakiCoreLib`，推荐搭配 `MythicMobs`，可选接入 `EmakiAttribute` 做法力或属性门槛。

## 资源页正文

`EmakiSkills` 的定位不是再做一套技能效果编辑器，而是把主动技能系统里最容易越写越乱的那一层单独收住：玩家从哪里解锁技能、技能怎么装到槽位、技能如何绑定按键、什么时候进入施法模式、冷却和资源什么时候检查、实际释放时怎么和外部技能生态对接。

在当前版本里，玩家可以从装备中解锁技能，把技能装入技能槽，再为每个槽位绑定触发器。进入施法模式后，玩家的左键、右键、Shift 组合键、Q 键和数字键就可以被映射为主动技能输入。插件会在施法前依次检查技能是否仍然解锁、触发器是否有效、独立冷却、公冷、强制施法延迟，以及资源或属性门槛；全部通过后，再把真正的技能释放交给 `MythicMobs`。

这意味着你可以把 `EmakiSkills` 当成一层清晰的“技能控制中枢”：技能来源交给装备或其他模块，技能效果交给 `MythicMobs`，法力或属性门槛交给 `EmakiAttribute`，而槽位、触发器、施法模式、玩家档案和施法流程由 `EmakiSkills` 统一处理。对于想做职业流派、武器主动技、饰品技能、套装技能或副本专属技能的服务器来说，这种拆分会比把所有逻辑都堆进一个配置文件更容易维护。

## 核心特色

- 支持从装备 `PDC / Lore` 收集玩家已解锁技能，也预留了外部技能来源提供者接口。
- 提供技能 GUI，可用于查看技能池、自动装配技能、卸下技能和绑定触发器。
- 提供独立技能槽位系统，默认 3 个槽位，可通过配置扩展。
- 支持 `左键`、`右键`、`Shift + 左键`、`Shift + 右键`、`Q 键`、`数字键 1-9` 等触发方式。
- 支持独立冷却、公共冷却和全局施法延迟，方便控制技能节奏。
- 可接入 `MythicMobs`，将技能释放交给成熟的技能效果生态处理。
- 可接入 `EmakiAttribute`，用于法力消耗、资源门槛、属性值检查等战斗限制。
- 提供 ActionBar 施法模式显示，可让玩家直观看到当前槽位和延迟状态。
- 玩家技能档案按 YAML 存储，便于排查、迁移和二次扩展。
- `EmakiAttribute` 侧桥接采用服务接口模式，不依赖反射对方内部实现，后续维护更稳定。

## 适合的服务器场景

- 武器附带主动技能的 RPG 服务器
- 无职业，但强调构筑和装备流派的服务器
- 希望把技能效果放在 `MythicMobs`，但又想要一套独立技能栏与触发器系统的服务器
- 需要装备解锁技能、套装解锁技能、掉落物品解锁技能的成长玩法
- 已经使用 `EmakiAttribute`，想把法力、精力、怒气等资源接入主动技能施法成本

## 依赖与运行环境

| 项目 | 当前要求 |
| ---- | ---- |
| Java | `21` |
| 服务端 | `Spigot 1.21+` |
| 硬依赖 | `EmakiCoreLib` |
| 推荐软依赖 | `MythicMobs` |
| 可选软依赖 | `EmakiAttribute`、`PlaceholderAPI` |

### 依赖说明

- 没有 `EmakiCoreLib`，插件无法启动。
- 没有 `MythicMobs`，插件依然能启动，也能管理技能槽和触发器，但技能效果本体无法真正释放。
- 没有 `EmakiAttribute`，插件依然能启动，但 EA 资源和属性门槛会退化为不生效的状态。
- `PlaceholderAPI` 当前在模块内仅声明为软依赖，不建议在资源页把它写成核心卖点。

## 当前版本已经实现的能力

- `/emakiskills`、`/eskills` 主命令
- 技能 GUI 与触发器选择 GUI
- 技能槽位装配 / 卸下
- 施法模式开关
- 技能冷却、公冷、强制施法延迟
- 技能来源收集与重同步
- MythicMobs 技能映射释放
- EmakiAttribute 资源 / 属性检查
- 本地资源定义格式与玩家技能档案保存

## 当前版本需要提前说明的边界

- `EmakiSkills` 不是技能效果编辑器，技能效果本体仍然需要在 `MythicMobs` 中编写。
- 当前稳定的施法模式入口是命令和 GUI，`cast_mode.entry_key` 的专用热键监听还没有正式落地。
- 本地资源定义文件已经有格式，但默认的玩家资源初始化和自动恢复逻辑目前还不完整；如果你要快速上线正式服，更推荐直接接入 `EmakiAttribute` 的资源系统。
- 技能池当前主要按技能来源收集顺序展示，而不是完全按 `sort_order` 排序。

## 安装后的玩家体验

1. 玩家从装备或其他来源解锁技能。
2. 玩家打开技能 GUI 查看当前技能池。
3. 玩家把技能装到空槽里。
4. 玩家为槽位绑定触发器。
5. 玩家通过命令或 GUI 进入施法模式。
6. 玩家通过左键、右键、Q 或数字键触发技能。
7. 插件完成检查后，将真正的效果释放交给 `MythicMobs`。

## 如果你打算这样宣传，会比较贴近实际

### 推荐说法

- `EmakiSkills 负责主动技能的管理层，不和技能效果本体耦死。`
- `你可以继续使用 MythicMobs 写技能效果，同时用 EmakiSkills 管理技能栏、触发器和施法流程。`
- `如果你已经在用 EmakiAttribute，EmakiSkills 可以直接接入 mana 等资源做施法消耗。`

### 不建议的说法

- `自带完整技能效果编辑器`
- `自带完整法力系统并自动回蓝`
- `已经支持 G / F 热键无缝切换施法模式`

## 可直接复制的发布正文

```markdown
EmakiSkills 是一个面向 Spigot 1.21+ 的主动技能管理插件，专门用于处理技能解锁、技能槽位、触发器绑定、施法模式、冷却控制，以及与 MythicMobs / EmakiAttribute 的联动。

它的设计目标不是取代 MythicMobs 这类技能效果生态，而是把“技能管理层”从“技能效果层”中拆出来。你可以继续用 MythicMobs 编写实际技能效果，再交给 EmakiSkills 负责玩家解锁、技能装配、按键触发、施法前检查和玩家档案管理。

当前版本支持：

- 从装备 PDC / Lore 收集玩家已解锁技能
- 技能 GUI 与触发器选择 GUI
- 技能槽位装配与卸下
- 左键、右键、Shift 组合、Q 键、数字键 1-9 等触发方式
- 独立冷却、公冷和全局施法延迟
- MythicMobs 技能释放桥接
- EmakiAttribute 资源与属性门槛桥接

EmakiSkills 很适合用来做武器主动技、职业技能、装备附带技能、套装技能和构筑型 RPG 服务器的技能栏系统。

依赖方面，EmakiSkills 需要 EmakiCoreLib 才能运行；推荐同时安装 MythicMobs 以获得真正的技能释放能力；如果你希望技能消耗接入 mana 等战斗资源，也可以额外安装 EmakiAttribute。
```

## 相关文档

- [EmakiSkills](./EmakiSkills.md)
- [EmakiSkills-Installation](./EmakiSkills-Installation.md)
- [EmakiSkills-Skill-System](./EmakiSkills-Skill-System.md)
- [EmakiSkills-Resources-and-Costs](./EmakiSkills-Resources-and-Costs.md)
- [EmakiSkills-GUI-and-Triggers](./EmakiSkills-GUI-and-Triggers.md)
