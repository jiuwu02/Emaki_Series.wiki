# Emaki CoreLib - GUI 系统

## 概述

GUI 系统是 Emaki CoreLib 的核心模块之一，提供了一套完整的 GUI（图形用户界面）解决方案。该系统采用模板化设计，支持动态渲染、事件处理和会话管理，让开发者能够快速构建复杂的交互界面。

***

## 快速上手

### 第一个GUI配置

在配置文件中定义GUI模板：

```yaml
id: "example_gui"
title: "<dark_gray>示例界面 - {title}</dark_gray>"
rows: 3

slots:
  border:
    slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26]
    item: "GRAY_STAINED_GLASS_PANE"
    display_name: "<gray>"

  center_button:
    slots: [13]
    action: "confirm"
    item: "EMERALD"
    display_name: "<green>确认"
    lore:
      - "<gray>点击确认操作"
    click:
      sound: "ui.button.click"
      volume: 1.0
      pitch: 1.0
```

***

## 核心组件

### 架构概览

```
GuiService (服务管理器)
    │
    ├── GuiTemplate (模板定义)
    │       ├── id: 模板标识
    │       ├── title: 界面标题
    │       ├── rows: 行数 (1-6)
    │       └── slots: 槽位映射
    │
    ├── GuiSession (会话实例)
    │       ├── viewer: 查看玩家
    │       ├── inventory: 背包实例
    │       ├── replacements: 变量替换
    │       └── handler: 事件处理器
    │
    └── GuiTemplateParser (模板解析器)
            └── 从 YAML 配置解析模板
```

### 会话生命周期

```
创建会话 → 打开界面 → 交互事件 → 关闭界面 → 清理会话
```

***

## GUI模板配置

### 基础属性

| 属性    | 类型   | 必填 | 说明                                |
| ------- | ------ | ---- | ----------------------------------- |
| `id`    | String | 是   | 模板唯一标识                        |
| `title` | String | 是   | 界面标题（支持MiniMessage和变量）   |
| `rows`  | int    | 是   | 行数（1-6行）                       |

### 完整模板示例

```yaml
id: "shop_gui"
title: "<dark_gray>商店 - {shop_name}</dark_gray>"
rows: 4

slots:
  border:
    slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 27, 28, 29, 30, 31, 32, 33, 34, 35]
    item: "BLACK_STAINED_GLASS_PANE"
    display_name: "<dark_gray>"

  category_weapons:
    slots: [10]
    action: "category_weapons"
    item: "DIAMOND_SWORD"
    display_name: "<aqua>武器"
    lore:
      - "<gray>点击查看武器"

  category_armor:
    slots: [11]
    action: "category_armor"
    item: "DIAMOND_CHESTPLATE"
    display_name: "<blue>护甲"
    lore:
      - "<gray>点击查看护甲"

  category_tools:
    slots: [12]
    action: "category_tools"
    item: "DIAMOND_PICKAXE"
    display_name: "<yellow>工具"
    lore:
      - "<gray>点击查看工具"

  close_button:
    slots: [31]
    action: "close"
    item: "BARRIER"
    display_name: "<red>关闭"
    click:
      sound: "block.chest.close"
      volume: 1.0
      pitch: 1.0
```

***

## 槽位配置

### 槽位索引规则

槽位索引从 0 开始，按从左到右、从上到下的顺序编号：

```
行1: [0]  [1]  [2]  [3]  [4]  [5]  [6]  [7]  [8]
行2: [9]  [10] [11] [12] [13] [14] [15] [16] [17]
行3: [18] [19] [20] [21] [22] [23] [24] [25] [26]
行4: [27] [28] [29] [30] [31] [32] [33] [34] [35]
行5: [36] [37] [38] [39] [40] [41] [42] [43] [44]
行6: [45] [46] [47] [48] [49] [50] [51] [52] [53]
```

### 槽位属性

| 属性           | 类型           | 必填 | 说明                       |
| -------------- | -------------- | ---- | -------------------------- |
| `slots`        | List\<Integer> | 是   | 占用的槽位索引列表         |
| `action`       | String         | 否   | 动作标识（用于事件处理）   |
| `item`         | String         | 是   | 物品材质ID                 |
| `display_name` | String         | 否   | 物品显示名称               |
| `lore`         | List\<String>  | 否   | 物品描述                   |
| `amount`       | int            | 否   | 物品数量（默认1）          |
| `custom_data`  | int            | 否   | 自定义模型数据             |
| `click`        | 配置节         | 否   | 点击音效配置               |
| `leftclick`    | 配置节         | 否   | 左键点击音效               |
| `rightclick`   | 配置节         | 否   | 右键点击音效               |

### 装饰性槽位示例

```yaml
slots:
  border:
    slots: [0, 1, 2, 3, 4, 5, 6, 7, 8]
    item: "GRAY_STAINED_GLASS_PANE"
    display_name: "<gray>"
```

### 功能按钮示例

```yaml
slots:
  confirm_button:
    slots: [22]
    action: "confirm"
    item: "LIME_WOOL"
    display_name: "<green>确认"
    lore:
      - "<gray>点击执行操作"
      - "<yellow>当前状态: {status}"
    click:
      sound: "block.note_block.pling"
      volume: 1.0
      pitch: 1.5
```

### 多槽位示例

一个槽位定义可以占用多个位置：

```yaml
slots:
  decoration_row:
    slots: [9, 10, 11, 12, 13, 14, 15, 16, 17]
    item: "LIGHT_BLUE_STAINED_GLASS_PANE"
    display_name: "<aqua>装饰行"
```

***

## 音效配置

### 音效格式

**完整格式：**

```yaml
click:
  sound: "ui.button.click"
  volume: 1.0
  pitch: 1.0
```

**简写格式：**

```yaml
click: "ui.button.click-1.0-1.0"
```

### 分别配置左右键

```yaml
slots:
  button:
    slots: [13]
    item: "DIAMOND"
    display_name: "<aqua>点击我"
    leftclick:
      sound: "block.note_block.pling"
      volume: 0.8
      pitch: 1.2
    rightclick:
      sound: "block.anvil.use"
      volume: 1.0
      pitch: 0.8
```

### 常用音效参考

| 音效ID                        | 说明       |
| ----------------------------- | ---------- |
| `ui.button.click`             | 按钮点击   |
| `block.note_block.pling`      | 叮声       |
| `block.anvil.use`             | 铁砧使用   |
| `entity.experience_orb.pickup`| 经验球拾取 |
| `block.chest.open`            | 箱子打开   |
| `block.chest.close`           | 箱子关闭   |
| `entity.player.levelup`       | 升级音效   |

***

## 变量替换

### 标题变量

在标题中使用 `{变量名}` 格式：

```yaml
title: "<dark_gray>商店 - {shop_name}</dark_gray>"
```

### 描述变量

在描述中使用相同格式：

```yaml
lore:
  - "<gray>价格: <gold>{price}</gold>"
  - "<gray>库存: <yellow>{stock}</yellow>"
```

### 常用内置变量

| 变量名           | 说明         |
| ---------------- | ------------ |
| `{player_name}`  | 玩家名称     |
| `{player_uuid}`  | 玩家UUID     |
| `{page}`         | 当前页码     |
| `{max_page}`     | 最大页码     |
| `{shop_name}`    | 商店名称     |

***

## 完整配置示例

### 确认对话框

```yaml
id: "confirm_dialog"
title: "<dark_gray>确认操作</dark_gray>"
rows: 3

slots:
  message:
    slots: [10, 11, 12, 13, 14, 15, 16]
    item: "PAPER"
    display_name: "<white>{message}"

  confirm:
    slots: [11]
    action: "confirm"
    item: "LIME_WOOL"
    display_name: "<green>确认"
    lore:
      - "<gray>点击确认操作"
    click:
      sound: "block.note_block.pling"
      volume: 1.0
      pitch: 1.5

  cancel:
    slots: [15]
    action: "cancel"
    item: "RED_WOOL"
    display_name: "<red>取消"
    lore:
      - "<gray>点击取消操作"
    click:
      sound: "block.chest.close"
      volume: 1.0
      pitch: 1.0
```

### 分页列表

```yaml
id: "item_list"
title: "<dark_gray>物品列表 - 第{page}页</dark_gray>"
rows: 6

slots:
  border_top:
    slots: [0, 1, 2, 3, 4, 5, 6, 7, 8]
    item: "GRAY_STAINED_GLASS_PANE"
    display_name: "<gray>"

  border_bottom:
    slots: [45, 46, 47, 48, 50, 51, 52, 53]
    item: "GRAY_STAINED_GLASS_PANE"
    display_name: "<gray>"

  prev_page:
    slots: [48]
    action: "prev_page"
    item: "ARROW"
    display_name: "<yellow>上一页"
    lore:
      - "<gray>当前: 第{page}页"
    click:
      sound: "ui.button.click"
      volume: 1.0
      pitch: 1.0

  next_page:
    slots: [50]
    action: "next_page"
    item: "ARROW"
    display_name: "<yellow>下一页"
    lore:
      - "<gray>当前: 第{page}页"
      - "<gray>共{max_page}页"
    click:
      sound: "ui.button.click"
      volume: 1.0
      pitch: 1.0

  close:
    slots: [49]
    action: "close"
    item: "BARRIER"
    display_name: "<red>关闭"
```

### 商店界面

```yaml
id: "shop_main"
title: "<gold>钻石商店</gold>"
rows: 5

slots:
  header:
    slots: [0, 1, 2, 3, 4, 5, 6, 7, 8]
    item: "GOLD_BLOCK"
    display_name: "<gold>钻石商店"
    lore:
      - "<gray>欢迎光临！"
      - "<yellow>你的余额: <gold>{balance}</gold>"

  item_diamond:
    slots: [20]
    action: "buy_diamond"
    item: "DIAMOND"
    display_name: "<aqua>钻石"
    lore:
      - "<gray>价格: <gold>100</gold>"
      - "<gray>点击购买"
    click:
      sound: "entity.experience_orb.pickup"
      volume: 1.0
      pitch: 1.2

  item_iron:
    slots: [21]
    action: "buy_iron"
    item: "IRON_INGOT"
    display_name: "<white>铁锭"
    lore:
      - "<gray>价格: <gold>10</gold>"
      - "<gray>点击购买"
    click:
      sound: "entity.experience_orb.pickup"
      volume: 1.0
      pitch: 1.2

  item_gold:
    slots: [22]
    action: "buy_gold"
    item: "GOLD_INGOT"
    display_name: "<gold>金锭"
    lore:
      - "<gray>价格: <gold>50</gold>"
      - "<gray>点击购买"
    click:
      sound: "entity.experience_orb.pickup"
      volume: 1.0
      pitch: 1.2

  item_emerald:
    slots: [23]
    action: "buy_emerald"
    item: "EMERALD"
    display_name: "<green>绿宝石"
    lore:
      - "<gray>价格: <gold>200</gold>"
      - "<gray>点击购买"
    click:
      sound: "entity.experience_orb.pickup"
      volume: 1.0
      pitch: 1.2

  item_netherite:
    slots: [24]
    action: "buy_netherite"
    item: "NETHERITE_INGOT"
    display_name: "<dark_red>下界合金锭"
    lore:
      - "<gray>价格: <gold>1000</gold>"
      - "<gray>点击购买"
    click:
      sound: "entity.experience_orb.pickup"
      volume: 1.0
      pitch: 1.2

  close:
    slots: [40]
    action: "close"
    item: "BARRIER"
    display_name: "<red>关闭商店"
    click:
      sound: "block.chest.close"
      volume: 1.0
      pitch: 1.0
```

***

## 故障排查

### GUI无法打开

**可能原因：**
1. 模板ID重复或未定义
2. 槽位索引超出范围
3. 物品材质ID无效

**解决方案：**
1. 检查模板ID是否唯一
2. 确认槽位索引在有效范围内（0-53）
3. 使用有效的Material名称

### 物品显示异常

**可能原因：**
1. MiniMessage格式错误
2. 变量未替换
3. 物品材质不存在

**解决方案：**
1. 检查MiniMessage语法
2. 确认变量替换数据已传入
3. 使用正确的Material名称

### 点击无响应

**可能原因：**
1. 未配置action
2. 事件处理器未正确注册
3. 音效配置错误

**解决方案：**
1. 为功能按钮配置action属性
2. 确认GuiService已注册事件
3. 检查音效配置格式

***

## 相关链接

- [物品源系统](Emaki_CoreLib-物品源系统)
- [动作系统](Emaki_CoreLib-动作系统)
- [API接口文档](Emaki_CoreLib-API接口文档)
