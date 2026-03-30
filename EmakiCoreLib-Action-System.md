# 动作系统 (Action System)

动作系统是 EmakiCoreLib 的核心模块，提供了一套声明式的动作执行框架。通过简单的YAML配置即可执行复杂的游戏逻辑，无需编写Java代码。

## 概述

动作系统的设计理念是**配置驱动**——将游戏逻辑抽象为可配置的"动作"，通过文本描述即可定义复杂的行为序列。

### 核心概念

| 概念                            | 说明                                                   |
| ------------------------------- | ------------------------------------------------------ |
| **动作 (Action)**               | 一个可执行的操作单元，如发送消息、播放音效、传送玩家等 |
| **动作上下文 (ActionContext)**  | 动作执行时的环境信息，包含玩家、变量等数据             |
| **动作执行器 (ActionExecutor)** | 负责解析和执行动作的核心组件                           |
| **动作注册表 (ActionRegistry)** | 管理所有已注册的动作类型                               |

## 基本语法

### 单行动作

动作以字符串形式定义，格式为：`动作名称 参数1=值1 参数2=值2`

```yaml
action:
  - 'send_message text="<green>欢迎来到服务器!</green>"'
```

### 动作列表

多个动作按顺序执行：

```yaml
action:
  - 'send_message text="<green>操作成功!</green>"'
  - 'play_sound sound=minecraft:entity.player.levelup volume=1 pitch=1'
  - 'give_money amount=100'
```

### 延迟执行

使用 `@delay` 前缀实现延迟执行：

```yaml
action:
  - 'send_message text="<yellow>3秒后传送...</yellow>"'
  - '@delay=60t teleport location="world,100,64,100"'
```

**时间格式**：
- `10t` - 10 tick（0.5秒）
- `1s` - 1秒（20 tick）
- `1m` - 1分钟（1200 tick）

## 内置动作

### 消息类动作

#### send_message

发送聊天消息给玩家。

```yaml
- 'send_message text="<green>操作成功!</green>"'
```

| 参数 | 类型   | 必需 | 说明                          |
| ---- | ------ | ---- | ----------------------------- |
| text | String | 是   | 消息内容，支持MiniMessage格式 |

---

#### send_title

发送标题消息给玩家。

```yaml
- 'send_title title="<gold>欢迎</gold>" subtitle="<gray>来到服务器</gray>"'
```

| 参数     | 类型   | 必需 | 说明                     |
| -------- | ------ | ---- | ------------------------ |
| title    | String | 是   | 主标题                   |
| subtitle | String | 否   | 副标题                   |
| fadeIn   | int    | 否   | 淡入时间（tick），默认10 |
| stay     | int    | 否   | 停留时间（tick），默认70 |
| fadeOut  | int    | 否   | 淡出时间（tick），默认20 |

---

#### send_actionbar

发送动作栏消息给玩家。

```yaml
- 'send_actionbar text="<yellow>正在加载...</yellow>"'
```

| 参数 | 类型   | 必需 | 说明     |
| ---- | ------ | ---- | -------- |
| text | String | 是   | 消息内容 |

---

#### broadcast_message

向全服广播消息。

```yaml
- 'broadcast_message text="<gold>%player_name% 完成了成就!</gold>"'
```

| 参数 | 类型   | 必需 | 说明     |
| ---- | ------ | ---- | -------- |
| text | String | 是   | 广播内容 |

### 音效类动作

#### play_sound

播放音效给玩家。

```yaml
- 'play_sound sound=minecraft:entity.player.levelup volume=1 pitch=1'
```

| 参数   | 类型   | 必需 | 说明                     |
| ------ | ------ | ---- | ------------------------ |
| sound  | String | 是   | 音效名称                 |
| volume | float  | 否   | 音量（0.0-1.0），默认1.0 |
| pitch  | float  | 否   | 音调（0.5-2.0），默认1.0 |

### 传送类动作

#### teleport

传送玩家到指定位置。

```yaml
- 'teleport location="world,100,64,100"'
- 'teleport location="world,100,64,100,90,0"'  # 包含朝向
```

| 参数     | 类型   | 必需 | 说明                                               |
| -------- | ------ | ---- | -------------------------------------------------- |
| location | String | 是   | 位置，格式：`世界,x,y,z` 或 `世界,x,y,z,yaw,pitch` |

### 生命值类动作

#### heal

治疗玩家。

```yaml
- 'heal amount=10'
```

| 参数   | 类型   | 必需 | 说明   |
| ------ | ------ | ---- | ------ |
| amount | double | 是   | 治疗量 |

---

#### set_health

设置玩家生命值。

```yaml
- 'set_health amount=20'
```

| 参数   | 类型   | 必需 | 说明   |
| ------ | ------ | ---- | ------ |
| amount | double | 是   | 生命值 |

---

#### damage

对玩家造成伤害。

```yaml
- 'damage amount=5'
```

| 参数   | 类型   | 必需 | 说明   |
| ------ | ------ | ---- | ------ |
| amount | double | 是   | 伤害量 |

### 经济类动作

#### give_money

给予玩家金钱。

```yaml
- 'give_money amount=100'
```

| 参数   | 类型   | 必需 | 说明     |
| ------ | ------ | ---- | -------- |
| amount | double | 是   | 金钱数量 |

---

#### take_money

扣除玩家金钱。

```yaml
- 'take_money amount=50'
```

| 参数   | 类型   | 必需 | 说明     |
| ------ | ------ | ---- | -------- |
| amount | double | 是   | 金钱数量 |

---

#### set_money

设置玩家金钱。

```yaml
- 'set_money amount=1000'
```

| 参数   | 类型   | 必需 | 说明     |
| ------ | ------ | ---- | -------- |
| amount | double | 是   | 金钱数量 |

### 经验类动作

#### give_exp

给予玩家经验。

```yaml
- 'give_exp amount=100'
```

| 参数   | 类型 | 必需 | 说明   |
| ------ | ---- | ---- | ------ |
| amount | int  | 是   | 经验值 |

---

#### take_exp

扣除玩家经验。

```yaml
- 'take_exp amount=50'
```

| 参数   | 类型 | 必需 | 说明   |
| ------ | ---- | ---- | ------ |
| amount | int  | 是   | 经验值 |

---

#### set_exp

设置玩家经验。

```yaml
- 'set_exp amount=1000'
```

| 参数   | 类型 | 必需 | 说明   |
| ------ | ---- | ---- | ------ |
| amount | int  | 是   | 经验值 |

### 药水效果类动作

#### give_potion_effect

给予玩家药水效果。

```yaml
- 'give_potion_effect type=SPEED duration=200 amplifier=1'
```

| 参数      | 类型   | 必需 | 说明             |
| --------- | ------ | ---- | ---------------- |
| type      | String | 是   | 药水效果类型     |
| duration  | int    | 是   | 持续时间（tick） |
| amplifier | int    | 否   | 效果等级，默认0  |

---

#### remove_potion_effect

移除玩家药水效果。

```yaml
- 'remove_potion_effect type=SPEED'
```

| 参数 | 类型   | 必需 | 说明         |
| ---- | ------ | ---- | ------------ |
| type | String | 是   | 药水效果类型 |

---

#### clear_potion_effects

清除玩家所有药水效果。

```yaml
- 'clear_potion_effects'
```

### 命令类动作

#### run_command_as_player

以玩家身份执行命令。

```yaml
- 'run_command_as_player command="spawn"'
```

| 参数    | 类型   | 必需 | 说明             |
| ------- | ------ | ---- | ---------------- |
| command | String | 是   | 命令（无需斜杠） |

---

#### run_command_as_op

以OP权限执行命令。

```yaml
- 'run_command_as_op command="gamemode creative"'
```

| 参数    | 类型   | 必需 | 说明 |
| ------- | ------ | ---- | ---- |
| command | String | 是   | 命令 |

---

#### run_command_as_console

以控制台身份执行命令。

```yaml
- 'run_command_as_console command="say 服务器公告"'
```

| 参数    | 类型   | 必需 | 说明 |
| ------- | ------ | ---- | ---- |
| command | String | 是   | 命令 |

### 特效类动作

#### spawn_particle

生成粒子效果。

```yaml
- 'spawn_particle type=FLAME location="%player_location%" count=10'
```

| 参数     | 类型   | 必需 | 说明        |
| -------- | ------ | ---- | ----------- |
| type     | String | 是   | 粒子类型    |
| location | String | 是   | 位置        |
| count    | int    | 否   | 数量，默认1 |

### 模板类动作

#### use_template

调用预定义的动作模板。

```yaml
- 'use_template name=forge_success'
```

| 参数 | 类型   | 必需 | 说明     |
| ---- | ------ | ---- | -------- |
| name | String | 是   | 模板名称 |

## 高级功能

### 条件执行

使用 `@if` 前缀实现条件判断：

```yaml
action:
  - '@if="%player_level% >= 10" send_message text="<green>你已达到10级!</green>"'
  - '@if="%player_level% < 10" send_message text="<red>你还未达到10级!</red>"'
```

### 动作模板

在配置文件中定义可复用的动作模板：

```yaml
action:
  templates:
    success_feedback:
      - 'play_sound sound=minecraft:entity.experience_orb.pickup volume=0.5 pitch=1.0'
      - 'send_message text="<green>操作成功!</green>"'
    error_feedback:
      - 'play_sound sound=minecraft:entity.villager.no volume=0.5 pitch=1.0'
      - 'send_message text="<red>操作失败!</red>"'
```

使用模板：

```yaml
action:
  - 'use_template name=success_feedback'
```

### 占位符支持

动作支持 PlaceholderAPI 占位符：

```yaml
action:
  - 'send_message text="<green>玩家: %player_name%</green>"'
  - 'send_message text="<yellow>等级: %player_level%</yellow>"'
  - 'send_message text="<gold>金钱: %vault_eco_balance%</gold>"'
```

## 最佳实践

### 1. 使用模板提高可维护性

将重复使用的动作序列定义为模板：

```yaml
action:
  templates:
    level_up:
      - 'send_title title="<gold>升级!</gold>" subtitle="<yellow>等级: %player_level%</yellow>"'
      - 'play_sound sound=minecraft:entity.player.levelup volume=1 pitch=1'
      - 'broadcast_message text="<gold>%player_name% 升到了 %player_level% 级!</gold>"'
```

### 2. 合理使用延迟

避免一次性执行过多动作导致卡顿：

```yaml
action:
  - 'send_message text="<yellow>准备传送...</yellow>"'
  - '@delay=20t send_message text="<yellow>3...</yellow>"'
  - '@delay=40t send_message text="<yellow>2...</yellow>"'
  - '@delay=60t send_message text="<yellow>1...</yellow>"'
  - '@delay=80t teleport location="spawn,0,64,0"'
```

### 3. 调试技巧

启用调试模式查看动作执行详情：

```yaml
action:
  debug: true
```

## 下一步

- [GUI系统](EmakiCoreLib-GUI-System) - 学习界面开发
- [API参考](EmakiCoreLib-API-Reference) - 开发者集成指南
