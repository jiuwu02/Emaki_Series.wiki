# EmakiSkills

`EmakiSkills` 是当前仓库中的主动技能模块，负责把“装备解锁技能 -> 玩家装配到技能槽 -> 绑定触发器 -> 进入施法模式 -> 交给 MythicMobs 执行技能”串成一条完整链路。它本身不负责写技能效果，而是负责技能管理层、触发层和施法控制层。

## 模块定位

| 项目 | 当前值 |
| ---- | ---- |
| 插件名 | `EmakiSkills` |
| 插件版本 | `1.0.0` |
| 主类 | `emaki.jiuwu.craft.skills.EmakiSkillsPlugin` |
| 主命令 | `/emakiskills` |
| 命令别名 | `/eskills` |
| 硬依赖 | `EmakiCoreLib` |
| 软依赖 | `MythicMobs`、`EmakiAttribute`、`PlaceholderAPI` |
| 主配置版本 | `config.yml -> config_version = 1.0.0` |

## 当前 Skills 的六个核心结论

### 1. 技能效果本身不写在 EmakiSkills 里

`EmakiSkills` 负责的是：

- 技能槽位
- 装配与卸下
- 触发器绑定
- 施法模式
- 冷却与资源检查
- 成功时调用 MythicMobs

真正的技能效果仍然由 MythicMobs 技能定义负责。

### 2. 当前解锁池不是“后台发技能”，而是“从装备和外部提供者收集”

当前源码内建的技能来源只有一条主线：

- 扫描玩家主手、副手、头盔、胸甲、护腿、靴子

额外还预留了：

- `SkillSourceRegistry`

给其他模块或二开提供自定义解锁来源。但当前模块自身没有“give skill”这类内置发技能命令。

### 3. GUI 负责装配和绑定，不负责实际施法

玩家当前会在 GUI 里做的事主要是：

- 查看已解锁技能池
- 自动装配到第一个空槽
- 卸下槽位技能
- 给槽位改触发器
- 切换施法模式

真正施法发生在玩家进入施法模式之后，通过左键、右键、Q、数字键等事件触发。

### 4. `cast_mode.entry_key` 当前只是配置字段，不是已落地的按键监听

`config.yml` 里有：

```yaml
cast_mode:
  entry_key: "auto"
```

但当前运行时没有专门监听 G / F 键去进入施法模式。当前稳定可用的入口是：

- `/emakiskills castmode on|off|toggle`
- 技能 GUI 里的施法模式按钮

### 5. EmakiAttribute 桥接已经改成接口服务模式

当前 EA 桥接不是反射对方内部类，而是通过 `Bukkit ServicesManager` 获取 `EmakiAttributeBridge` 接口服务。这让软依赖边界更清楚，也更适合后续维护。

### 6. 本地资源定义已经有格式，但当前还不是完整生产态资源系统

`resources/*.yml` 会被加载，技能也能声明 `LOCAL_RESOURCE` 消耗；但当前源码没有：

- 自动初始化玩家本地资源默认值
- 自动资源恢复循环

所以目前更稳妥的正式用法，通常还是优先接 `EmakiAttribute` 的 `ea-resource` 或 `ea-attribute-check`。

## 当前玩家入口

| 入口 | 作用 |
| ---- | ---- |
| `/emakiskills` 或 `/emakiskills help` | 查看帮助 |
| `/emakiskills gui` | 打开技能 GUI |
| `/emakiskills castmode on|off|toggle` | 切换施法模式 |
| 技能 GUI | 装配技能、改触发器、切换施法模式 |
| 触发器事件 | 在施法模式下触发实际施法 |

## 当前管理员入口

| 子命令 | 作用 |
| ---- | ---- |
| `/emakiskills reload` | 重载配置、语言、技能、资源、GUI、触发器 |
| `/emakiskills debug [player]` | 查看玩家调试状态与桥接状态 |
| `/emakiskills inspect [player]` | 查看玩家每个技能槽位的绑定情况 |
| `/emakiskills clearslot <player> <slot>` | 清除指定槽位 |
| `/emakiskills resync [player]` | 重新校验玩家绑定与当前解锁池 |

## 默认资源目录

```text
plugins/EmakiSkills/
├── config.yml
├── gui/
│   ├── skills_gui.yml
│   └── trigger_select_gui.yml
├── lang/
│   └── zh_CN.yml
├── skills/
│   └── example_fireball.yml
├── resources/
│   └── example_mana.yml
└── data/
```

> [!IMPORTANT]
> 当前包内只自带“技能格式示例”和“资源格式示例”。其中 `example_fireball.yml` 只声明了 Mythic 映射 `ExampleFireball`，并不会自动帮你在 MythicMobs 里创建同名技能。

## 当前运行时结构

```mermaid
graph TD
    equipment["装备 PDC / Lore"] --> unlock["解锁池收集"]
    provider["外部 SkillSourceProvider"] --> unlock
    unlock --> gui["技能 GUI"]
    gui --> bind["技能槽 / 触发器绑定"]
    command["命令切换施法模式"] --> mode["施法模式"]
    gui --> mode
    bind --> trigger["左键 / 右键 / Q / 数字键"]
    mode --> trigger
    trigger --> cast["CastAttemptService"]
    cast -.-> ea["EmakiAttributeBridge"]
    cast --> mythic["MythicBridge -> MythicMobs"]
```

## 当前模块最值得先理解的三件事

### 1. 当前技能池排序不是按 `sort_order`

虽然 `skills/*.yml` 里已经有 `ui_category` 和 `sort_order` 字段，但当前 GUI 里的技能池顺序主要来自解锁收集顺序：

1. 先扫装备槽
2. 再按外部 provider 优先级收集
3. 按 `skillId` 去重，保留首次出现

所以目前不要把 `sort_order` 当成已经落地的前端排序字段。

### 2. 当前槽位装配是“自动找第一个空槽”

玩家点击技能池条目时，当前逻辑不会先让你挑目标槽位；它会直接：

1. 检查该技能是否已经装备
2. 找到第一个空槽
3. 装到那个槽里

### 3. 施法时会接管原始交互

当且仅当满足以下条件时，原始点击 / Q / 数字键行为会被取消，并改成技能施法：

1. 玩家当前处于施法模式
2. 该触发器处于启用状态
3. 玩家某个槽位绑定了这个触发器

否则原始交互会正常放行。

## 文档导航

- [安装说明](./EmakiSkills-Installation.md)
- [命令与权限](./EmakiSkills-Commands-and-Permissions.md)
- [技能系统](./EmakiSkills-Skill-System.md)
- [资源与消耗](./EmakiSkills-Resources-and-Costs.md)
- [GUI 与触发器](./EmakiSkills-GUI-and-Triggers.md)
- [常见问题](./EmakiSkills-FAQ.md)
- [实现附录](./EmakiSkills-Implementation-Spec.md)
