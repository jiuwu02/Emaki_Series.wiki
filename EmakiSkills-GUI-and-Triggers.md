# EmakiSkills GUI 与触发器

本页只讨论 Skills 当前的两个 GUI、触发器列表、事件来源，以及“原始交互什么时候会被技能接管”。

## 当前有两个 GUI

| 模板 | 文件 | 作用 |
| ---- | ---- | ---- |
| `skills_gui` | `gui/skills_gui.yml` | 主技能界面 |
| `trigger_select_gui` | `gui/trigger_select_gui.yml` | 触发器选择界面 |

## 主技能界面当前做什么

`skills_gui.yml` 当前按现行 `CoreLib` GUI schema 声明了这些主要区域：

| 区域类型 | 默认位置 | 作用 |
| ---- | ---- | ---- |
| `active_slot` | `11`、`13`、`15` | 显示已装配技能槽 |
| `cast_mode_toggle` | `4` | 切换施法模式 |
| `refresh` | `8` | 重新校验当前技能池 |
| `skill_pool` | `28-34`、`37-43` | 展示当前已解锁技能 |
| `page_prev` | `45` | 上一页 |
| `page_info` | `49` | 当前页码 |
| `page_next` | `53` | 下一页 |
| `close` | `0` | 关闭 GUI |

## 主技能界面源码里的交互逻辑

### 技能池点击

当前点击技能池条目时，系统会：

1. 检查这项技能是不是已经装备
2. 查找第一个空槽
3. 直接装配到第一个空槽

当前不会先让玩家挑目标槽位。

### 已装配槽位点击

当前已装配槽位的交互是：

- 普通点击：卸下技能
- Shift 点击：打开触发器选择界面

### 刷新按钮

当前刷新不是“重新读取磁盘技能文件”，而是：

1. 重新校验玩家当前绑定
2. 把已经失去来源的技能槽清掉
3. 刷新 GUI

### 施法模式按钮

当前点击后只做一件事：

- 切换 `castModeEnabled`

它不会动态改写触发器配置，也不会改出新的按键监听器。

## 触发器选择界面当前做什么

`trigger_select_gui.yml` 当前主要有：

| 区域类型 | 默认位置 | 作用 |
| ---- | ---- | ---- |
| `trigger_option` | `10-16`、`19-25` | 显示可选触发器 |
| `back` | `31` | 返回主技能界面 |

当前 GUI 只会展示“启用中的触发器定义”，并在渲染时标出三种状态：

- 当前已绑定
- 与其他槽位冲突
- 可点击绑定

这些状态和点击行为来自 `SkillsGuiService`、`SkillsGuiHandler`、`TriggerSelectGuiHandler` 的源码逻辑，并且当前默认模板资源已经改成 `slots + item` 写法，与现行 `CoreLib` parser 对齐。

## 当前内置触发器列表

`TriggerRegistry.defaultDefinitions()` 当前内置 14 个触发器：

- `left_click`
- `right_click`
- `shift_left_click`
- `shift_right_click`
- `drop_q`
- `hotbar_1`
- `hotbar_2`
- `hotbar_3`
- `hotbar_4`
- `hotbar_5`
- `hotbar_6`
- `hotbar_7`
- `hotbar_8`
- `hotbar_9`

## `config.yml -> triggers.*` 当前能覆盖什么

当前配置层真正会生效的字段只有：

- `display_name`
- `enabled`
- `incompatible_with`

虽然 `SkillTriggerDefinition` 模型还支持：

- `description`
- `material`

但当前 `config.yml` 解析器没有把这两个字段接进来。

## 当前默认冲突规则

默认配置里，真正声明了互斥关系的主要是两组：

- `left_click` <-> `shift_left_click`
- `right_click` <-> `shift_right_click`

其余触发器默认没有额外互斥，除了每个触发器都天然与自己冲突。

## 当前真正注册到 Bukkit 的触发来源

### 1. 交互触发

`InteractTriggerSource` 监听：

- 左键空气 / 方块
- 右键空气 / 方块

并根据是否潜行映射成：

- `left_click`
- `right_click`
- `shift_left_click`
- `shift_right_click`

### 2. 丢弃触发

`DropTriggerSource` 监听：

- `PlayerDropItemEvent`

并映射成：

- `drop_q`

### 3. 热键栏切换触发

`HotbarTriggerSource` 监听：

- `PlayerItemHeldEvent`

并映射成：

- `hotbar_1` 到 `hotbar_9`

## 原始交互什么时候会被取消

当前 `DefaultTriggerDispatcher` 的逻辑非常明确：

1. 玩家不在施法模式 -> 原始动作放行
2. 触发器已禁用 -> 原始动作放行
3. 没有任何槽位绑定该触发器 -> 原始动作放行
4. 找到了绑定槽位 -> 取消原始动作，进入施法尝试

这意味着：

- 不是所有左键 / 右键都会被技能拦截
- 只有“施法模式 + 已绑定触发器”这一小段路径才会接管原始事件

## `cast_mode.entry_key` 当前和触发器系统的关系

当前没有关系。

虽然配置里有：

```yaml
cast_mode:
  entry_key: "auto"
```

但当前注册到 Bukkit 的监听器里，并没有任何一个是专门负责“按 G 或按 F 进入施法模式”的。

换句话说：

- 触发器系统已经落地
- 施法模式状态已经落地
- 专门的 entry key 监听还没有落地

## ActionBar 当前支持什么占位

当前 `ActionBarService` 会处理：

- `{slot_display}`
- `{slot_1}`、`{slot_2}`、`{slot_3}` 以及更多按槽位数扩展的 `{slot_n}`
- `{forced_delay}`

默认模板是：

```yaml
template_cast_mode: "<gold>施法模式</gold> {slot_1} {slot_2} {slot_3} <gray>延迟:</gray> {forced_delay}"
template_idle: ""
```

如果你把 `slots.default_count` 调大，但模板里只写了前三个占位符，那新增槽位只有在 `{slot_display}` 里会被完整拼出来。

## 当前最容易误解的三个点

1. 以为 GUI 可以自由选择“这个技能装进哪个槽位”，当前不是。
2. 以为 `entry_key` 改了就会有 G / F 进出施法模式监听，当前没有。
3. 以为配置里的触发器可以自定义材质和描述，当前解析器还没接这两个字段。

## 相关页面

- [EmakiSkills-Skill-System](./EmakiSkills-Skill-System.md)
- [EmakiSkills-Resources-and-Costs](./EmakiSkills-Resources-and-Costs.md)
- [EmakiSkills-FAQ](./EmakiSkills-FAQ.md)
