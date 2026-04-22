# EmakiSkills 安装指南

本页面向准备把 `EmakiSkills 1.0.0` 正式落地到服务器里的服主与配置维护者。重点不是“JAR 往哪放”，而是把当前版本真正能跑通的依赖链、默认资源、首轮验证方式和容易误判的软依赖退化讲清楚。

## 当前版本基线

| 项目 | 当前要求 | 依据 |
| ---- | ---- | ---- |
| 插件版本 | `1.0.0` | `EmakiSkills/pom.xml` |
| 主配置版本 | `1.0.0` | `EmakiSkills/src/main/resources/config.yml` |
| Java | `21` | 根 `pom.xml` 的 `maven.compiler.release` |
| 服务端 API | `1.21.11-R0.1-SNAPSHOT` | 根 `pom.xml` 的 `spigot.api.version` |
| 硬依赖 | `EmakiCoreLib` | `plugin.yml -> depend` |
| 软依赖 | `MythicMobs`、`EmakiAttribute`、`PlaceholderAPI` | `plugin.yml -> softdepend` |

## 安装前先理解依赖链

```mermaid
graph LR
    core["EmakiCoreLib<br/>必装"]
    mythic["MythicMobs<br/>强烈建议"]
    ea["EmakiAttribute<br/>可选"]
    papi["PlaceholderAPI<br/>可选"]
    skills["EmakiSkills 1.0.0"]

    core --> skills
    mythic -.->|"实际技能释放"| skills
    ea -.->|"资源 / 属性门槛"| skills
    papi -.->|"当前仅声明软依赖"| skills
```

### 这张图在当前源码里的含义

1. 没有 `EmakiCoreLib`，Skills 不能启动。
2. 没有 `MythicMobs`，Skills 仍能启动，但技能真正释放时会失败。
3. 没有 `EmakiAttribute`，Skills 仍能启动，但 EA 资源与属性门槛会退化成“直接通过”。
4. `PlaceholderAPI` 当前虽然声明了软依赖，但这份模块源码里没有看到直接调用 PAPI API 的实现。

## 标准安装步骤

### 1. 先确认前置

至少确认：

1. `EmakiCoreLib` 已安装并能正常启动。
2. 服务端使用 Java 21。
3. 如果你想要技能真正释放，请同时安装 `MythicMobs`。
4. 如果你想让技能消耗或门槛接入 EA 的 `mana`、`stamina` 等资源，再安装 `EmakiAttribute`。

### 2. 把 JAR 放入 `plugins/`

最小安装：

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
└── EmakiSkills-1.0.0.jar
```

推荐安装：

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
├── EmakiSkills-1.0.0.jar
├── MythicMobs-*.jar
└── EmakiAttribute-3.2.0.jar
```

### 3. 首次启动后核对默认资源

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

## 首次启动后先看哪几个文件

### `config.yml`

这是当前 Skills 的全局行为入口。现在最值得先看的配置有：

- `release_default_data`
- `slots.default_count`
- `cast_mode.entry_key`
- `cast_mode.restore_last_state_on_join`
- `cast_timing.forced_global_cast_delay_ticks`
- `actionbar.*`
- `triggers.*`

> [!IMPORTANT]
> `cast_mode.entry_key` 当前会被读取，但源码里没有真正的 G / F 监听器。也就是说，改这个值不会直接给你带来新的“进入施法模式热键”。

### `skills/example_fireball.yml`

这是技能定义格式样例。它适合拿来确认：

- 字段怎么写
- 图标、描述、冷却、消耗怎么配
- Mythic 技能映射怎么声明

但它不是一个“开箱即用效果技能”。如果你的 MythicMobs 里没有 `ExampleFireball`，它在施法阶段会失败。

### `resources/example_mana.yml`

这是本地资源格式样例。它的价值主要在于：

- 展示本地资源字段怎么写
- 展示如何直接改成使用 `EmakiAttribute` 的 `mana`

它本身不代表当前运行时已经具备完整的本地法力系统自动初始化与回蓝能力。

### `gui/*.yml`

当前 Skills 有两个 GUI 模板：

- `skills_gui.yml`
- `trigger_select_gui.yml`

它们分别负责：

- 主技能界面
- 触发器选择界面

## 安装成功后的最小验证清单

### 启动层面

至少确认：

1. Skills 没有因为缺失 CoreLib 报依赖错误。
2. `plugins/EmakiSkills/` 目录已经生成。
3. 控制台能看到启动完成日志，而不是持续抛出加载异常。

### 命令层面

建议至少测试：

```text
/emakiskills help
/emakiskills gui
/emakiskills castmode toggle
```

如果你是管理员，再测试：

```text
/emakiskills reload
/emakiskills debug <你的名字>
/emakiskills inspect <你的名字>
```

### 功能链路层面

建议按这个顺序做：

1. 先给测试装备写入可识别的技能来源
2. 打开 `/emakiskills gui`，确认技能池里能看到对应技能
3. 点击装配到空槽
4. Shift 点击槽位，给它绑定一个触发器
5. 通过命令或 GUI 开启施法模式
6. 触发对应的左键 / 右键 / Q / 数字键事件
7. 确认 Mythic 技能是否真正释放

## 当前版本必须知道的三点

### 1. 只装 Skills，不装 MythicMobs，不代表“主动技能就能放”

当前不装 MythicMobs 的后果是：

- 插件能启用
- 槽位和 GUI 能用
- 触发器也能绑定
- 但真正施法会在 Mythic 检查时失败

### 2. EA 桥接已经是接口服务模式

如果你安装了 `EmakiAttribute`，当前 Skills 会通过 `Bukkit ServicesManager` 读取 `EmakiAttributeBridge`，不是去反射 EA 的内部实现类。

这意味着：

- 对接边界更稳定
- 软依赖更好维护
- EA 没注册服务时，Skills 会明确降级而不是乱猜实现

### 3. 本地资源更适合当“结构预留”，不是立即当作完整法力系统

如果你想尽快上线稳定技能资源，当前更推荐：

1. 先用 `ea-resource`
2. 或先用 `ea-attribute-check`
3. 本地资源留给下一轮补完整初始化和恢复逻辑后再大规模使用

## 下一步建议阅读

1. [EmakiSkills](./EmakiSkills.md)
2. [EmakiSkills-Commands-and-Permissions](./EmakiSkills-Commands-and-Permissions.md)
3. [EmakiSkills-Skill-System](./EmakiSkills-Skill-System.md)
4. [EmakiSkills-Resources-and-Costs](./EmakiSkills-Resources-and-Costs.md)
5. [EmakiSkills-GUI-and-Triggers](./EmakiSkills-GUI-and-Triggers.md)
