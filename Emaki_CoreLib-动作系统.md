# Emaki CoreLib - 动作系统

## 概述

动作系统（Action System）是 Emaki CoreLib 的核心模块之一，提供了一套统一的动作定义、注册和执行机制。该系统支持声明式配置、条件执行、延迟调度、模板复用等高级特性，让插件能够通过简单的配置文件实现复杂的业务逻辑。

***

## 快速上手

### 第一个动作配置

在配置文件中使用动作：

```yaml
actions:
  - 'send_message text="<green>欢迎来到服务器！</green>"'
  - 'give_money amount=1000'
  - 'play_sound sound=entity.experience_orb.pickup volume=1.0 pitch=1.2'
```

### 动作行语法

基本格式：`动作ID 参数名=参数值 参数名=参数值 ...`

示例：

```
send_message text="<green>欢迎来到服务器！</green>"
give_money amount=1000
play_sound sound=entity.experience_orb.pickup volume=1.0 pitch=1.2
```

***

## 核心概念

### 架构概览

```
ActionRegistry (动作注册表)
    │
    ├── Action (动作接口)
    │       ├── id: 动作标识
    │       ├── category: 动作分类
    │       ├── parameters: 参数定义
    │       └── execute(): 执行逻辑
    │
    ├── ActionExecutor (执行器)
    │       ├── execute(): 单动作执行
    │       ├── executeAll(): 批量执行
    │       └── 模板展开
    │
    └── ActionLineParser (行解析器)
            └── 解析动作行文本
```

### 动作生命周期

```
解析配置 → 验证参数 → 解析占位符 → 条件检查 → 概率判断 → 延迟调度 → 执行动作 → 返回结果
```

***

## 引号与转义

### 引号规则

当参数值包含空格时，需要使用引号包裹：

```
send_message text="这是一条包含空格的消息"
send_title title="<gold>标题" subtitle="<gray>副标题"
```

支持的引号类型：

- 双引号：`"value"`
- 单引号：`'value'`

### 转义字符

在引号内可使用转义字符：

| 转义序列 | 说明   |
| -------- | ------ |
| `\\`     | 反斜杠 |
| `\"`     | 双引号 |
| `\'`     | 单引号 |
| `\n`     | 换行符 |
| `\t`     | 制表符 |

***

## 控制指令

控制指令以 `@` 开头，用于控制动作的执行行为。

### @if - 条件执行

只有当条件为真时才执行动作：

```
send_message text="<green>恭喜升级！</green>" @if="%player_level% >= 10"
```

### @chance - 概率执行

按指定概率执行动作（0.0 - 1.0）：

```
give_money amount=1000 @chance=0.5
```

### @delay - 延迟执行

延迟指定时间后执行动作：

```
teleport world=world x=100 y=64 z=200 @delay=60t
```

时间格式：

| 格式   | 说明               |
| ------ | ------------------ |
| `t`    | 游戏刻（1秒=20刻） |
| `s`    | 秒                 |
| 无单位 | 默认为游戏刻       |

### @ignore_failure - 忽略失败

即使动作失败也继续执行后续动作：

```
give_money amount=1000 @ignore_failure
send_message text="奖励已发放"
```

### 组合使用

多个控制指令可以组合使用：

```
give_money amount=500 @if="%player_level% >= 5" @chance=0.3 @delay=20t
```

***

## 内置动作

### 消息类动作

#### send_message - 发送聊天消息

发送 MiniMessage 格式的聊天消息：

```
send_message text="<green>欢迎来到服务器！</green>"
```

| 参数   | 类型   | 必填 | 说明                       |
| ------ | ------ | ---- | -------------------------- |
| `text` | String | 是   | 消息内容（支持MiniMessage）|

#### send_title - 发送标题

发送大标题和副标题：

```
send_title title="<gold>恭喜！" subtitle="<gray>你获得了奖励"
```

| 参数       | 类型   | 必填 | 默认值 | 说明           |
| ---------- | ------ | ---- | ------ | -------------- |
| `title`    | String | 是   | -      | 大标题         |
| `subtitle` | String | 否   | ""     | 副标题         |
| `fade_in`  | int    | 否   | 10     | 淡入时间（刻） |
| `stay`     | int    | 否   | 70     | 停留时间（刻） |
| `fade_out` | int    | 否   | 20     | 淡出时间（刻） |

#### send_action_bar - 发送动作栏

发送动作栏消息：

```
send_action_bar text="<yellow>正在锻造..."
```

| 参数   | 类型   | 必填 | 说明     |
| ------ | ------ | ---- | -------- |
| `text` | String | 是   | 消息内容 |

#### broadcast_message - 广播消息

向全服广播消息：

```
broadcast_message text="<gold>%player_name% 获得了传说装备！"
```

| 参数   | 类型   | 必填 | 说明     |
| ------ | ------ | ---- | -------- |
| `text` | String | 是   | 消息内容 |

***

### 经济类动作

#### give_money - 给予金钱

给予玩家金钱：

```
give_money amount=1000
give_money amount=500 provider=vault
give_money amount=100 provider=coinsengine currency=coins
```

| 参数       | 类型   | 必填 | 默认值 | 说明                                   |
| ---------- | ------ | ---- | ------ | -------------------------------------- |
| `amount`   | Double | 是   | -      | 金额                                   |
| `provider` | String | 否   | auto   | 经济提供者（auto/vault/coinsengine）   |
| `currency` | String | 否   | ""     | 货币类型（CoinsEngine专用）            |

#### take_money - 扣除金钱

扣除玩家金钱：

```
take_money amount=500
```

参数同 `give_money`。

#### set_money - 设置金钱

设置玩家金钱余额：

```
set_money amount=10000
```

参数同 `give_money`。

***

### 经验类动作

#### give_exp - 给予经验

给予玩家经验值：

```
give_exp amount=100
give_exp amount=50 type=levels
```

| 参数     | 类型   | 必填 | 默认值  | 说明                      |
| -------- | ------ | ---- | ------- | ------------------------- |
| `amount` | int    | 是   | -       | 经验值或等级数            |
| `type`   | String | 否   | points  | 类型（points/levels）     |

#### take_exp - 扣除经验

扣除玩家经验值：

```
take_exp amount=50
```

参数同 `give_exp`。

#### set_exp - 设置经验

设置玩家经验等级：

```
set_exp amount=30 type=levels
```

参数同 `give_exp`。

***

### 生命值动作

#### heal - 治疗

治疗玩家：

```
heal amount=20
heal amount=50%
```

| 参数     | 类型   | 必填 | 说明                   |
| -------- | ------ | ---- | ---------------------- |
| `amount` | String | 是   | 治疗量（数值或百分比） |

#### set_health - 设置生命值

设置玩家当前生命值：

```
set_health amount=10
```

| 参数     | 类型   | 必填 | 说明       |
| -------- | ------ | ---- | ---------- |
| `amount` | double | 是   | 生命值数量 |

***

### 传送动作

#### teleport - 传送

传送玩家到指定位置：

```
teleport world=world x=100 y=64 z=200
teleport world=spawn
teleport target=%player_target%
```

| 参数     | 类型   | 必填 | 说明               |
| -------- | ------ | ---- | ------------------ |
| `world`  | String | 是   | 世界名称           |
| `x`      | double | 否   | X坐标              |
| `y`      | double | 否   | Y坐标              |
| `z`      | double | 否   | Z坐标              |
| `yaw`    | float  | 否   | 偏航角             |
| `pitch`  | float  | 否   | 俯仰角             |
| `target` | String | 否   | 目标玩家占位符     |

***

### 音效动作

#### play_sound - 播放音效

播放音效给玩家：

```
play_sound sound=entity.experience_orb.pickup volume=1.0 pitch=1.2
```

| 参数     | 类型   | 必填 | 默认值 | 说明           |
| -------- | ------ | ---- | ------ | -------------- |
| `sound`  | String | 是   | -      | 音效ID         |
| `volume` | float  | 否   | 1.0    | 音量           |
| `pitch`  | float  | 否   | 1.0    | 音调           |

***

### 粒子动作

#### spawn_particle - 生成粒子

在玩家位置生成粒子效果：

```
spawn_particle type=FLAME count=50 speed=0.1
```

| 参数     | 类型   | 必填 | 默认值 | 说明           |
| -------- | ------ | ---- | ------ | -------------- |
| `type`   | String | 是   | -      | 粒子类型       |
| `count`  | int    | 否   | 10     | 粒子数量       |
| `speed`  | double | 否   | 0.0    | 粒子速度       |
| `offset` | String | 否   | 0,0,0  | 偏移量(x,y,z)  |

***

### 药水效果动作

#### give_potion_effect - 给予药水效果

给予玩家药水效果：

```
give_potion_effect type=SPEED duration=200 amplifier=1
```

| 参数         | 类型   | 必填 | 默认值 | 说明             |
| ------------ | ------ | ---- | ------ | ---------------- |
| `type`       | String | 是   | -      | 药水效果类型     |
| `duration`   | int    | 否   | 200    | 持续时间（刻）   |
| `amplifier`  | int    | 否   | 0      | 效果等级         |
| `ambient`    | boolean| 否   | false  | 是否为环境效果   |
| `particles`  | boolean| 否   | true   | 是否显示粒子     |

#### remove_potion_effect - 移除药水效果

移除玩家的药水效果：

```
remove_potion_effect type=SPEED
```

| 参数   | 类型   | 必填 | 说明         |
| ------ | ------ | ---- | ------------ |
| `type` | String | 是   | 药水效果类型 |

#### clear_potion_effects - 清除所有药水效果

清除玩家所有药水效果：

```
clear_potion_effects
```

***

### 命令动作

#### run_command_as_player - 以玩家身份执行命令

以玩家身份执行命令：

```
run_command_as_player command="spawn"
```

| 参数      | 类型   | 必填 | 说明     |
| --------- | ------ | ---- | -------- |
| `command` | String | 是   | 命令内容 |

#### run_command_as_op - 以OP身份执行命令

以OP权限执行命令：

```
run_command_as_op command="gamemode creative"
```

| 参数      | 类型   | 必填 | 说明     |
| --------- | ------ | ---- | -------- |
| `command` | String | 是   | 命令内容 |

#### run_command_as_console - 以控制台身份执行命令

以控制台身份执行命令：

```
run_command_as_console command="give %player_name% diamond 10"
```

| 参数      | 类型   | 必填 | 说明     |
| --------- | ------ | ---- | -------- |
| `command` | String | 是   | 命令内容 |

***

### 伤害动作

#### damage - 造成伤害

对玩家造成伤害：

```
damage amount=10
damage amount=5 type=FIRE
```

| 参数     | 类型   | 必填 | 默认值   | 说明               |
| -------- | ------ | ---- | -------- | ------------------ |
| `amount` | double | 是   | -        | 伤害值             |
| `type`   | String | 否   | CUSTOM   | 伤害类型           |

***

### 模板动作

#### use_template - 使用模板

执行预定义的动作模板：

```
use_template name=reward_template
```

| 参数   | 类型   | 必填 | 说明       |
| ------ | ------ | ---- | ---------- |
| `name` | String | 是   | 模板名称   |

***

## 动作模板

### 定义模板

在配置文件中定义可复用的动作模板：

```yaml
templates:
  reward_template:
    - 'send_message text="<green>恭喜获得奖励！</green>"'
    - 'play_sound sound=entity.experience_orb.pickup'
    - 'give_money amount=1000'
    - 'give_exp amount=100'
  
  level_up_template:
    - 'broadcast_message text="<gold>%player_name% 升级了！</gold>"'
    - 'play_sound sound=entity.player.levelup volume=1.0 pitch=1.0'
    - 'spawn_particle type=TOTEM count=100'
```

### 使用模板

```
use_template name=reward_template
use_template name=level_up_template @if="%player_level% >= 10"
```

***

## 完整配置示例

### 锻造成功奖励

```yaml
actions:
  - 'send_message text="<green>锻造成功！获得了 %item_name%</green>"'
  - 'play_sound sound=block.anvil.use volume=1.0 pitch=1.0'
  - 'give_exp amount=50'
  - 'give_money amount=100 @if="%player_has_permission_vip%"'
```

### 任务完成奖励

```yaml
actions:
  - 'send_title title="<gold>任务完成！" subtitle="<gray>获得奖励"'
  - 'play_sound sound=entity.player.levelup'
  - 'give_money amount=500'
  - 'give_exp amount=200 type=levels'
  - 'broadcast_message text="<yellow>%player_name% 完成了史诗任务！"</yellow>"'
```

### 随机奖励

```yaml
actions:
  - 'give_money amount=1000 @chance=0.5'
  - 'give_money amount=500 @chance=0.3'
  - 'give_money amount=200 @chance=0.2'
  - 'send_message text="<green>奖励已发放！</green>"'
```

### 条件奖励

```yaml
actions:
  - 'give_money amount=1000 @if="%player_level% >= 50"'
  - 'give_money amount=500 @if="%player_level% >= 30 && %player_level% < 50"'
  - 'give_money amount=100 @if="%player_level% < 30"'
  - 'send_message text="<green>等级奖励已发放！</green>"'
```

***

## 故障排查

### 动作不执行

**可能原因：**
1. 动作ID拼写错误
2. 必填参数缺失
3. 条件不满足

**解决方案：**
1. 检查动作ID是否正确
2. 确认所有必填参数已配置
3. 使用调试模式查看执行日志

### 占位符不生效

**可能原因：**
1. PlaceholderAPI 未安装
2. 占位符格式错误
3. 上下文中无对应值

**解决方案：**
1. 确认 PlaceholderAPI 已安装并启用
2. 检查占位符格式（使用 `%placeholder%` 或 `{placeholder}`）
3. 确认上下文包含所需数据

### 延迟不生效

**可能原因：**
1. 时间格式错误
2. 插件重载导致任务丢失

**解决方案：**
1. 使用正确的时间格式（`60t`、`3s`）
2. 避免在延迟任务执行前重载插件

***

## 相关链接

- [条件评估器](Emaki_CoreLib-条件评估器)
- [表达式引擎](Emaki_CoreLib-表达式引擎)
- [API接口文档](Emaki_CoreLib-API接口文档)
- [使用示例](Emaki_CoreLib-使用示例)
