# CoreLib 动作系统 (Action System) v3.2.0

动作系统是 EmakiCoreLib v3.2.0 提供的一套**可配置事件响应框架**。它允许将消息通知、经济操作、指令执行、玩家状态变更、音效播放、粒子效果等行为流程写入 YAML 配置，实现"配置驱动"的业务逻辑。

## 系统概述

```mermaid
graph TB
    subgraph 输入层["触发源"]
        EVENT["游戏事件<br/>(Event)"]
        COMMAND["命令触发<br/>(Command)"]
        SCHEDULE["定时任务<br/>(Schedule)"]
    end

    subgraph 解析层["解析引擎"]
        PARSER["动作解析器<br/>ActionParser"]
        VALIDATOR["参数验证器<br/>ParameterValidator"]
        CONTEXT["上下文构建器<br/>ContextBuilder"]
    end

    subgraph 执行层["执行引擎"]
        SYNC["同步执行<br/>(SYNC)"]
        ASYNC_IO["异步 IO<br/>(ASYNC_IO)"]
        DELAY["延迟调度<br/>(Delay Scheduler)"]
        CHANCE["概率控制<br/>(Chance Controller)"]
    end

    subgraph 输出层["动作类型"]
        MSG["消息类<br/>(Message)"]
        FB["表现类<br/>(Feedback)"]
        ECO["经济类<br/>(Economy)"]
        ITEM["物品类<br/>(Item)"]
        PLAYER["状态类<br/>(Player)"]
        CMD["指令类<br/>(Command)"]
        TPL["模板类<br/>(Template)"]
    end

    EVENT --> PARSER
    COMMAND --> PARSER
    SCHEDULE --> PARSER

    PARSER --> VALIDATOR
    VALIDator --> CONTEXT

    CONTEXT --> SYNC
    CONTEXT --> ASYNC_IO
    CONTEXT --> DELAY
    CONTEXT --> CHANCE

    SYNC --> MSG & FB & ECO & ITEM & PLAYER & CMD & TPL
    ASYNC_IO --> MSG & ECO
```

### 核心特性

- **声明式语法** - YAML 配置驱动的动作定义，无需编写 Java 代码
- **控制流支持** - 条件判断、概率触发、延迟调度、容错标记
- **模板复用** - 动作模板系统，支持嵌套和参数传递
- **占位符集成** - 内置上下文变量 + PlaceholderAPI 支持
- **多执行模式** - 同步/异步 IO，性能优化
- **Adventure API** - v3.1.0 全面采用 MiniMessage 富文本格式

---

## 一行动动的结构

### 语法格式

```text
@if="条件表达式" @chance=50% @delay=10t @ignore_failure actionId key=value key="quoted value"
```

**组成部分：**

| 位置     | 格式         | 说明                      | 示例                        |
| -------- | ------------ | ------------------------- | --------------------------- |
| 控制前缀 | `@key=value` | 必须出现在动作 ID 之前    | `@if="%player_level% > 10"` |
| 动作 ID  | 小写字母     | 第一个非 `@` 开头的 token | `sendmessage`               |
| 参数     | `key=value`  | 键值对格式                | `text="Hello"`              |

### 词法规则

1. **控制前缀**（可选）：
   ```yaml
   @if="条件"           # 条件判断
   @chance=50%          # 概率执行（0-100）
   @delay=20t           # 延迟执行（t=tick, s=秒）
   @ignore_failure      # 容错标记（失败不中断后续动作）
   ```

2. **参数值格式**：
   ```yaml
   # 无空格的简单值
   sendmessage text=Hello

   # 含空格需用引号包裹
   sendmessage text="Hello World"

   # 支持双引号转义
   sendmessage text="He said \"Hi\""

   # MiniMessage 格式（v3.1.0 推荐）
   sendmessage text="<green>成功!</green>"
   ```

3. **注释**：
   ```yaml
   # 以 # 开头的行为注释
   sendmessage text="This is an action"  # 行尾注释也支持
   ```

---

## 控制前缀详解

### `@if` 条件判断

根据条件表达式决定是否执行该动作。

**语法：**
```yaml
@if="条件表达式" 动作ID 参数...
```

**示例：**
```yaml
# 仅当玩家等级大于10时发送消息
@if="%player_level% > 10" sendmessage text="<yellow>你已达到高级权限</yellow>"

# 复合条件（使用逻辑运算符）
@if="%player_health% < 50 && %has_permission.admin% == true" \
  sendmessage text="<red>警告：生命值过低！</red>"

# 使用 PAPI 占位符
@if="%player_balance% >= 1000" givemoney amount=-500
```

**支持的运算符：**
| 运算符 | 说明     | 示例                               |
| ------ | -------- | ---------------------------------- |
| `==`   | 等于     | `%var% == 10`                      |
| `!=`   | 不等于   | `%var% != 0`                       |
| `>`    | 大于     | `%level% > 5`                      |
| `<`    | 小于     | `%health% < 100`                   |
| `>=`   | 大于等于 | `%exp% >= 1000`                    |
| `<=`   | 小于等于 | `%mana% <= 50`                     |
| `&&`   | 逻辑与   | `%a% > 0 && %b% < 10`              |
| `\|\|` | 逻辑或   | `%type% == "A" \|\| %type% == "B"` |
| `!`    | 逻辑非   | `!%is_dead%`                       |

> [!NOTE] 注意
> 从 v3.1.0 开始，条件表达式中的字符串比较需要使用引号。数值比较无需引号。

### `@chance` 概率执行

按指定概率随机决定是否执行。

**语法：**
```yaml
@chance=百分比% 动作ID 参数...
```

**示例：**
```yaml
# 30% 概率播放特殊音效
@chance=30% playsound sound=entity.experience_orb.pickup volume=1.0 pitch=2.0

# 50% 概率给予额外奖励
@chance=50% giveitem item="minecraft:diamond" amount=1

# 与条件组合使用
@if="%player_luck% >= 5" @chance=80% giveitem item="minecraft:nether_star" amount=1
```

### `@delay` 延迟执行

延迟指定时间后再执行动作。

**语法：**
```yaml
@delay=数值+单位 动作ID 参数...
```

**单位说明：**

| 单位 | 名称 | 换算             | 示例                 |
| ---- | ---- | ---------------- | -------------------- |
| `t`  | tick | 1 tick = 0.05 秒 | `@delay=20t` (1秒)   |
| `s`  | 秒   | 1 秒 = 20 tick   | `@delay=5s`  (5秒)   |
| `m`  | 分钟 | 1 分 = 1200 tick | `@delay=1m`  (1分钟) |

**示例：**
```yaml
# 延迟1秒后发送消息
@delay=20t sendmessage text="<gray>倒计时结束...</gray>"

# 延迟3秒后传送玩家
@delay=3s teleport world=world x=100 y=64 z=200 yaw=0 pitch=0

# 组合使用：先发消息，延迟后执行动作
sendmessage text="<yellow>即将传送...</yellow>"
@delay=3s teleport world=world_the_end x=0 y=64 z=0
```

### `@ignore_failure` 容错标记

标记该动作即使执行失败也不中断后续动作链。

**语法：**
```yaml
@ignore_failure 动作ID 参数...
```

**示例：**
```yaml
# 尝试给予物品，如果背包满了也不会中断后续动作
@ignore_failure giveitem item="minecraft:diamond" amount=64
sendmessage text="<green>操作完成！</green>"

# 尝试扣款，余额不足时不中断
@ignore_failure takemoney amount=1000
sendmessage text="<gray>已尝试扣款。</gray>"
```

---

## 内置动作完整参考

### 消息类 (Message)

#### `sendmessage` — 发送聊天消息

向目标玩家发送聊天消息。

**参数：**

| 参数   | 类型   | 必填 | 默认值 | 说明                              |
| ------ | ------ | ---- | ------ | --------------------------------- |
| `text` | String | ✅    | -      | 消息内容（支持 MiniMessage 格式） |

**示例：**
```yaml
# 简单文本
sendmessage text="Hello!"

# MiniMessage 富文本（v3.1.0 推荐）
sendmessage text="<green>成功!</green> <gold>+100 金币</gold>"

# 多行消息（使用 \n）
sendmessage text="<yellow>=== 公告 ===\n<white>服务器将在 5 分钟后重启</white>"

# 包含占位符
sendmessage text="<aqua>%player_name%</aqua>, 你的当前等级: <gold>%player_level%</gold>"
```

#### `broadcastmessage` — 全服广播

向服务器所有在线玩家发送消息。

**参数：** 与 `sendmessage` 相同

**示例：**
```yaml
broadcastmessage text="<gold>[公告]</gold> <white>%player_name%</white> 完成了首次锻造!"
```

#### `sendtitle` — 发送标题

向玩家发送标题和副标题。

**参数：**

| 参数       | 类型    | 必填 | 默认值 | 说明             |
| ---------- | ------- | ---- | ------ | ---------------- |
| `title`    | String  | ❌    | ""     | 主标题内容       |
| `subtitle` | String  | ❌    | ""     | 副标题内容       |
| `fade_in`  | Integer | ❌    | 10     | 淡入时间（tick） |
| `stay`     | Integer | ❌    | 70     | 停留时间（tick） |
| `fade_out` | Integer | ❌    | 20     | 淡出时间（tick） |

**示例：**
```yaml
sendtitle title="<red><b>BOSS 战斗开始!</b></>" subtitle="<gray>击败它以获得丰厚奖励</gray>" fade_in=10 stay=100 fade_out=20
```

#### `sendactionbar` — 发送 ActionBar 消息

在玩家屏幕底部显示 ActionBar 消息。

**参数：**

| 参数       | 类型    | 必填 | 默认值 | 说明                                   |
| ---------- | ------- | ---- | ------ | -------------------------------------- |
| `text`     | String  | ✅    | -      | 消息内容                               |
| `duration` | Integer | ❌    | 40     | 显示时长（tick），0 = 永久显示直到覆盖 |

**示例：**
```yaml
# 显示 3 秒的 ActionBar
sendactionbar text="<green>✓ 强化成功! +1 星</green>" duration=60

# 永久显示（用于持续状态提示）
sendactionbar text="<yellow>冷却中: 30秒</yellow>" duration=0
```

---

### 表现类 (Feedback)

#### `playsound` — 播放声音

在玩家位置播放声音效果。

**参数：**

| 参数       | 类型   | 必填 | 默认值   | 说明                                 |
| ---------- | ------ | ---- | -------- | ------------------------------------ |
| `sound`    | String | ✅    | -        | 声音标识符（Minecraft 原版或自定义） |
| `volume`   | Float  | ❌    | 1.0      | 音量（0.0-2.0）                      |
| `pitch`    | Float  | ❌    | 1.0      | 音调（0.5-2.0）                      |
| `category` | String | ❌    | "MASTER" | 声音类别                             |

**示例：**
```yaml
# 成功音效
playsound sound=entity.player.levelup volume=1.0 pitch=1.5

# 失败音效
playsound sound=entity.villager.no volume=1.0 pitch=0.8

# 自定义音效（资源包）
playsound sound=myplugin:custom.sound volume=0.8 pitch=1.0 category=MUSIC
```

#### `spawnparticle` — 生成粒子效果

在玩家位置生成粒子效果。

**参数：**

| 参数       | 类型    | 必填 | 默认值 | 说明            |
| ---------- | ------- | ---- | ------ | --------------- |
| `particle` | String  | ✅    | -      | 粒子类型标识符  |
| `count`    | Integer | ❌    | 10     | 粒子数量        |
| `spread`   | Float   | ❌    | 0.5    | 扩散范围        |
| `offset_y` | Float   | ❌    | 1.0    | Y轴偏移（高度） |

**示例：**
```yaml
# 成功时的金色星星粒子
spawnparticle particle=TOTEM_OF_UNDYING count=30 spread=1.0 offset_y=2.0

# 失败时的烟雾效果
spawnparticle particle=SMOKE count=15 spread=0.8 offset_y=1.5
```

---

### 经济类 (Economy)

> [!IMPORTANT] 前置依赖
> 经济类动作需要安装 Vault 插件作为后端。

#### `givemoney` — 给予货币

增加玩家货币余额。

**参数：**

| 参数     | 类型   | 必填 | 默认值 | 说明             |
| -------- | ------ | ---- | ------ | ---------------- |
| `amount` | Double | ✅    | -      | 给予金额（正数） |

**示例：**
```yaml
givemoney amount=100.0
givemoney amount=%reward_amount%
```

#### `takemoney` — 扣除货币

减少玩家货币余额。

**参数：**

| 参数     | 类型   | 必填 | 默认值 | 说明                         |
| -------- | ------ | ---- | ------ | ---------------------------- |
| `amount` | Double | ✅    | -      | 扣除金额（正数表示扣除数量） |

**示例：**
```yaml
takemoney amount=50.0
takemoney amount=%cost%
```

#### `setmoney` — 设置货币余额

直接设置玩家的货币余额为指定值。

**参数：**

| 参数     | 类型   | 必填 | 默认值 | 说明     |
| -------- | ------ | ---- | ------ | -------- |
| `amount` | Double | ✅    | -      | 目标金额 |

**示例：**
```yaml
setmoney amount=1000.0
setmoney amount=%initial_balance%
```

---

### 物品类 (Item)

#### `createitem` — 创建临时物品

在内存中创建一个临时物品实例（不直接给玩家）。

**参数：**

| 参数                | 类型    | 必填 | 默认值 | 说明                                 |
| ------------------- | ------- | ---- | ------ | ------------------------------------ |
| `item`              | String  | ✅    | -      | 物品标识符（如 `minecraft:diamond`） |
| `amount`            | Integer | ❌    | 1      | 数量                                 |
| `name`              | String  | ❌    | null   | 自定义名称（MiniMessage 格式）       |
| `lore`              | List    | ❌    | []     | 自定义 Lore 列表                     |
| `custom_model_data` | Integer | ❌    | null   | 自定义模型数据                       |

**示例：**
```yaml
createitem item="minecraft:diamond_sword" amount=1 name="<gold>传说之剑</gold>" lore=["<gray>一把传说中的武器</gray>", "<damage:+100>"] custom_model_data=1001
```

#### 当前限制

旧的临时物品编辑动作已从当前版本动作系统移除。临时物品动作链现在收束为 `createitem -> senditem`。

如果需要复杂名称与 Lore 展示，应当回到物品来源配置或分层配置里使用 `structured_presentation`，而不是继续在动作系统里做旧式文本手术。

#### `senditem` — 发送临时物品

将之前创建的临时物品放入玩家背包。

**参数：** 无

**示例：**
```yaml
createitem item="minecraft:nether_star" name="<purple>奖励之星</purple>"
senditem
```

#### `clearitem` — 清空指定槽位物品

清除玩家特定槽位的物品。

**参数：**

| 参数   | 类型   | 必填 | 默认值 | 说明                                   |
| ------ | ------ | ---- | ------ | -------------------------------------- |
| `slot` | String | ❌    | "HAND" | 槽位标识（HAND, OFF_HAND, HELMET, 等） |

**示例：**
```yaml
clearitem slot=HAND
```

---

### 状态类 (Player)

#### `heal` — 治疗玩家

恢复玩家生命值。

**参数：**

| 参数     | 类型   | 必填 | 默认值 | 说明               |
| -------- | ------ | ---- | ------ | ------------------ |
| `amount` | Double | ✅    | -      | 恢复量（支持负数） |

**示例：**
```yaml
heal amount=20.0
heal amount=%heal_amount%
```

#### `damage` — 对玩家造成伤害

对玩家造成伤害。

**参数：**

| 参数     | 类型   | 必填 | 默认值   | 说明                           |
| -------- | ------ | ---- | -------- | ------------------------------ |
| `amount` | Double | ✅    | -        | 伤害值                         |
| `cause`  | String | ❌    | "CUSTOM" | 伤害原因（DamageCause 枚举名） |

**示例：**
```yaml
damage amount=10.0 cause=ENTITY_ATTACK
```

#### `sethealth` — 设置生命值

直接设置玩家的当前生命值。

**参数：**

| 参数     | 类型   | 必填 | 默认值 | 说明       |
| -------- | ------ | ---- | ------ | ---------- |
| `amount` | Double | ✅    | -      | 目标生命值 |

**示例：**
```yaml
sethealth amount=100.0
```

#### `giveexp` / `takeexp` / `setexp` — 经验值操作

管理玩家的经验值。

**参数：**

| 参数     | 类型           | 必填 | 默认值 | 说明          |
| -------- | -------------- | ---- | ------ | ------------- |
| `amount` | Integer/Double | ✅    | -      | 经验点数/等级 |

**示例：**
```yaml
giveexp amount=100          # 给予 100 点经验
takeexp amount=5            # 扣除 5 个等级
setexp amount=0             # 设置为 0
```

#### `givepotioneffect` / `removepotioneffect` / `clearpotioneffects` — 药水效果

管理玩家的药水效果。

**参数（givepotioneffect）：**

| 参数        | 类型    | 必填 | 默认值 | 说明                            |
| ----------- | ------- | ---- | ------ | ------------------------------- |
| `effect`    | String  | ✅    | -      | 效果 ID（如 SPEED, JUMP_BOOST） |
| `duration`  | Integer | ❌    | 200    | 持续时间（tick）                |
| `amplifier` | Integer | ❌    | 0      | 等级（0 = Level 1）             |
| `ambient`   | Boolean | ❌    | false  | 是否产生透明粒子                |
| `particles` | Boolean | ❌    | true   | 是否显示粒子                    |
| `icon`      | Boolean | ❌    | true   | 是否显示图标                    |

**示例：**
```yaml
# 给予速度 II 效果 10 秒（200 tick）
givepotioneffect effect=SPEED duration=200 amplifier=1

# 移除所有药水效果
clearpotioneffects
```

#### `teleport` — 传送玩家

将玩家传送到指定位置。

**参数：**

| 参数    | 类型   | 必填 | 默认值 | 说明     |
| ------- | ------ | ---- | ------ | -------- |
| `world` | String | ❌    | 当前世界 | 目标世界标识 |
| `x`     | Double | ✅    | -      | X 坐标   |
| `y`     | Double | ✅    | -      | Y 坐标   |
| `z`     | Double | ✅    | -      | Z 坐标   |
| `yaw`   | Float  | ❌    | 0      | 偏航角   |
| `pitch` | Float  | ❌    | 0      | 俯仰角   |

`world` 当前支持三种写法：

- Bukkit 世界名，例如 `world`
- 完整维度键，例如 `minecraft:city`
- 仅写维度路径，例如 `city`

如果省略 `world`，会默认使用玩家当前所在世界。

**示例：**
```yaml
teleport world=world x=100 y=64 z=200 yaw=0 pitch=0

teleport world=minecraft:city x=0.5 y=95 z=0.5
```

---

### 指令类 (Command)

#### `runcommandasplayer` — 以玩家身份执行指令

模拟玩家在聊天框输入指令。

**参数：**

| 参数      | 类型   | 必填 | 默认值 | 说明                     |
| --------- | ------ | ---- | ------ | ------------------------ |
| `command` | String | ✅    | -      | 要执行的指令（不含 `/`） |

**示例：**
```yaml
runcommandasplayer command="spawn"
runcommandasplayer command="tell %target_name% 你好!"
```

> [!WARNING] 安全提醒
> 此方法会以玩家权限执行指令，注意避免权限滥用。

#### `runcommandasop` — 以临时 OP 身份执行指令

临时给予玩家 OP 权限执行指令，然后立即收回。

**参数：** 与 `runcommandasplayer` 相同

**示例：**
```yaml
runcommandasop command="op AdminCommand"
```

> [!DANGER] 安全警告
> 此方法存在安全风险，仅在必要时使用。确保指令内容可控。

#### `runcommandasconsole` — 以控制台身份执行指令

以服务器控制台身份执行指令（最高权限）。

**参数：** 与 `runcommandasplayer` 相同

**示例：**
```yaml
runcommandasconsole command="say 服务器公告: %player_name% 完成了任务!"
runcommandasconsole command="title @a title {\"text\":\"BOSS 出现!\"}"
```

---

### 模板类 (Template)

#### `usetemplate` — 展开动作模板

引用并展开一个预定义的动作模板。

**参数：**

| 参数       | 类型   | 必填 | 默认值 | 说明             |
| ---------- | ------ | ---- | ------ | ---------------- |
| `template` | String | ✅    | -      | 模板 ID          |
| `param_*`  | Any    | ❌    | -      | 传递给模板的参数 |

**示例：**
```yaml
# 引用模板并传参
usetemplate template=forge_success_common param_item_name="钻石剑" param_quality="完美"
```

---

## 参数类型系统

动作系统支持以下参数类型：

| 类型    | 格式                | 示例                               | 说明                   |
| ------- | ------------------- | ---------------------------------- | ---------------------- |
| String  | 文本或 `"引用文本"` | `text=Hello`, `text="Hello World"` | 字符串值               |
| Integer | 整数                | `amount=10`                        | 整数                   |
| Float   | 浮点数              | `volume=1.5`                       | 浮点数                 |
| Double  | 高精度浮点          | `amount=99.99`                     | 双精度                 |
| Boolean | true/false          | `particles=true`                   | 布尔值                 |
| List    | YAML 列表           | `lore=[line1, line2]`              | 列表（仅部分动作支持） |

**类型自动转换：**
- 系统会自动尝试将字符串转换为需要的类型
- 如果转换失败会记录错误日志

---

## 占位符与变量解析

### 上下文占位符

动作执行时会提供特定的上下文变量：

| 占位符                      | 说明                          | 示例值             |
| --------------------------- | ----------------------------- | ------------------ |
| `%player_name%`             | 玩家名称                      | `Steve`            |
| `%player_uuid%`             | 玩家 UUID                     | `550e8400-e29b...` |
| `%player_level%`            | 玩家等级                      | `15`               |
| `%player_health%`           | 当前生命值                    | `80.0`             |
| `%player_max_health%`       | 最大生命值                    | `100.0`            |
| `%player_location%`         | 玩家位置                      | `world,100,64,200` |
| `%forge_result_item_name%`  | 锻造结果物品名（Forge 专用）  | `完美·钻石剑`      |
| `%forge_quality_name%`      | 锻造品质名（Forge 专用）      | `无暇`             |
| `%strengthen_new_level%`    | 新强化等级（Strengthen 专用） | `+5`               |
| `%strengthen_success_rate%` | 当前成功率（Strengthen 专用） | `75%`              |

### 行内变量替换

支持在参数值中使用其他参数进行替换：

```yaml
# 定义基础消息
sendmessage text="玩家 %player_name% 的信息:"
sendmessage text="等级: %player_level%"
sendmessage text="生命: %player_health%/%player_max_health%"
```

### PlaceholderAPI 集成

当安装了 PlaceholderAPI 时，所有 `%...%` 占位符都会先经过 PAPI 解析：

```yaml
# 使用 PAPI 变量
sendmessage text="你的余额: %vault_eco_balance%"
sendmessage text="在线人数: %server_online%"
sendmessage text="玩家所在世界: %player_world%"
```

> [!TIP] 性能建议
> 频繁使用的复杂 PAPI 变量建议缓存结果，避免重复解析影响性能。

---

## 条件表达式

### 表达式格式

条件表达式支持数值比较、字符串比较、布尔运算等：

**基本语法：**
```yaml
@if="左操作符 运算符 右操作符"
```

**数据类型处理：**
- **纯数字** → 自动识别为数值比较
- **带引号** → 字符串比较
- **true/false** → 布尔值

**示例：**
```yaml
# 数值比较
@if="%level% > 10"
@if="%health% <= 50"
@if="%balance% >= 1000.5"

# 字符串比较
@if="%world_name% == \"world_the_end\""
@if="%item_type% != \"null\""

# 布尔比较
@if="%is_vip% == true"
@if="%has_permission% != false"

# 复合条件
@if="%level% > 10 && %vip_level% >= 2"
@if="%health% < 30 || %mana% < 20"
```

### 多条件模式

支持在同一行使用多个条件前缀（AND 逻辑）：

```yaml
# 所有条件都必须满足
@if="%level% >= 10" @if="%class% == \"warrior\"" sendmessage text="战士专属内容"
```

或者使用复合表达式：

```yaml
# 使用 && 和 ||
@if="(%level% >= 10 || %vip%) && %permission% == true" sendmessage text="满足条件"
```

---

## 模板系统

### 配置入口

模板在 `config.yml` 的 `action.templates` 节点下定义：

```yaml
action:
  templates:
    # Forge 成功通用反馈
    forge_success_common:
      - 'sendmessage text="<green>✓ 锻造成功!</green>"'
      - 'sendmessage text="<white>获得: <gold>%forge_result_item_name%</gold> [<aqua>%forge_quality_name%</aqua>]</white>"'
      - '@delay=5t playsound sound=entity.player.levelup volume=1.0 pitch=1.5'
      - 'spawnparticle particle=TOTEM_OF_UNDYING count=20 spread=1.0 offset_y=2.0'

    # Strengthen 成功通用反馈
    strengthen_success_common:
      - 'sendmessage text="<aqua>⬆ 强化成功!</aqua>"'
      - 'sendactionbar text="<green>当前等级: %strengthen_new_level%</green>" duration=60'
      - 'playsound sound=ui.toast.challenge_complete volume=1.0 pitch=1.8'

    # 失败通用反馈
    failure_common:
      - 'sendmessage text="<red>✗ 操作失败</red>"'
      - 'playsound sound=entity.villager.no volume=1.0 pitch=0.7'
      - 'spawnparticle particle=SMOKE count=10 spread=0.5 offset_y=1.5'

    # 保底触发
    guarantee_trigger:
      - 'sendmessage text="<gold><b>★ 保底触发! ★</b></gold>"'
      - 'sendtitle title="<gold>保底!</gold>" subtitle="<yellow>必定获得高品质结果</yellow>" fade_in=10 stay=60 fade_out=20'
      - 'playsound sound=block.beacon.activate volume=2.0 pitch=1.0'
      - 'spawnparticle particle=TOTEM_OF_UNDYING count=50 spread=2.0 offset_y=3.0'
```

### 模板定义与引用

**定义模板：**
```yaml
action:
  templates:
    my_template:
      - 'sendmessage text="步骤1"'
      - '@delay=10t sendmessage text="步骤2"'
      - 'playsound sound=ui.button.click'
```

**引用模板：**
```yaml
# 在配方或其他配置中
success_actions:
  - 'usetemplate template=my_template'
```

### 模板传参机制

模板支持接收参数，实现动态化：

**定义带参数的模板：**
```yaml
action:
  templates:
    reward_template:
      - 'sendmessage text="<green>恭喜获得: %param_item_name%</green>"'
      - 'createitem item="%param_item_id%" name="%param_display_name%"'
      - 'senditem'
      - 'givemoney amount=%param_money%'
```

**调用时传参：**
```yaml
actions:
  - 'usetemplate template=reward_template param_item_name="传说之剑" param_item_id="minecraft:diamond_sword" param_display_name="<gold>传说之剑</gold>" param_money=1000'
```

### 嵌套深度限制

为了防止无限递归，模板嵌套限制为 **3 层**：

```yaml
# 允许：模板A → 模板B → 模板C（3 层）
# 禁止：模板A → 模板B → 模板C → 模板D（4 层，会被截断）
```

超过深度限制时会输出警告日志并停止展开。

---

## 执行模型

### 同步执行 (SYNC)

默认模式，在主线程（Server Thread）中立即执行。

**适用场景：**
- 消息发送
- 玩家状态变更
- 物品操作
- 大多数即时反馈

**特点：**
- ✅ 可以安全访问 Bukkit API
- ⚠️ 可能阻塞主线程（大量计算时）

### 异步 IO (ASYNC_IO)

异步线程池中执行，适合耗时操作。

**适用场景：**
- 数据库查询
- 文件读写
- 网络请求
- 复杂计算

**标记方式：**
```yaml
# 在动作前添加 @async 标记（v3.1.0 计划功能）
@async sendmessage text="这条消息可能稍有延迟"
```

> [!NOTE] 当前状态
> v3.1.0 中异步 IO 主要由内部自动优化，暂不支持手动标记。未来版本可能会开放此接口。

### 超时控制

单个动作执行超时时间为 **5 秒**（可配置）：

```yaml
action:
  timeout_ticks: 100          # 单个动作超时（tick）
  batch_timeout_ticks: 200    # 整批动作超时（tick）
```

超时后会：
1. 记录错误日志
2. 终止当前动作执行
3. 继续执行下一个动作（除非是关键路径）

---

## 结果与错误处理

### ActionResult

单个动作的执行结果：

```java
public enum ActionResult {
    SUCCESS,              // 执行成功
    FAILURE,              // 执行失败
    SKIPPED_CONDITION,    // 被条件跳过
    SKIPPED_CHANCE,       // 被概率跳过
    TIMEOUT,             // 执行超时
    ERROR                // 执行错误
}
```

### ActionBatchResult

一批动作的整体执行结果：

```java
public class ActionBatchResult {
    private int totalActions;         // 总动作数
    private int successCount;         // 成功数
    private int failureCount;         // 失败数
    private int skippedCount;         // 跳过数
    private long executionTimeMs;     // 执行耗时（毫秒）
    private List<ActionStepResult> stepResults; // 每步详细结果
}
```

### ActionErrorType 错误类型枚举

可能的错误类型：

| 错误码                     | 说明          | 常见原因               |
| -------------------------- | ------------- | ---------------------- |
| `UNKNOWN_ACTION`           | 未知的动作 ID | 拼写错误或版本不支持   |
| `MISSING_PARAMETER`        | 缺少必需参数  | 配置遗漏               |
| `INVALID_PARAMETER`        | 参数值无效    | 类型错误或超出范围     |
| `PLAYER_OFFLINE`           | 玩家不在线    | 异步延迟导致           |
| `INSUFFICIENT_PERMISSIONS` | 权限不足      | 指令执行被拒绝         |
| `ECONOMY_ERROR`            | 经济系统错误  | Vault 未安装或后端异常 |
| `INVENTORY_FULL`           | 背包已满      | giveitem/senditem 失败 |
| `EXECUTION_TIMEOUT`        | 执行超时      | 动作卡死或死循环       |

---

## Forge 集成示例

### 配方动作阶段

EmakiForge 的每个配方可以配置多个阶段的动作：

```yaml
recipes:
  weapon_physical.yml: |
    id: weapon_physical
    name: "物理武器锻造"
    
    # 各阶段动作
    start_actions:            # 开始锻造时
      - 'sendmessage text="<yellow>开始锻造...</yellow>"'
      - 'playsound sound=block.anvil.use volume=1.0 pitch=0.8'
    
    success_actions:          # 锻造成功时
      - 'usetemplate template=forge_success_common'
    
    failure_actions:          # 锻造失败时
      - 'usetemplate template=failure_common'
    
    guarantee_actions:        # 保底触发时
      - 'usetemplate template=guarantee_trigger'
```

### 品质动作

可以为不同品质配置专属动作：

```yaml
quality:
  tiers:
    - id: 完美
      actions:
        - 'sendmessage text="<light_purple><b>★ 完美品质! ★</b></light_purple>"'
        - 'sendtitle title="<light_purple>完美!</light_purple>" subtitle="<gray>极其罕见的品质</gray>"'
        - 'playsound sound=block.beacon.activate volume=2.0 pitch=1.2'
        - 'spawnparticle particle=ENCHANTED_HIT count=40 spread=1.5 offset_y=2.5'
    
    - id: 无暇
      actions:
        - 'sendmessage text="<gold><b>✦ 无暇品质! ✦</b></gold>"'
        - 'sendtitle title="<gold>无暇!</gold>" subtitle="<yellow>传说级品质</yellow>"'
        - 'playsound sound=ui.toast.challenge_complete volume=2.0 pitch=0.5'
        - 'spawnparticle particle=FIREWORKS_SPARK count=60 spread=2.0 offset_y=3.0'
```

### 可用上下文占位符（Forge）

| 占位符                     | 触发时机                  | 说明                                      |
| -------------------------- | ------------------------- | ----------------------------------------- |
| `%forge_result_item_name%` | success/failure/guarantee | 最终获得的物品名称                        |
| `%forge_quality_name%`     | success/guarantee         | 品质名称（粗糙/普通/优良/精良/完美/无暇） |
| `%forge_quality_tier%`     | success/guarantee         | 品质等级 ID                               |
| `%forge_materials_used%`   | start/success             | 使用的材料列表描述                        |
| `%forge_player_name%`      | all                       | 执行锻造的玩家名称                        |

---

## 最佳实践与注意事项

### ✅ 适合放进动作系统的内容

- **用户反馈** - 消息、音效、粒子、标题等视觉/听觉反馈
- **简单逻辑** - 条件判断、概率、简单的数值操作
- **可配置行为** - 服务端管理员经常调整的内容
- **跨插件交互** - 通过指令与其他插件通信

### ❌ 不适合强行塞进动作系统的内容

- **复杂业务逻辑** - 多步骤、有状态的流程（应该写 Java 代码）
- **高性能要求** - 每秒数百次调用的热路径（应该直接硬编码）
- **数据一致性敏感** - 涉及事务的操作（应该用数据库 + 代码）
- **安全性关键** - 权限验证、防作弊等（应该在代码层面保证）

### 📝 编写技巧

**1. 使用模板复用通用逻辑：**
```yaml
# 好的做法
success_actions:
  - 'usetemplate template=forge_success_common'

# 不好的做法（重复代码）
success_actions:
  - 'sendmessage text="..."'
  - 'sendmessage text="..."'
  - 'playsound ...'
  - ...（复制粘贴 10 行）
```

**2. 合理使用延迟创造节奏感：**
```yaml
# 制造悬念
sendmessage text="<yellow>锻造中...</yellow>"
@delay=30t playsound sound=block.anvil.land volume=1.0 pitch=1.0
@delay=40t playsound sound=block.anvil.land volume=1.0 pitch=1.2
@delay=50t sendmessage text="<green>完成!</green>"
```

**3. 组合多种反馈增强体验：**
```yaml
# 视觉 + 听觉 + 触觉（击退）
sendmessage text="<green>✓ 成功!</green>"
sendactionbar text="<aqua>+1 强化等级</aqua>" duration=40
playsound sound=entity.player.levelup volume=1.0 pitch=1.5
spawnparticle particle=HEART count=15 spread=0.8 offset_y=2.0
```

**4. 使用容错标记提高健壮性：**
```yaml
# 关键操作必须成功
givemoney amount=1000

# 非关键操作容错
@ignore_failure giveitem item="minecraft:diamond" amount=64
@ignore_failure sendmessage text="<gray>（背包可能已满）</gray>"
```

### 🔍 常见问题排查

<details>
<summary><b>Q: 动作没有执行？</b></summary>

排查清单：
1. 检查拼写是否正确（动作 ID 区分大小写吗？→ 不区分，但建议小写）
2. 检查 `@if` 条件是否满足（开启调试模式查看）
3. 检查 `@chance` 是否触发了
4. 查看控制台是否有错误日志
5. 确认配置文件格式是否正确（YAML 缩进）

</details>

<details>
<summary><b>Q: 占位符没有被替换？</b></summary>

可能原因：
1. 该上下文中不存在此占位符（查看可用占位符表）
2. PAPI 未安装但使用了 PAPI 变量
3. 占位符拼写错误（区分大小写）
4. 变量值为 null 或未初始化

**调试方法：**
```yaml
action:
  debug: true  # 开启后会输出每个动作的解析过程
```

</details>

<details>
<summary><b>Q: MiniMessage 格式不生效？</b></summary>

确认事项：
1. 使用的是 v3.1.0+ 版本（旧版不支持 Adventure API）
2. 标签格式正确：`<color>`, `<bold>`, `<italic>` 等
3. 特殊字符已转义：`<` → `\<`, `>` -> `\>` （如果在某些上下文中）

**常见标签参考：**
```xml
<color>          <!-- 颜色：red, blue, green, gold, aqua 等 -->
<bold>           <!-- 粗体 -->
<italic>         <!-- 斜体 -->
<underlined>     <!-- 下划线 -->
<strikethrough>  <!-- 删除线 -->
<obfuscated>     <!-- 乱码/闪烁 -->
<reset>          <!-- 重置格式 -->
<gradient=color:color>  <!-- 渐变色 -->
<rainbow>        <!-- 彩虹色 -->
<font:font_id>   <!-- 自定义字体 -->
```

</details>

<details>
<summary><b>Q: 模板嵌套报错？</b></summary>

检查项：
1. 嵌套深度不超过 3 层
2. 模板 ID 存在且拼写正确
3. 无循环引用（A → B → A）
4. 传递的参数名与模板定义匹配

</details>

---

## 相关文档

- [GUI 系统](./EmakiCoreLib-GUI-System.md)
- [物品源](./EmakiCoreLib-Item-Sources.md)
- [Forge 配方](./EmakiForge-Recipes.md)
- [Strengthen 系统](./EmakiStrengthen-Strengthening-System.md)
