# CoreLib Action System

动作系统(Action System)是 EmakiCoreLib 提供的一套可配置动作系统，允许将消息通知、经济操作、指令执行、玩家状态变更、音效播放、粒子效果等行为流程写入 YAML 配置。

它支持条件判断、概率触发、延迟调度、模板复用、占位符替换等常见功能，适合把“服主想改、策划常调”的反馈逻辑从硬编码里拆出来。

***

## 目录

- [CoreLib Action System](#corelib-action-system)
  - [目录](#目录)
  - [一行动动的结构](#一行动动的结构)
    - [语法格式](#语法格式)
    - [词法规则](#词法规则)
  - [控制前缀](#控制前缀)
    - [@if 条件判断](#if-条件判断)
    - [@chance 概率执行](#chance-概率执行)
    - [@delay 延迟执行](#delay-延迟执行)
    - [@ignore\_failure 容错标记](#ignore_failure-容错标记)
  - [内置动作完整参考](#内置动作完整参考)
    - [消息类(message)](#消息类message)
      - [sendmessage — 发送聊天消息](#sendmessage--发送聊天消息)
      - [broadcastmessage — 全服广播](#broadcastmessage--全服广播)
      - [sendtitle — 发送标题](#sendtitle--发送标题)
      - [sendactionbar — 发送 ActionBar 消息](#sendactionbar--发送-actionbar-消息)
    - [表现类(feedback)](#表现类feedback)
      - [playsound — 播放声音](#playsound--播放声音)
      - [spawnparticle — 生成粒子效果](#spawnparticle--生成粒子效果)
    - [经济类(economy)](#经济类economy)
      - [givemoney — 给予货币](#givemoney--给予货币)
      - [takemoney — 扣除货币](#takemoney--扣除货币)
      - [setmoney — 设置货币余额](#setmoney--设置货币余额)
    - [物品类(item)](#物品类item)
      - [createitem — 创建临时物品](#createitem--创建临时物品)
      - [edititem — 编辑临时物品](#edititem--编辑临时物品)
      - [senditem — 发送临时物品](#senditem--发送临时物品)
      - [clearitem — 清空指定槽位物品](#clearitem--清空指定槽位物品)
    - [状态类(player)](#状态类player)
      - [heal — 治疗玩家](#heal--治疗玩家)
      - [damage — 对玩家造成伤害](#damage--对玩家造成伤害)
      - [sethealth — 设置玩家生命值](#sethealth--设置玩家生命值)
      - [giveexp — 给予经验](#giveexp--给予经验)
      - [takeexp — 扣除经验](#takeexp--扣除经验)
      - [setexp — 设置经验](#setexp--设置经验)
      - [givepotioneffect — 赋予药水效果](#givepotioneffect--赋予药水效果)
      - [removepotioneffect — 移除药水效果](#removepotioneffect--移除药水效果)
      - [clearpotioneffects — 清除全部药水效果](#clearpotioneffects--清除全部药水效果)
      - [teleport — 传送玩家](#teleport--传送玩家)
    - [指令类(command)](#指令类command)
      - [runcommandasplayer — 以玩家身份执行指令](#runcommandasplayer--以玩家身份执行指令)
      - [runcommandasop — 以临时 OP 身份执行指令](#runcommandasop--以临时-op-身份执行指令)
      - [runcommandasconsole — 以控制台身份执行指令](#runcommandasconsole--以控制台身份执行指令)
    - [模板类(template)](#模板类template)
      - [usetemplate — 展开动作模板](#usetemplate--展开动作模板)
  - [参数类型系统](#参数类型系统)
  - [占位符与变量解析](#占位符与变量解析)
    - [上下文占位符](#上下文占位符)
    - [行内变量替换](#行内变量替换)
    - [PlaceholderAPI 集成](#placeholderapi-集成)
  - [条件表达式](#条件表达式)
    - [表达式格式](#表达式格式)
    - [多条件模式](#多条件模式)
  - [模板系统](#模板系统)
    - [配置入口](#配置入口)
    - [模板定义与引用](#模板定义与引用)
    - [模板传参机制](#模板传参机制)
    - [嵌套深度限制](#嵌套深度限制)
  - [执行模型](#执行模型)
    - [同步执行(SYNC)](#同步执行sync)
    - [异步 IO(ASYNC\_IO)](#异步-ioasync_io)
    - [超时控制](#超时控制)
  - [结果与错误处理](#结果与错误处理)
    - [ActionResult](#actionresult)
    - [ActionBatchResult](#actionbatchresult)
    - [ActionStepResult](#actionstepresult)
    - [ActionErrorType 错误类型枚举](#actionerrortype-错误类型枚举)
  - [Forge 集成示例](#forge-集成示例)
    - [配方动作阶段](#配方动作阶段)
    - [品质动作](#品质动作)
    - [可用上下文占位符](#可用上下文占位符)
  - [最佳实践与注意事项](#最佳实践与注意事项)
    - [适合放进动作系统的内容](#适合放进动作系统的内容)
    - [不适合强行塞进动作系统的内容](#不适合强行塞进动作系统的内容)
    - [常见问题排查](#常见问题排查)

***

## 一行动动的结构

### 语法格式

```text
@if="条件" @chance=50% @delay=10t @ignore_failure actionId key=value key="quoted value"
```

- 控制前缀 (`@` 开头): 必须出现在动作 ID 之前，用于控制是否/何时执行
- 动作 ID: 第一个非 `@` 开头的 token，标识要执行的动作 (小写)
- 参数: `key=value` 格式，值可使用引号包裹以包含空格

### 词法规则

| 特性             | 说明                           | 示例                             |
| ---------------- | ------------------------------ | -------------------------------- |
| 引号字符串       | 使用 `"` 或 `'` 包裹含空格的值 | `text="hello world"`             |
| 转义字符         | 在引号内使用 `\` 转义          | `text="line1\nline2"`            |
| 支持 `\n`        | 换行符                         | —                                |
| 支持 `\t`        | 制表符                         | —                                |
| 支持 `\\`        | 反斜杠本身                     | —                                |
| 注略跳过         | 空行和 `#` 开头的行被忽略      | `# 这是一条注释`                 |
| 控制前缀去重检测 | 同一控制前缀不能重复出现       | `@if=... @if=...` → 抛出语法异常 |

***

## 控制前缀

### @if 条件判断

只有当条件表达式求值为 `true` 时才执行该动作。条件表达式支持数值比较、字符串相等判断，以及单行 `&&` / `||` 逻辑组合。

支持的运算符:

| 运算符 | 含义     | 适用类型      |
| ------ | -------- | ------------- |
| `==`   | 等于     | 数值 / 字符串 |
| `!=`   | 不等于   | 数值 / 字符串 |
| `<`    | 小于     | 仅数值        |
| `<=`   | 小于等于 | 仅数值        |
| `>`    | 大于     | 仅数值        |
| `>=`   | 大于等于 | 仅数值        |

示例:

```yaml
# 数值比较
- '@if="%forge_multiplier% >= 1.15" sendmessage text="<gold>完美锻造!"'

# 字符串比较
- '@if="%forge_error_key% == forge.error.action_failed" sendmessage text="<red>操作失败: %forge_failure_reason%</red>"'

# 单行逻辑与
- '@if="%forge_multiplier% >= 1.15 && %forge_quality_count% >= 3" sendmessage text="<gold>高品质锻造!</gold>"'

# 单行逻辑或
- '@if="%player_world% == world || %player_world% == world_nether" sendmessage text="<yellow>你位于允许区域</yellow>"'

# 结合占位符
- '@if="%player_name% == Admin" runcommandasop command="op %player_name%"
```

> 注意:
>
> 1. 条件中的占位符会在求值前被解析。
> 2. `&&` 的优先级高于 `||`，当前版本不支持括号嵌套。
> 3. 如果条件表达式无法解析为有效条件，返回 `null`，该动作将被视为失败。

### @chance 概率执行

以指定概率决定是否执行。支持百分比(`%` 后缀)和小数两种写法，低概率小数也可直接使用。

```yaml
# 50% 概率执行
- "@chance=50% spawnparticle particle=FLAME count=10"

# 0.3 (30%) 概率执行
- "@chance=0.3 givemoney amount=100"

# 0.001 (0.1%) 概率执行
- "@chance=0.001 sendmessage text=\"<gold>你触发了极低概率事件!</gold>\""

# 稀有掉落示例
- '@chance=5% sendtitle title="<yellow><bold>稀有!" subtitle="你获得了特殊奖励"'
```

取值范围:

`0.0 ~ 1.0` 或 `0% ~ 100%`。超出范围视为无效参数。

内部会按高精度概率阈值进行判定，因此像 `0.001` 这类千分之一概率可以稳定表达并被正确执行。

### @delay 延迟执行

在指定延迟后再执行动作。支持三种时间单位:

| 单位        | 说明                          | 示例                       |
| ----------- | ----------------------------- | -------------------------- |
| `t` (ticks) | Minecraft tick，1 tick = 50ms | `@delay=10t` = 500ms       |
| `s` (秒)    | 秒                            | `@delay=2s` = 40 ticks     |
| `ms` (毫秒) | 毫秒(会转换为最近的 tick)     | `@delay=1000ms` ≈ 20 ticks |

```yaml
# 先发消息，10 tick 后播放音效
- 'sendmessage text="<green>锻造成功!</green>"'
- "@delay=10t playsound sound=minecraft:entity.experience_orb.pickup volume=0.8 pitch=1.2"

# 2 秒后发送标题
- '@delay=2s sendtitle title="<gold>完成" subtitle="奖励已发放"'

# 连续延迟动画效果
- 'sendactionbar text="<gray>准备中...</gray>"'
- '@delay=20t sendactionbar text="<yellow>正在锻造...</yellow>"'
- '@delay=40t sendactionbar text="<green>完成!</green>"'
```

> 注意: 当 `@delay > 0` 时，动作会被调度到 Bukkit Scheduler 的 `runTaskLater` 中执行，不再受默认超时约束。

### @ignore\_failure 容错标记

当当前动作执行失败时，不阻断，后续动作的继续执行。默认情况下(不带此标记)，一旦某个动作失败且 `stopOnFailure=true`，整批动作将终止。

```yaml
# 即使 givemoney 失败(如经济插件未安装)，后续消息仍会正常发送
- "@ignore_failure givemoney amount=100"
- 'sendmessage text="<green>感谢参与!</green>"'

# 尝试多种经济方案
- "@ignore_failure givemoney amount=100 provider=vault"
- "@ignore_failure givemoney amount=100 provider=coinsengine currency=points"
- 'sendmessage text="<green>奖励已发放</green>"'
```

***

## 内置动作完整参考

系统共注册 27 个内置动作，分为 7 个类别。以下为每个动作的完整参数说明和使用示例。

### 消息类(message)

#### sendmessage — 发送聊天消息

向目标玩家发送一条 MiniMessage 格式的聊天消息。

| 参数   | 类型   | 必填 | 默认值 | 说明                                |
| ------ | ------ | ---- | ------ | ----------------------------------- |
| `text` | STRING | ✅    | —      | 消息文本(支持 MiniMessage 和占位符) |

```yaml
- 'sendmessage text="<green>成功获得 %forge_result_item_name%</green>"'
- 'sendmessage text="<gradient:#5e4fa2:#f79459>欢迎回来, %player_name%!</gradient>"'
```

#### broadcastmessage — 全服广播

向服务器所有在线玩家广播一条 MiniMessage 格式消息。

| 参数   | 类型   | 必填 | 默认值 | 说明     |
| ------ | ------ | ---- | ------ | -------- |
| `text` | STRING | ✅    | —      | 广播文本 |

```yaml
- 'broadcastmessage text="<gold>%player_name%</gold> <yellow>刚刚完成了一次锻造!</yellow>"'
- 'broadcastmessage text="<color:#4B64C8>%player_name%锻造出了一个无暇品质的<show_item></color>"'
```

#### sendtitle — 发送标题

向玩家发送标题(Title)和副标题(Subtitle)。

| 参数       | 类型   | 必填 | 默认值 | 说明       |
| ---------- | ------ | ---- | ------ | ---------- |
| `title`    | STRING | ✅    | —      | 主标题文本 |
| `subtitle` | STRING | ❌    | `""`   | 副标题文本 |
| `fade_in`  | TIME   | ❌    | `10t`  | 淡入时间   |
| `stay`     | TIME   | ❌    | `40t`  | 停留时间   |
| `fade_out` | TIME   | ❌    | `10t`  | 淡出时间   |

```yaml
- 'sendtitle title="<gold><bold>锻造成功!" subtitle="你获得了 %forge_result_item_name%" fade_in=10t stay=60t fade_out=20t'
- 'sendtitle title="<red>失败" subtitle="材料不足"'
```

#### sendactionbar — 发送 ActionBar 消息

在玩家屏幕上方(经验条位置)显示一条临时消息。

| 参数   | 类型   | 必填 | 默认值 | 说明           |
| ------ | ------ | ---- | ------ | -------------- |
| `text` | STRING | ✅    | —      | ActionBar 文本 |

```yaml
- 'sendactionbar text="<gray>烈焰之力正在熔铸...</gray>"'
- 'sendactionbar text="<green>HP: %player_health% / %player_max_health%</green>"'
```

***

### 表现类(feedback)

#### playsound — 播放声音

在玩家当前位置播放一个声音效果。

| 参数     | 类型   | 必填 | 默认值 | 说明                                                  |
| -------- | ------ | ---- | ------ | ----------------------------------------------------- |
| `sound`  | STRING | ✅    | —      | 声音键名(如 `minecraft:entity.experience_orb.pickup`) |
| `volume` | DOUBLE | ❌    | `1.0`  | 音量 (0.0\~)                                          |
| `pitch`  | DOUBLE | ❌    | `1.0`  | 音高 (0.5\~2.0)                                       |

```yaml
- "playsound sound=minecraft:entity.experience_orb.pickup volume=0.8 pitch=1.2"
- "playsound sound=minecraft:block.anvil.use volume=1 pitch=1"
- "playsound sound=minecraft:entity.player.levelup volume=2 pitch=1.5"
```

#### spawnparticle — 生成粒子效果

在指定位置生成粒子效果。

| 参数       | 类型    | 必填 | 默认值   | 说明                                                     |
| ---------- | ------- | ---- | -------- | -------------------------------------------------------- |
| `particle` | STRING  | ✅    | —        | 粒子名称(如 `FLAME`、`HEART`)                            |
| `count`    | INTEGER | ❌    | `1`      | 粒子数量                                                 |
| `target`   | STRING  | ❌    | `player` | 目标类型: `player`(玩家位置)/ `location`(指定坐标)       |
| `world`    | STRING  | ❌    | `""`     | 世界名称(`target=location` 时可用，留空则用玩家所在世界) |
| `x`        | STRING  | ❌    | `""`     | X 坐标(支持相对坐标 `~`)                                 |
| `y`        | STRING  | ❌    | `""`     | Y 坐标                                                   |
| `z`        | STRING  | ❌    | `""`     | Z 坐标                                                   |
| `offset_x` | DOUBLE  | ❌    | `0`      | X 方向随机偏移                                           |
| `offset_y` | DOUBLE  | ❌    | `0`      | Y 方向随机偏移                                           |
| `offset_z` | DOUBLE  | ❌    | `0`      | Z 方向随机偏移                                           |
| `extra`    | DOUBLE  | ❌    | `0`      | 额外数据(通常为粒子速度)                                 |

```yaml
# 在玩家位置生成火焰粒子
- "spawnparticle particle=FLAME count=10 offset_x=0.5 offset_y=0.5 offset_z=0.5"

# 在指定坐标生成心形粒子
- "spawnparticle particle=HEART target=location x=~ y=~2 z=~ count=5"

# 在指定世界生成粒子
- "spawnparticle particle=ENCHANT target=location world=world_nether x=100 y=64 z=-200 count=20 extra=1"
```

坐标格式说明:

- 绝对坐标: `x=100 y=64 z=-200`
- 相对坐标: `x=~ y=~2 z=~` (`~` 表示基于玩家当前位置的偏移)
- 相对偏移: `x=~-5 y=~10` (在玩家坐标基础上偏移)

***

### 经济类(economy)

支持 Vault 和 CoinsEngine 两个后端经济提供商。

#### givemoney — 给予货币

| 参数       | 类型   | 必填 | 默认值 | 说明                                         |
| ---------- | ------ | ---- | ------ | -------------------------------------------- |
| `amount`   | DOUBLE | ✅    | —      | 金额                                         |
| `provider` | STRING | ❌    | `auto` | 经济提供商: `auto` / `vault` / `coinsengine` |
| `currency` | STRING | ❌    | `""`   | 货币种类(CoinsEngine 必填)                   |

```yaml
# 自动选择经济插件
- "givemoney amount=100"

# 指定 Vault
- "givemoney amount=500 provider=vault"

# 指定 CoinsEngine 及其货币
- "givemoney amount=200 provider=coinsengine currency=coins"
```

#### takemoney — 扣除货币

参数同 `givemoney`，执行扣除操作。余额不足时会返回 `INSUFFICIENT_BALANCE` 错误。

```yaml
- "takemoney amount=50 provider=vault"
- '@if="%player_balance% >= 100" takemoney amount=100'
```

#### setmoney — 设置货币余额

参数同 `givemoney`，直接设置为目标金额。

```yaml
- "setmoney amount=1000 provider=vault"
- "setmoney amount=250 provider=coinsengine currency=points"
```

经济提供商选择逻辑(provider=`auto`):

1. 如果指定了 `currency` → 选择 CoinsEngine
2. 如果未指定 `currency` → 选择 Vault
3. 对应提供商不可用 → 返回 `PROVIDER_UNAVAILABLE` 错误

***

### 物品类(item)

物品类动作共享同一份批次运行时临时仓库，适合先构建一个中间物品，再连续做名称或 Lore 修改，最后发给玩家。

#### createitem — 创建临时物品

| 参数          | 类型    | 必填 | 默认值 | 说明                                       |
| ------------- | ------- | ---- | ------ | ------------------------------------------ |
| `id`          | STRING  | ✅    | —      | 临时物品唯一标识                           |
| `source`      | STRING  | ✅    | —      | 物品源，支持所有 CoreLib `ItemSource` 简写 |
| `item`        | STRING  | ❌    | —      | `source` 的别名                            |
| `item_source` | STRING  | ❌    | —      | `source` 的别名                            |
| `amount`      | INTEGER | ❌    | `1`    | 创建数量                                   |

```yaml
- "createitem id=reward source=diamond_sword"
- "createitem id=mail_attachment item=ni-example_sword amount=2"
- "createitem id=rare_drop source=mmoitems-SWORD:ember_blade"
- "createitem id=rare_drop item=mi-SWORD:ember_blade"
```

常见物品源简写:

- 原版物品: `diamond_sword` / `minecraft-diamond_sword`
- MMOItems: `mmoitems-TYPE:ITEM_ID` / `mi-TYPE:ITEM_ID`
- NeigeItems: `neigeitems-item_id` / `ni-item_id`
- CraftEngine: `craftengine-namespace:item` / `ce-namespace:item`

#### edititem — 编辑临时物品

`edititem` 直接复用 [CoreLib Item Assembly](CoreLib-Item-Assembly) 里的 `name_modifications` / `lore_actions` 语义，只是把单条操作改成动作参数。

| 参数        | 类型   | 必填 | 默认值 | 说明                      |
| ----------- | ------ | ---- | ------ | ------------------------- |
| `id`        | STRING | ✅    | —      | 要编辑的临时物品 ID       |
| `target`    | STRING | ✅    | —      | 编辑目标：`name` / `lore` |
| `operation` | STRING | ✅    | —      | 规范操作名                |

`target=name` 时常用字段：

- `value`
- `regex_pattern`
- `replacement`

`target=lore` 时常用字段：

- `content`
- `target_pattern`
- `regex_pattern`
- `ignore_case`
- `inherit_style`
- `on_not_found`

当前只接受规范字段和规范操作名，不再支持旧别名。

当需要写多行 Lore 时，可以在引号里使用 `\n`：

```yaml
- 'edititem id=reward target=name operation=prepend_prefix value="<gold>[奖励]</gold> "'
- 'edititem id=reward target=lore operation=append content="<gray>邮件附件</gray>\n<yellow>请及时领取</yellow>"'
- 'edititem id=reward target=lore operation=search_insert_below[2] target_pattern="基础属性" content="<red>攻击: +12</red>"'
```

#### senditem — 发送临时物品

| 参数   | 类型    | 必填 | 默认值  | 说明                       |
| ------ | ------- | ---- | ------- | -------------------------- |
| `id`   | STRING  | ✅    | —       | 临时物品 ID                |
| `keep` | BOOLEAN | ❌    | `false` | 发送后是否保留在临时仓库中 |

发送时如果玩家背包已满，剩余物品会掉落在玩家脚下。

```yaml
- "senditem id=reward"
- "senditem id=preview keep=true"
```

#### clearitem — 清空指定槽位物品

| 参数                   | 类型   | 必填 | 默认值 | 说明                               |
| ---------------------- | ------ | ---- | ------ | ---------------------------------- |
| `slot`                 | STRING | ✅    | —      | 要清空的槽位                       |
| `source`               | STRING | ❌    | `""`   | 仅当槽位物品匹配指定物品源时才清空 |
| `item` / `item_source` | STRING | ❌    | —      | `source` 的别名                    |

支持的槽位写法：

- `mainhand` / `main_hand` / `hand`
- `offhand` / `off_hand`
- `helmet` / `chestplate` / `leggings` / `boots`
- `slot_0` 到 `slot_35`
- `hotbar_0` 到 `hotbar_8`
- 纯数字 `0` 到 `35`

```yaml
- "clearitem slot=mainhand source=diamond_sword"
- "clearitem slot=hotbar_0 item=ni-example_ticket"
```

***

### 状态类(player)

#### heal — 治疗玩家

恢复玩家生命值，不会超过最大生命值上限。

| 参数     | 类型   | 必填 | 默认值 | 说明   |
| -------- | ------ | ---- | ------ | ------ |
| `amount` | DOUBLE | ✅    | —      | 恢复量 |

```yaml
- "heal amount=10"
- "heal amount=%heal_amount%"
```

#### damage — 对玩家造成伤害

直接扣减玩家生命值，最低降至 0。

| 参数     | 类型   | 必填 | 默认值 | 说明   |
| -------- | ------ | ---- | ------ | ------ |
| `amount` | DOUBLE | ✅    | —      | 伤害量 |

```yaml
- "damage amount=5"
```

#### sethealth — 设置玩家生命值

将玩家生命值设为指定值，自动限制在 `[0, maxHealth]` 范围内。

| 参数     | 类型   | 必填 | 默认值   | 说明       |
| -------- | ------ | ---- | -------- | ---------- |
| `amount` | DOUBLE | ✅    | 当前血量 | 目标生命值 |

```yaml
- "sethealth amount=20"
- "sethealth amount=0" # 即刻击杀
```

#### giveexp — 给予经验

| 参数     | 类型    | 必填 | 默认值   | 说明                               |
| -------- | ------- | ---- | -------- | ---------------------------------- |
| `amount` | INTEGER | ✅    | —        | 经验数量                           |
| `mode`   | STRING  | ❌    | `points` | `points`(经验点数)/ `levels`(等级) |

```yaml
# 给予 500 经验点
- "giveexp amount=500 mode=points"

# 提升 2 级
- "giveexp amount=2 mode=levels"
```

#### takeexp — 扣除经验

参数同 `giveexp`，执行扣除操作。等级模式下直接降低等级；点数模式下降低总经验。

```yaml
- "takeexp amount=200 mode=points"
- "takeexp amount=1 mode=levels"
```

#### setexp — 设置经验

参数同 `giveexp`，将经验设置为指定值。

```yaml
- "setexp amount=0 mode=points" # 清空经验
- "setexp amount=10 mode=levels" # 设置为 10 级
```

#### givepotioneffect — 赋予药水效果

| 参数        | 类型    | 必填 | 默认值  | 说明                             |
| ----------- | ------- | ---- | ------- | -------------------------------- |
| `type`      | STRING  | ✅    | —       | 药水效果类型(如 `SPEED`、`JUMP`) |
| `level`     | INTEGER | ✅    | —       | 效果等级(1 = I, 2 = II, ...)     |
| `duration`  | TIME    | ✅    | —       | 持续时间                         |
| `ambient`   | BOOLEAN | ❌    | `false` | 是否为环境效果(更透明的粒子)     |
| `particles` | BOOLEAN | ❌    | `true`  | 是否显示粒子                     |
| `icon`      | BOOLEAN | ❌    | `true`  | 是否在 HUD 显示图标              |

```yaml
# 速度 II 持续 30 秒
- "givepotioneffect type=SPEED level=2 duration=30s"

# 跳跃提升 I 持续 60 秒，不显示粒子
- "givepotioneffect type=JUMP level=1 duration=60s particles=false"

# 夜视 5 分钟
- "givepotioneffect type=NIGHT_VISION level=1 duration=5m ambient=true"
```

药水效果 type 支持所有 Bukkit 原生 `PotionEffectType` [枚举值](https://jd.papermc.io/paper/1.21.11/org/bukkit/potion/PotionEffectType.html)。

> 注意: `level` 参数使用的显示等级是(1 = Level I)。

#### removepotioneffect — 移除药水效果

| 参数   | 类型   | 必填 | 默认值 | 说明             |
| ------ | ------ | ---- | ------ | ---------------- |
| `type` | STRING | ✅    | —      | 要移除的效果类型 |

```yaml
- "removepotioneffect type=BLINDNESS"
- "removepotioneffect type=POISON"
```

#### clearpotioneffects — 清除全部药水效果

无参数。移除玩家身上所有活跃的药水效果。

```yaml
- "clearpotioneffects"
```

#### teleport — 传送玩家

| 参数    | 类型   | 必填 | 默认值   | 说明                      |
| ------- | ------ | ---- | -------- | ------------------------- |
| `x`     | STRING | ✅    | —        | X 坐标(支持 `~` 相对坐标) |
| `y`     | STRING | ✅    | —        | Y 坐标                    |
| `z`     | STRING | ✅    | —        | Z 坐标                    |
| `world` | STRING | ❌    | 当前世界 | 目标世界名称              |
| `yaw`   | DOUBLE | ❌    | `0`      | 偏航角                    |
| `pitch` | DOUBLE | ❌    | `0`      | 俯仰角                    |

```yaml
# 传送到绝对坐标
- "teleport x=100 y=64 z=-200 world=world yaw=0 pitch=0"

# 传送相对位移(向前 5 格，向上 2 格)
- "teleport x=~5 y=~2 z=~"

# 传送到主世界出生点
- "teleport x=0 y=80 z=0 world=world yaw=180 pitch=0"
```

***

### 指令类(command)

#### runcommandasplayer — 以玩家身份执行指令

以目标玩家的身份 dispatch 一条指令(等价于玩家自己在聊天框输入)。

| 参数      | 类型   | 必填 | 默认值 | 说明                           |
| --------- | ------ | ---- | ------ | ------------------------------ |
| `command` | STRING | ✅    | —      | 要执行的指令(自动去除前导 `/`) |

```yaml
- 'runcommandasplayer command="kit starter"'
- 'runcommandasplayer command="tpa Admin"'
```

#### runcommandasop — 以临时 OP 身份执行指令

临时将玩家设为 OP，执行指令后立即还原权限状态。。。请谨慎使用此动作。。。

| 参数      | 类型   | 必填 | 默认值 | 说明         |
| --------- | ------ | ---- | ------ | ------------ |
| `command` | STRING | ✅    | —      | 要执行的指令 |

```yaml
- 'runcommandasop command="gamemode creative"'
- 'runcommandasop command="fly on"'
```

> 安全提示: 此动作使用 `try-finally` 确保 OP 状态一定会被还原，即使指令执行抛出异常也不会留下 OP 权限泄露。

#### runcommandasconsole — 以控制台身份执行指令

以控制台(ConsoleSender)的身份 dispatch 指令。无需玩家上下文即可执行。

| 参数      | 类型   | 必填 | 默认值 | 说明         |
| --------- | ------ | ---- | ------ | ------------ |
| `command` | STRING | ✅    | —      | 要执行的指令 |

```yaml
- 'runcommandasconsole command="say 服务器公告: %player_name% 完成了锻造!"'
- 'runcommandasconsole command="title @a title {\"text\":\"全服事件!\"}"'
```

***

### 模板类(template)

#### usetemplate — 展开动作模板

将预定义的动作模板展开并内联执行。模板内的每一行都作为独立动作按顺序执行。

| 参数     | 类型   | 必填 | 默认值 | 说明                                              |
| -------- | ------ | ---- | ------ | ------------------------------------------------- |
| `name`   | STRING | ✅    | —      | 模板名称(对应 `action.templates` 下的键名)        |
| `with.*` | STRING | ❌    | —      | 传递给模板的参数(见[模板传参机制](#模板传参机制)) |

```yaml
# 引用名为 "forge_success_common" 的模板
- "usetemplate name=forge_success_common"

# 带自定义参数的模板调用
- "usetemplate name=reward_common with.item_name=传奇之剑 with.rarity=SSR"
```

***

## 参数类型系统

每个动作的参数都有明确的类型定义，在执行前会进行验证。

| 类型      | 说明       | 有效示例                    | 无效示例      |
| --------- | ---------- | --------------------------- | ------------- |
| `STRING`  | 任意字符串 | `"hello"`, `foo_bar`        | (全部有效)    |
| `INTEGER` | 整数       | `42`, `-5`, `0`             | `3.14`, `abc` |
| `DOUBLE`  | 浮点数     | `3.14`, `-0.5`, `100`       | `abc`         |
| `BOOLEAN` | 布尔值     | `true`, `false`             | `yes`, `1`    |
| `TIME`    | 时间值     | `10t`, `2s`, `1000ms`, `30` | `abc`         |

TIME 类型详细说明:

| 格式     | 含义               | 转换公式                    |
| -------- | ------------------ | --------------------------- |
| `10t`    | 10 ticks           | 10 × 50ms = 500ms           |
| `2s`     | 2 秒               | 2 × 20 = 40 ticks           |
| `1000ms` | 1000 毫秒          | round(1000 / 50) = 20 ticks |
| `30`     | 纯数字默认为 ticks | 30 ticks                    |

***

## 占位符与变量解析

动作参数在执行前会经过 三层占位符解析器链 依次处理:

```mermaid
flowchart LR
    A["原始文本"] --> B["上下文占位符<br/>(%key%)"]
    B --> C["行内变量<br/>(<show_item>)"]
    C --> D["PlaceholderAPI<br/>(%papi_placeholder%)"]
    D --> E["最终文本"]
    
    style A fill:#e3f2fd
    style B fill:#fff9c4
    style C fill:#e8f5e9
    style D fill:#fce4ec
    style E fill:#f3e5f5
```

### 上下文占位符

格式为 `%key%`。

系统内置占位符(无需额外注入):

| 占位符           | 说明             | 示例值                                 |
| ---------------- | ---------------- | -------------------------------------- |
| `%player_name%`  | 玩家名称         | `Steve`                                |
| `%player_uuid%`  | 玩家 UUID        | `550e8400-e29b-41d4-a716-446655440000` |
| `%player_world%` | 玩家所在世界名称 | `world`                                |
| `%player_x%`     | 玩家 X 坐标      | `123.45`                               |
| `%player_y%`     | 玩家 Y 坐标      | `64.0`                                 |
| `%player_z%`     | 玩家 Z 坐标      | `-789.0`                               |
| `%phase%`        | 当前执行阶段     | `success`, `failure`, `pre` 等         |

外部注入的占位符:

例如 Forge 模块注入的占位符:

| 占位符                     | 说明                      |
| -------------------------- | ------------------------- |
| `%forge_recipe_id%`        | 配方 ID                   |
| `%forge_recipe_name%`      | 配方显示名称              |
| `%forge_source_item_name%` | 基础物品名称              |
| `%forge_result_item_name%` | 结果物品名称              |
| `%forge_quality%`          | 品质名称                  |
| `%forge_multiplier%`       | 品质倍率(格式化后)        |
| `%forge_multiplier_raw%`   | 品质倍率(原始值)          |
| `%forge_error_key%`        | 错误键名                  |
| `%forge_failure_reason%`   | 失败原因                  |
| `%forge_show_item%`        | 物品悬浮展示(Hover Event) |
| `%show_item%`              | 同上(别名)                |

### 行内变量替换

| 标记          | 替换来源                      | 用途                         |
| ------------- | ----------------------------- | ---------------------------- |
| `<show_item>` | 上下文中的 `show_item` 占位符 | 在消息中插入物品悬浮展示组件 |

```yaml
- 'broadcastmessage text="%player_name% 获得了 <show_item>"'
```

### PlaceholderAPI 集成

当服务端安装了 PlaceholderAPI 插件时，这意味着所有 PAPI 占位符(如 `%someplugin_player_balance%`)都可以直接在动作中使用。

解析顺序保证:

上下文占位符 → 行内变量 → PAPI。这意味着如果你定义了一个与 PAPI 同名的上下文占位符，上下文版本会优先生效。

***

## 条件表达式

[@if 控制前缀](#if-条件判断) 中的条件由 `ConditionEvaluator` 求值。

### 表达式格式

```
左值 运算符 右值
```

也可以在单行中使用逻辑组合:

```yaml
@if="%forge_multiplier% >= 1.15 && %forge_quality_count% >= 3"
@if="%player_world% == world || %player_world% == world_nether"
```

数值比较

(左右值均可解析为数字时自动启用):

```yaml
@if="%forge_multiplier% >= 1.15"
@if="%player_health% < 10"
@if="%forge_quality_count% == 5"
```

字符串相等

(任一值不可解析为数字或使用了 `==`/`!=`):

```yaml
@if="%forge_error_key% == forge.error.action_failed"
@if="%player_world% != world_nether"
```

字符串值需要用引号包裹(右值为字面量字符串时):

```yaml
@if='%phase% == "success"'
```

逻辑组合规则:

- `&&` 表示逻辑与，要求左右条件都为 `true`
- `||` 表示逻辑或，要求左右任一条件为 `true`
- 当前按 `&&` 高于 `||` 的优先级解析，不支持括号表达式

### 多条件模式

`ConditionEvaluator` 还支持批量条件评估(主要用于 Forge 等外部模块的条件检查):

| 模式           | 说明               |
| -------------- | ------------------ |
| `all_of`(默认) | 所有条件都必须通过 |
| `any_of`       | 任一条件通过即可   |
| `at_least N`   | 至少 N 个条件通过  |
| `exactly N`    | 恰好 N 个条件通过  |

***

## 模板系统

### 配置入口

模板定义在 CoreLib 的 `config.yml` 的 `action.templates` 节下:

```yaml
action:
  debug: false
  templates:
    forge_success_common:
      - 'sendmessage text="<green>成功获得 %forge_result_item_name%</green>"'
      - "@delay=10t playsound sound=minecraft:entity.experience_orb.pickup volume=0.8 pitch=1.2"

    reward_common:
      - 'sendmessage text="<yellow>恭喜获得奖励!</yellow>"'
      - "givemoney amount=%reward_amount%"
      - "playsound sound=minecraft:entity.player.levelup volume=1 pitch=1.5"
```

修改配置后需调用 `reloadActionSystem()` 或重载插件使新模板生效。

### 模板定义与引用

```yaml
# ===== 定义(config.yml 中)=====
action:
  templates:
    common_success_feedback:
      - 'sendmessage text="<green>%custom_msg%</green>"'
      - 'playsound sound=minecraft:entity.experience_orb.pickup volume=0.8 pitch=1.2'
      - 'spawnparticle particle=ENCHANT count=15 offset_x=1 offset_y=1 offset_z=1'

    full_heal:
      - 'heal amount=9999'
      - 'clearpotioneffects'
      - 'sendmessage text="<aqua>已完全恢复!</aqua>"'

# ===== 引用(配方/其他配置中)=====
action:
  success:
    - 'usetemplate name=common_success_feedback with.custom_msg=锻造大获全胜!'
    - 'usetemplate name=full_heal'
```

### 模板传参机制

调用 `usetemplate` 时，可以通过 `with.*` 前缀向模板传递参数。这些参数在模板内部以 `%template_xxx%` 形式的占位符访问。

传递机制:

```yaml
# 调用处
- 'usetemplate name=my_template with.item_name=炎龙剑 with.rarity=SSR with.amount=500'

# 模板定义处(action.templates.my_template)
my_template:
  - 'sendmessage text="你获得了 <yellow>%template_item_name%</yellow> (<green>%template_rarity%</green>)"'
  - 'givemoney amount=%template_amount%'
```

映射规则:

- 调用时 `with.item_name=xxx` → 模板内 `%template_item_name%`
- 调用时 `with.rarity=xxx` → 模板内 `%template_rarity%`
- 所有 `with.*` 参数会自动添加 `template_` 前缀后注入模板的 ActionContext

### 嵌套深度限制

模板支持嵌套引用(模板内再调用 `usetemplate`)，但最大嵌套深度为 8 层。超出限制将返回 `INVALID_STATE` 错误，防止无限递归。

深度追踪通过 `ActionContext` 的 `action_template_depth` 属性实现，每进入一层模板深度 +1。

***

## 执行模型

### 同步执行(SYNC)

默认模式

动作在 Bukkit 主线程上执行，安全地调用所有 Bukkit API。

适用场景:

- 操作玩家实体(发送消息、修改血量、给予效果等)
- 操作服务端世界/方块实体
- 调用大部分 Bukkit/Spigot API

### 异步 IO(ASYNC\_IO)

动作在线程池中异步执行。适用于文件读写、网络请求、数据库查询等耗时操作。

> 注意: 当前所有 27 个内置动作均使用 `SYNC` 模式。`ASYNC_IO` 主要面向开发者自定义动作时使用。

### 超时控制

每个动作可以声明超时时间(默认 30 秒 )。超时后动作将被强制中断并返回超时错误。

超时可通过以下方式自定义:

1. 动作级别: 在 `Action.timeoutMillis()` 中声明
2. 上下文级别: 通过 `ActionContext.withAttribute("action_timeout_millis", 5000L)` 设置毫秒级超时
3. 上下文级别: 通过 `ActionContext.withAttribute("action_timeout_seconds", 10L)` 设置秒级超时

> 注意: 当 `@delay > 0` 时，动作走 Bukkit Scheduler 延迟调度路径，，，不受默认超时约束，，(但仍有 Forge 层面的全局 30 秒超时保护)。

***

## 结果与错误处理

### ActionResult

单次动作执行的返回结果:

| 字段           | 类型                                             | 说明                              |
| -------------- | ------------------------------------------------ | --------------------------------- |
| `success`      | boolean                                          | 是否成功                          |
| `skipped`      | boolean                                          | 是否被跳过(条件不通过/概率未命中) |
| `errorType`    | [ActionErrorType](#actionerrortype-错误类型枚举) | 错误类型(成功时为 `NONE`)         |
| `errorMessage` | String                                           | 错误描述信息                      |
| `data`         | Map                                              | 附加数据                          |

工厂方法:

- `ActionResult.ok()` — 成功
- `ActionResult.ok(data)` — 成功带附加数据
- `ActionResult.skipped(reason)` — 被跳过
- `ActionResult.failure(errorType, message)` — 失败

### ActionBatchResult

一批动作顺序执行的聚合结果:

| 字段      | 类型                    | 说明                 |
| --------- | ----------------------- | -------------------- |
| `success` | boolean                 | 全部成功(无失败步骤) |
| `steps`   | List\<ActionStepResult> | 每一步的执行结果     |

可通过 `firstFailure()` 快速定位第一个失败的步骤。

### ActionStepResult

单步执行记录:

| 字段         | 类型         | 说明            |
| ------------ | ------------ | --------------- |
| `lineNumber` | int          | 行号(从 1 开始) |
| `rawLine`    | String       | 原始动作行文本  |
| `actionId`   | String       | 动作 ID         |
| `result`     | ActionResult | 执行结果        |

### ActionErrorType 错误类型枚举

| 错误类型               | 说明         | 触发场景                             |
| ---------------------- | ------------ | ------------------------------------ |
| `NONE`                 | 无错误       | 成功或跳过                           |
| `INVALID_ARGUMENT`     | 参数无效     | 缺少必填参数、类型错误、未知参数     |
| `ACTION_NOT_FOUND`     | 动作不存在   | 动作 ID 未注册                       |
| `EXECUTION_EXCEPTION`  | 执行异常     | 动作逻辑抛出异常                     |
| `INVALID_STATE`        | 状态无效     | 插件已禁用、模板递归超限             |
| `PROVIDER_UNAVAILABLE` | 提供商不可用 | 经济插件未安装                       |
| `CURRENCY_NOT_FOUND`   | 货币不存在   | CoinsEngine 货币标识无效             |
| `INSUFFICIENT_BALANCE` | 余额不足     | 扣款时余额不够                       |
| `WORLD_NOT_FOUND`      | 世界不存在   | 传送/粒子指定了不存在的世界          |
| `TEMPLATE_NOT_FOUND`   | 模板不存在   | `usetemplate` 引用了未定义的模板     |
| `SYNTAX_ERROR`         | 语法错误     | 动作行无法解析(重复前缀、缺少 ID 等) |
| `UNSUPPORTED`          | 不支持的操作 | —                                    |

***

## Forge 集成示例

EmakiForge 是动作系统的主要消费者之一。以下展示其在真实场景中的用法。

### 配方动作阶段

每个 Forge 配方的 `action` 节定义了四个阶段的动作列表:

```yaml
# recipes/flame_sword.yml
action:
  pre: # 锻造开始前的动作
    - 'sendactionbar text="<gray>烈焰之力正在熔铸...</gray>"'

  result: # 生成结果物品后的动作(result.meta_actions 之后)
    - 'sendmessage text="<green>锻造成功! 获得了 %forge_result_item_name%</green>"'
    - "playsound sound=minecraft:block.anvil.use volume=1 pitch=1"

  success: # 整体流程成功完成的动作
    - 'sendmessage text="<aqua>全部流程已完成!</aqua>"'

  failure: # 流程失败时的动作
    - '@if="%forge_error_key% == forge.error.action_failed" sendmessage text="<red>锻造前置操作失败: %forge_failure_reason%</red>"'
```

各阶段触发时机:

| 阶段      | 时机                           |
| --------- | ------------------------------ |
| `pre`     | 玩家点击确认按钮后、材料消耗前 |
| `result`  | 结果物品生成后、品质计算前     |
| `success` | 整个锻造流程成功完成后         |
| `failure` | 任何步骤失败时                 |

### 品质动作

品质系统可以为每个品质 tier 配置专属的动作，在命中该品质时触发:

```yaml
# config.yml
quality:
  item_meta:
    tiers:
      无暇:
        name_modifications:
          - action: "prepend_prefix"
            value: "<color:#4B64C8>[无瑕]</color>"
        action:
          - 'broadcastmessage text="<color:#4B64C8>%player_name%锻造出了一个无暇品质的<show_item></color>"'

      完美:
        name_modifications:
          - action: "prepend_prefix"
            value: "<color:#FFD700>[完美]</color>"
        action:
          - 'broadcastmessage text="<color:#FFD700>%player_name%锻造出了一个完美品质的<show_item></color>"'
          - "givemoney amount=%forge_multiplier_raw% "
          - "giveexp amount=50 mode=points"
```

### 可用上下文占位符

Forge 在执行动作时通过 `ForgeActionCoordinator` 注入以下上下文占位符:

| 占位符                     | 来源                 | 说明                            |
| -------------------------- | -------------------- | ------------------------------- |
| `%forge_recipe_id%`        | Recipe.id()          | 配方唯一标识                    |
| `%forge_recipe_name%`      | Recipe.displayName() | 配方显示名称                    |
| `%forge_source_item_name%` | GuiItems 解析        | 基础物品名称                    |
| `%forge_result_item_name%` | ResultItemFactory    | 结果物品名称                    |
| `%forge_quality%`          | 品质计算结果         | 品质名称(如 "无暇"、"完美")     |
| `%forge_multiplier%`       | 品质倍率             | 格式化后的倍率数字              |
| `%forge_multiplier_raw%`   | 品质倍率             | 原始 double 值                  |
| `%forge_error_key%`        | 错误处理             | 错误键名(仅 failure 阶段有意义) |
| `%forge_failure_reason%`   | 错误处理             | 可读的失败原因                  |
| `<show_item>`              | ResultItemFactory    | 成品的 HoverEvent 组件          |
| `%phase%`                  | ActionContext        | 当前执行阶段标识                |

***

## 最佳实践与注意事项

### 适合放进动作系统的内容

- 可配置的成功/失败反馈消息
- 阶段性音效和粒子效果
- 与权限或条件轻度耦合的流程分支
- 可以被服主直接改 YAML 调整的逻辑
- 通用模板化奖励流程
- 经济奖励/惩罚
- 经验和药水效果的授予

### 不适合强行塞进动作系统的内容

- 强一致性要求很高的复杂业务逻辑(涉及多步事务回滚)
- 大量跨对象状态协作(需要在多个对象间保持状态一致)
- 需要复杂调试的长事务流程
- 需要实时循环或轮询的逻辑
- 涉及复杂数学运算的数据处理

### 常见问题排查

Q: 动作没有执行？

1. 检查 `@if` 条件是否正确——确保占位符已被正确注入
2. 检查 `@chance` 是否过低
3. 查看日志是否有 `SYNTAX_ERROR` 或 `ACTION_NOT_FOUND` 错误
4. 确认动作 ID 全部小写(系统会自动 toLowerCase，但建议保持一致)

Q: 占位符没有被替换？

1. 确认占位符格式为 `%key%`(百分号包围)
2. 确认调用方已在 ActionContext 中注入了对应的 placeholder
3. 对于 PAPI 占位符，确认 PlaceholderAPI 已安装且对应插件已加载

Q: 经济动作返回 PROVIDER\_UNAVAILABLE？

1. 确认已安装 Vault 或 CoinsEngine
2. 使用 `provider=vault` 或 `provider=coinsengine` 显式指定，避免 `auto` 推断歧义
3. 使用 CoinsEngine 时请在 `givemoney / takemoney / setmoney` 中填写 `currency`，并按需显式指定 `provider=coinsengine`

Q: 模板找不到？

1. 确认模板定义在 `config.yml` 的 `action.templates` 下
2. 修改配置后需重载插件或调用 reload
3. 模板名称区分大小写(内部会 toLowerCase，但建议保持统一)

Q: 动作执行卡住？

1. 检查是否有动作阻塞了主线程(如大量同步 IO)
2. 确认 `@delay` 值合理
3. 查看 `action.debug: true` 输出的详细日志
