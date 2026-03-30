# GUI系统 (GUI System)

GUI系统提供了基于YAML模板的界面构建方案，无需编写Java代码即可创建复杂的交互界面。

## 概述

GUI系统采用**模板驱动**的设计模式，通过YAML配置文件定义界面布局和交互逻辑。

### 核心概念

| 概念                  | 说明                                     |
| --------------------- | ---------------------------------------- |
| **模板 (Template)**   | 界面的结构定义，包含标题、行数、槽位配置 |
| **槽位 (Slot)**       | 界面中的一个格子，可配置物品和点击行为   |
| **会话 (Session)**    | 玩家打开界面时的运行时状态               |
| **渲染器 (Renderer)** | 负责将模板渲染为实际的界面               |

## 模板结构

### 基本模板

```yaml
title: "我的界面"
rows: 6
slots:
  - slot: 13
    item:
      material: DIAMOND
      name: "<gold>钻石</gold>"
      lore:
        - "<gray>点击获取钻石"
    click:
      left:
        - 'send_message text="<green>你获得了钻石!"'
```

### 完整模板示例

```yaml
title: "<dark_aqua>锻造台</dark_aqua>"
rows: 6
template_id: "forge_gui"

# 默认填充物品
filler:
  material: GRAY_STAINED_GLASS_PANE
  name: " "

# 槽位定义
slots:
  # 输入槽位
  - slot: 19
    id: "input_1"
    item:
      material: AIR
      name: "<yellow>材料槽位 1</yellow>"
    click:
      left:
        - 'send_message text="点击了材料槽位1"'

  # 结果槽位
  - slot: 24
    id: "result"
    item:
      material: AIR
      name: "<gold>锻造结果</gold>"
    click:
      left:
        - 'send_message text="点击了结果槽位"'

  # 确认按钮
  - slot: 40
    id: "confirm"
    item:
      material: EMERALD_BLOCK
      name: "<green>确认锻造</green>"
      lore:
        - "<gray>点击开始锻造"
    click:
      left:
        - 'send_message text="<green>开始锻造...</green>"'
```

## 配置项详解

### 顶层配置

| 配置项        | 类型    | 必需 | 说明                      |
| ------------- | ------- | ---- | ------------------------- |
| `title`       | String  | 是   | 界面标题，支持MiniMessage |
| `rows`        | int     | 是   | 行数（1-6）               |
| `template_id` | String  | 否   | 模板标识符                |
| `filler`      | Section | 否   | 默认填充物品              |
| `slots`       | List    | 否   | 槽位配置列表              |

### 槽位配置

| 配置项  | 类型    | 必需 | 说明                     |
| ------- | ------- | ---- | ------------------------ |
| `slot`  | int     | 是   | 槽位索引（0-53）         |
| `id`    | String  | 否   | 槽位标识符，用于程序访问 |
| `item`  | Section | 是   | 物品配置                 |
| `click` | Section | 否   | 点击行为配置             |

### 物品配置

| 配置项              | 类型    | 必需 | 说明                      |
| ------------------- | ------- | ---- | ------------------------- |
| `material`          | String  | 是   | 物品材质                  |
| `name`              | String  | 否   | 物品名称，支持MiniMessage |
| `lore`              | List    | 否   | 物品描述，支持MiniMessage |
| `amount`            | int     | 否   | 物品数量，默认1           |
| `custom_model_data` | int     | 否   | 自定义模型数据            |
| `glow`              | boolean | 否   | 是否发光                  |
| `skull_texture`     | String  | 否   | 头颅材质（仅玩家头颅）    |

### 点击配置

| 配置项        | 类型 | 说明               |
| ------------- | ---- | ------------------ |
| `left`        | List | 左键点击动作       |
| `right`       | List | 右键点击动作       |
| `shift_left`  | List | Shift+左键点击动作 |
| `shift_right` | List | Shift+右键点击动作 |
| `middle`      | List | 中键点击动作       |

## 动态渲染

### 条件显示

根据条件动态显示不同物品：

```yaml
slots:
  - slot: 13
    id: "status"
    dynamic:
      - condition: "%player_level% >= 10"
        item:
          material: EMERALD
          name: "<green>已解锁</green>"
      - condition: "%player_level% < 10"
        item:
          material: REDSTONE
          name: "<red>需要10级</red>"
```

### 占位符支持

物品属性支持占位符：

```yaml
slots:
  - slot: 22
    item:
      material: PLAYER_HEAD
      skull_texture: "%player_texture%"
      name: "<gold>%player_name%</gold>"
      lore:
        - "<gray>等级: %player_level%"
        - "<gray>金币: %vault_eco_balance%"
```

## 高级功能

### 多槽位批量配置

使用范围配置多个槽位：

```yaml
slots:
  - slots: [10, 11, 12, 13, 14, 15, 16]
    item:
      material: GRAY_STAINED_GLASS_PANE
      name: " "
```

### 模板继承

模板可以继承其他模板：

```yaml
extends: "base_gui"
title: "<gold>扩展界面</gold>"
slots:
  - slot: 22
    item:
      material: DIAMOND
      name: "<gold>新增槽位</gold>"
```

### 刷新机制

配置界面自动刷新：

```yaml
title: "实时数据"
rows: 3
refresh:
  enabled: true
  interval: 20  # 每20tick刷新一次
slots:
  - slot: 13
    item:
      material: CLOCK
      name: "<yellow>当前时间</yellow>"
      lore:
        - "<gray>%server_time%"
```

## 点击类型

| 类型           | 说明         |
| -------------- | ------------ |
| `left`         | 左键单击     |
| `right`        | 右键单击     |
| `shift_left`   | Shift + 左键 |
| `shift_right`  | Shift + 右键 |
| `middle`       | 中键点击     |
| `double_click` | 双击         |
| `drop`         | 丢弃键       |
| `control_drop` | Ctrl + 丢弃  |
| `number_key`   | 数字键       |
| `swap_offhand` | F键交换      |

## 最佳实践

### 1. 使用填充物品

使用填充物品美化界面：

```yaml
filler:
  material: BLACK_STAINED_GLASS_PANE
  name: " "
```

### 2. 合理规划槽位

使用标准布局提高用户体验：

```
[00][01][02][03][04][05][06][07][08]  <- 顶部装饰
[09][10][11][12][13][14][15][16][17]  <- 功能区
[18][19][20][21][22][23][24][25][26]  <- 主要内容
[27][28][29][30][31][32][33][34][35]  <- 主要内容
[36][37][38][39][40][41][42][43][44]  <- 底部功能区
[45][46][47][48][49][50][51][52][53]  <- 底部装饰
```

### 3. 提供清晰的反馈

为每个操作提供视觉和音效反馈：

```yaml
slots:
  - slot: 40
    id: "confirm"
    item:
      material: EMERALD_BLOCK
      name: "<green>确认</green>"
    click:
      left:
        - 'play_sound sound=minecraft:ui.button.click volume=0.5 pitch=1.0'
        - 'send_message text="<green>操作成功!</green>"'
```

### 4. 使用槽位ID

为重要槽位设置ID，便于程序访问：

```yaml
slots:
  - slot: 19
    id: "material_input"
    item:
      material: AIR
      name: "<yellow>放入材料</yellow>"
```

## 与动作系统联动

GUI系统与动作系统深度集成，点击事件可以触发任意动作：

```yaml
slots:
  - slot: 22
    id: "forge_button"
    item:
      material: ANVIL
      name: "<gold>开始锻造</gold>"
    click:
      left:
        - '@if="%player_level% >= 10" run_command_as_player command="forge start"'
        - '@if="%player_level% < 10" send_message text="<red>等级不足!</red>"'
        - 'play_sound sound=minecraft:block.anvil.use volume=1 pitch=1'
```

## 下一步

- [动作系统](EmakiCoreLib-Action-System) - 深入了解动作系统
- [API参考](EmakiCoreLib-API-Reference) - 开发者集成指南
