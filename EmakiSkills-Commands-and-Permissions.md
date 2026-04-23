# EmakiSkills 命令与权限

本页只讨论 Skills 当前已经实现的命令、权限和管理员入口。

## 主命令

- `/emakiskills`
- 别名：`/eskills`

## 子命令一览

| 子命令 | 用法 | 权限 | 发送者 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| `help` | `/emakiskills help` | `emakiskills.use` | 玩家 / 控制台 | 查看帮助 |
| `gui` | `/emakiskills gui` | `emakiskills.use` 或 `emakiskills.admin` | 仅玩家 | 打开技能 GUI |
| `reload` | `/emakiskills reload` | `emakiskills.reload` 或 `emakiskills.admin` | 玩家 / 控制台 | 重载配置、语言、技能、资源、GUI 与触发器 |
| `castmode` | `/emakiskills castmode <on\|off\|toggle>` | `emakiskills.use` 或 `emakiskills.admin` | 仅玩家 | 切换施法模式 |
| `debug` | `/emakiskills debug [player]` | `emakiskills.debug` 或 `emakiskills.admin` | 玩家 / 控制台 | 查看调试信息、桥接状态和解锁数量 |
| `inspect` | `/emakiskills inspect [player]` | `emakiskills.use` 或 `emakiskills.admin` | 玩家 / 控制台 | 查看玩家槽位绑定 |
| `clearslot` | `/emakiskills clearslot <player> <slot>` | `emakiskills.admin` | 玩家 / 控制台 | 清除指定槽位 |
| `resync` | `/emakiskills resync [player]` | `emakiskills.admin` | 玩家 / 控制台 | 重新校验绑定与当前解锁池 |

## 根命令当前行为

- 直接输入 `/emakiskills`
- 或输入 `/emakiskills help`

两者当前都会显示帮助，不会直接打开 GUI。

## 权限节点

| 权限 | 默认值 | 说明 |
| ---- | ---- | ---- |
| `emakiskills.use` | `true` | 根命令与玩家基础使用权限 |
| `emakiskills.reload` | `op` | 重载配置、语言、资源与运行时 |
| `emakiskills.admin` | `op` | 管理员总权限 |
| `emakiskills.debug` | `op` | 调试信息权限 |

## 各命令的真实行为细节

### `gui`

当前 `/emakiskills gui` 会：

1. 校验发送者必须是玩家
2. 校验 `use` 或 `admin`
3. 读取 `gui/skills_gui.yml`
4. 打开主技能界面

如果模板缺失，命令会失败并提示 `gui.open_failed`。

### `reload`

当前 `/emakiskills reload` 会按这个顺序执行：

1. 重新检查默认文件与目录
2. 重新读取语言与主配置
3. 重新读取技能定义、本地资源定义、GUI 模板
4. 重新加载内置触发器并应用 `config.yml -> triggers.*` 覆盖
5. 重建触发器冲突关系
6. 对在线玩家重新校验绑定
7. 重启 ActionBar 刷新任务

然后会输出一条重载摘要，包含：

- `skills`
- `resources`
- `guis`

### `castmode`

当前只支持三个参数：

- `on`
- `off`
- `toggle`

它不会读取 `cast_mode.entry_key` 去决定命令行为；命令始终是稳定入口。

### `debug`

当前调试输出会显示：

- 玩家是否处于施法模式
- 当前槽位数量
- 当前解锁技能数
- EA 桥接是否已连接
- EA 桥接模式
- Mythic 桥接是否已连接

> [!NOTE]
> 如果控制台执行 `debug` 又没有显式指定玩家，当前会因为找不到默认目标而失败。

### `inspect`

当前会逐槽输出：

- 空槽
- 或 `skillId -> triggerId`

如果控制台执行 `inspect` 且没有指定玩家，同样会失败，因为控制台没有“自己”可作为默认目标。

### `clearslot`

当前只接受管理员使用，且槽位参数按 `0-8` 补全。源码里虽然默认槽位数通常是 3，但清槽命令的补全上限写到了 8。

### `resync`

当前会执行 `PlayerSkillStateService.validateBindings(player)`，也就是：

1. 重新收集玩家当前解锁池
2. 对比已装配槽位
3. 清掉那些已经不在当前解锁池里的技能绑定

## Tab 补全

### 第一参数

- `help`
- `gui`
- `reload`
- `castmode`
- `debug`
- `inspect`
- `clearslot`
- `resync`

### 第二参数

- `castmode`：`on`、`off`、`toggle`
- `debug`：在线玩家名
- `inspect`：在线玩家名
- `resync`：在线玩家名
- `clearslot`：在线玩家名

### 第三参数

- `clearslot`：`0-8`

## 相关页面

- [EmakiSkills](./EmakiSkills.md)
- [EmakiSkills-Skill-System](./EmakiSkills-Skill-System.md)
- [EmakiSkills-GUI-and-Triggers](./EmakiSkills-GUI-and-Triggers.md)
