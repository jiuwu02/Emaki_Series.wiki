# EmakiCoreLib GUI System

GUI 系统是 EmakiCoreLib 提供的可配置自定义背包系统，允许通过 YAML 定义 Minecraft GUI，包括槽位布局、物品渲染、点击处理和声音反馈。

它支持同步与异步两种渲染模式，适合做锻造台、图鉴、兑换、分页菜单等界面。

***

## 目录

- [EmakiCoreLib GUI System](#emakicorelib-gui-system)
  - [目录](#目录)
  - [GUI 模板结构](#gui-模板结构)
    - [顶层字段](#顶层字段)
    - [slots 槽位配置](#slots-槽位配置)
    - [virtual\_items 虚拟物品](#virtual_items-虚拟物品)
      - [虚拟物品字段说明](#虚拟物品字段说明)
      - [点击音效配置](#点击音效配置)
    - [text 文字配置](#text-文字配置)
  - [槽位解析规则](#槽位解析规则)
  - [槽位类型与点击事件](#槽位类型与点击事件)
    - [GuiClickType 枚举](#guiclicktype-枚举)
    - [槽位类型 (type)](#槽位类型-type)
  - [单槽位配置说明](#单槽位配置说明)
  - [会话生命周期](#会话生命周期)
    - [GuiSession 核心状态](#guisession-核心状态)
    - [GuiSessionHandler 接口](#guisessionhandler-接口)
  - [渲染管线](#渲染管线)
    - [同步渲染](#同步渲染)
    - [异步渲染](#异步渲染)
  - [实际模板示例](#实际模板示例)
    - [锻造 GUI (forge\_gui.yml)](#锻造-gui-forge_guiyml)
    - [配方图鉴 GUI (recipe\_book.yml)](#配方图鉴-gui-recipe_bookyml)
  - [API 使用方式](#api-使用方式)
    - [基本用法（同步）](#基本用法同步)
    - [异步用法](#异步用法)
    - [动态替换](#动态替换)
  - [最佳实践](#最佳实践)
    - [槽位规划建议](#槽位规划建议)
    - [性能优化](#性能优化)
    - [安全注意事项](#安全注意事项)

***

## GUI 模板结构

一个完整的 GUI 模板 YAML 文件包含以下顶层节点：

### 顶层字段

```yaml
id: "forge_gui"                    # 模板唯一标识
title: "<red>锻造台</red>"          # GUI 标题（支持 MiniMessage 格式）
rows: 6                            # 行数（1-6，对应 9-54 格）
```

| 字段            | 类型    | 必填 | 默认值 | 说明                                  |
| --------------- | ------- | ---- | ------ | ------------------------------------- |
| `id`            | String  | ✅    | —      | 模板唯一标识符                        |
| `title`         | String  | ❌    | `""`   | GUI 标题（支持 MiniMessage 颜色代码） |
| `rows`          | Integer | ✅    | —      | 行数（1\~6，每行 9 格）               |
| `slots`         | Map     | ✅    | —      | 槽位配置（见下文）                    |
| `virtual_items` | List    | ❌    | `[]`   | 虚拟物品列表（见下文）                |
| `text`          | Map     | ❌    | `{}`   | 文字配置（见下文）                    |

>   注意：   总格数 = `rows × 9`。例如 `rows: 6` = 54 格（索引 0\~53）。

### slots 槽位配置

`slots` 是模板的核心部分，将逻辑名称映射到物理槽位索引：

```yaml
slots:
  blueprint_inputs: [10, 11]         # 蓝图输入槽
  target_item: [13]                   # 目标物品槽
  required_materials: [19, 20, 21]   # 必需材料槽
  optional_materials: [28, 29, 30, 31, 32]  # 可选材料槽
  capacity_display: [22]              # 容量显示槽
  confirm: [40]                       # 确认按钮槽
  result_preview: [24]               # 结果预览槽
```

每个槽位键下的值可以是以下格式之一：

| 格式           | 说明         | 示例                               |
| -------------- | ------------ | ---------------------------------- |
| 单个数字       | 单个槽位     | `target_item: [13]`                |
| 数字列表       | 多个离散槽位 | `required_materials: [19, 20, 21]` |
| 范围表达式     | 连续范围     | `border: [0-8]` 或 `main: [10-43]` |
| 字符串 `"all"` | 所有槽位     | `background: all`                  |



槽位键命名约定：

&#x20;键名为逻辑标识符，供外部代码（如 Forge 的 Recipe.GuiConfig）通过名称引用槽位组。例如 Forge 配方中：

```yaml
gui:
  template: "forge_gui"
  slots:
    blueprint_inputs: [10, 11]
    target_item: [13]
```

### virtual\_items 虚拟物品

定义各槽位中展示的物品及其交互行为。这是模板中最复杂的部分：

```yaml
virtual_items:
  border:                            # 对应 slots 中定义的键名
    type: display                    # 槽位类型
    item: GRAY_STAINED_GLASS_PANE    # 物品材质
    name: " "                        # 显示名称
    lore: []                         # 描述（空=无描述）
    click_action: none               # 点击行为

  blueprint_inputs:
    type: input                      # 输入槽类型
    item: AIR                        # 默认为空
    name: "<yellow>放入蓝图</yellow>"
    lore:
      - "<gray>在此处放置锻造蓝图</gray>"
    click_action: none

  confirm:
    type: button                     # 按钮类型
    item: LIME_STAINED_GLASS_PANE
    name: "<green><bold>确认锻造</bold></green>"
    lore:
      - "<gray>点击开始锻造流程</gray>"
    click_action: confirm            # 自定义动作标识

  result_preview:
    type: output                     # 输出槽类型
    item: AIR
    name: "<gold>预览结果</gold>"
    lore: []
    click_action: none
```

#### 虚拟物品字段说明

| 字段           | 类型            | 必填 | 说明                                          |
| -------------- | --------------- | ---- | --------------------------------------------- |
| `type`         | String          | ✅    | 槽位类型（见[槽位类型](#槽位类型与点击事件)） |
| `item`         | String/Material | ❌    | 物品材质（Material 枚举名或字符串）           |
| `name`         | String          | ❌    | 物品显示名称（MiniMessage 格式）              |
| `lore`         | List\<String>   | ❌    | 物品 Lore 描述列表                            |
| `click_action` | String          | ❌    | 点击动作标识（传递给 Handler 处理）           |
| `sound`        | Map             | ❌    | 点击音效（按点击类型区分，见下方）            |
| `data`         | Integer         | ❌    | CustomModelData 值                            |
| `enchanted`    | Boolean         | ❌    | 是否附魔光效                                  |

#### 点击音效配置

可以为不同点击类型设置不同的音效：

```yaml
confirm:
  type: button
  item: LIME_STAINED_GLASS_PANE
  name: "<green>确认</green>"
  sound:
    left:                             # 左键点击
      sound: "minecraft:block.note_block.pling"
      volume: 1.0
      pitch: 1.5
    right:                            # 右键点击
      sound: "minecraft:block.anvil.use"
      volume: 0.8
      pitch: 1.0
    shift_left:                       # Shift+左键
      sound: "minecraft:entity.villager.no"
      volume: 1.0
      pitch: 0.8
```

支持的音效触发键（对应 `GuiClickType` 枚举）：

| 音效键         | 对应点击类型           |
| -------------- | ---------------------- |
| `left`         | 左键单击               |
| `right`        | 右键单击               |
| `shift_left`   | Shift + 左键           |
| `shift_right`  | Shift + 右键           |
| `middle`       | 中键                   |
| `drop_left`    | Q 键（左键丢弃）       |
| `drop_right`   | Ctrl+Q（右键丢弃）     |
| `double_click` | 双击                   |
| `number_key`   | 数字键 1-9             |
| `default`      | 未匹配时使用的默认音效 |

### text 文字配置

```yaml
text:
  title: "<red>锻造台</red>"
  subtitle: ""
  footer: ""
```

***

## 槽位解析规则

`SlotParser` 支持三种槽位表达式格式：

| 表达式格式     | 解析结果               | 示例                                    |
| -------------- | ---------------------- | --------------------------------------- |
| 单个整数       | 包含该索引的单元素列表 | `13` → `[13]`                           |
| 整数列表       | 直接作为列表           | `[10, 11, 12]` → `[10, 11, 12]`         |
| 范围表达式     | 展开为连续整数列表     | `[0-8]` → `[0, 1, 2, 3, 4, 5, 6, 7, 8]` |
| 字符串 `"all"` | 全部 54 格（6 行 GUI） | `all` → `[0, 1, ..., 53]`               |



范围表达式语法：

&#x20;`[起始-结束]`，两端均包含。例如：

- `[0-8]` → 第一行全部 9 格
- `[9-17]` → 第二行全部 9 格
- `[45-53]` → 第六行全部 9 格

***

## 槽位类型与点击事件

### GuiClickType 枚举

`GuiClickType` 定义了完整的点击类型集合：

| 枚举值              | 触发条件     | 说明                 |
| ------------------- | ------------ | -------------------- |
| `LEFT_CLICK`        | 左键单击     | 最常见的交互方式     |
| `RIGHT_CLICK`       | 右键单击     | 通常用于次要操作     |
| `SHIFT_LEFT_CLICK`  | Shift + 左键 | 快速移动操作         |
| `SHIFT_RIGHT_CLICK` | Shift + 右键 | 快速移动操作         |
| `MIDDLE_CLICK`      | 中键点击     | 选取物品材质/复制    |
| `DROP_LEFT`         | Q 键丢出     | 左键丢弃             |
| `DROP_RIGHT`        | Ctrl+Q       | 右键丢弃（丢出一组） |
| `DOUBLE_CLICK`      | 双击         | 快速整理             |
| `NUMBER_KEY`        | 数字键 1-9   | 切换快捷栏           |
| `UNKNOWN`           | 其他情况     | 兜底类型             |

### 槽位类型 (type)

`type` 字段决定槽位的语义分类，影响 GuiItemBuilder 的构建逻辑和 GuiSessionHandler 的分发策略：

| type 值   | 用途                   | 典型场景           |
| --------- | ---------------------- | ------------------ |
| `display` | 纯装饰物品             | 边框、背景、分隔线 |
| `input`   | 玩家可放置物品的输入槽 | 材料/蓝图输入区    |
| `output`  | 结果输出槽             | 成品预览区         |
| `button`  | 可点击按钮             | 确认/取消/翻页按钮 |
| `info`    | 信息展示槽             | 容量显示、属性预览 |

>   注意：   `type` 字段的实际含义由 `GuiSessionHandler` 的实现决定。GUI 系统本身不强制限制某种类型的行为——它只是一个语义标记，用于帮助 Handler 分发逻辑。

***

## 单槽位配置说明

单个槽位在系统里会整理成统一配置，实际使用时你主要需要理解以下信息：



关键方法：



| 方法                     | 返回值             | 说明                                        |
| ------------------------ | ------------------ | ------------------------------------------- |
| `soundFor(GuiClickType)` | `SoundDefinition?` | 根据点击类型查找对应音效，未找到则返回 null |
| `hasAction()`            | boolean            | 是否配置了点击动作                          |
| `isInteractive()`        | boolean            | 是否可交互（非 display 类型且有 action）    |

***

## 会话生命周期

一次完整的 GUI 交互经历以下阶段：

```
1. 创建请求 (GuiOpenRequest)
       │
2. GuiService.open(request) / openAsync(request)
       │
3. 创建 GuiSession（注册到 sessions Map）
       │  ├─ 关闭同一玩家的旧会话（如有）
       │  └─ 创建新 Inventory（rows × 9 格）
       │
4. 渲染填充（同步 or 异步）
       │  ├─ 同步：直接调用 Renderer.fill()
       │  └─ 异步：AsyncGuiRenderer 在线程池中预计算 → 回主线程 applyRenderedSlots()
       │
5. player.openInventory(session.inventory)
       │
6. 【交互循环】玩家点击 → GuiService.onInventoryClick()
       │  ├─ 取消原生事件（event.setCancelled(true)）
       │  ├─ 解析 GuiClickType
       │  ├─ 播放点击音效（playClickSound）
       │  └─ 分发给 session.handler.onSlotClick(session, event, slot)
       │
7. 玩家关闭背包 → GuiService.onInventoryClose()
       │  ├─ 从 sessions Map 移除
       │  └─ 调用 session.handler.onClose(session, event)
       │
8. 会话销毁
```

### GuiSession 核心状态

| 字段           | 说明                              |
| -------------- | --------------------------------- |
| `sessionId`    | UUID，唯一标识此次会话            |
| `ownerPlugin`  | 拥有此 GUI 的插件实例             |
| `viewer`       | 正在查看此 GUI 的玩家             |
| `template`     | 关联的 GuiTemplate                |
| `replacements` | 动态替换映射（运行时注入的数据）  |
| `inventory`    | Bukkit Inventory 实例（GUI 本体） |
| `handler`      | GuiSessionHandler 回调接口        |

### GuiSessionHandler 接口

你可以把 `GuiSessionHandler` 理解成“这个 GUI 的交互回调入口”。它通常负责：

- 处理玩家点击了哪个逻辑槽位
- 决定是否刷新某些槽位
- 在关闭 GUI 时回收临时数据
- 把 GUI 行为转交给业务模块

如果你只是配置模板，不需要深入关心接口细节；需要做二次开发时，请看 [EmakiCoreLib API](EmakiCoreLib-API)。

***

## 渲染管线

### 同步渲染

默认模式。在 Bukkit 主线程上直接执行：

适合：

- 简单菜单
- 物品数量不多的 GUI
- 不需要外部查询的数据面板



适用场景：

&#x20;槽位数量少、物品构建简单、无需复杂计算的 GUI。

### 异步渲染

通过 `openAsync()` 启动。使用 `AsyncGuiRenderer` 在独立线程池中预计算所有 ItemStack，完成后切回主线程写入 Inventory：



适用场景：



- 大型 GUI（54 格全填充）
- 物品构建涉及 PDC 读取/复杂数据组装
- 需要联网查询外部数据来生成物品
- 需要保持主线程响应性



性能优势：

&#x20;异步预计算不会阻塞主线程，玩家打开 GUI 时几乎无延迟感知。

***

## 实际模板示例

以下是项目中实际使用的两个 GUI 模板文件。

### 锻造 GUI (forge\_gui.yml)

这是 EmakiForge 锻造系统的主界面，共 6 行 54 格：

```yaml
id: forge_gui
title: "<red>锻造台</red>"
rows: 6

slots:
  border_top: [0-8]
  border_bottom: [45-53]
  border_left: [0, 9, 18, 27, 36, 45]
  border_right: [8, 17, 26, 35, 44, 53]
  inner_area: [10-16, 19-25, 28-34, 37-43]

  blueprint_inputs: [10, 11]
  target_item: [13]
  required_materials: [19, 20, 21]
  optional_materials: [28, 29, 30, 31, 32]
  capacity_display: [22]
  confirm: [40]
  result_preview: [24]

virtual_items:
  border_top:
    type: display
    item: GRAY_STAINED_GLASS_PANE
    name: " "
    click_action: none

  border_bottom:
    type: display
    item: GRAY_STAINED_GLASS_PANE
    name: " "
    click_action: none

  border_left:
    type: display
    item: GRAY_STAINED_GLASS_PANE
    name: " "
    click_action: none

  border_right:
    type: display
    item: GRAY_STAINED_GLASS_PANE
    name: " "
    click_action: none

  inner_area:
    type: display
    item: LIGHT_GRAY_STAINED_GLASS_PANE
    name: " "
    click_action: none

  blueprint_inputs:
    type: input
    item: AIR
    name: "<yellow>放入蓝图</yellow>"
    lore:
      - "<gray>在此处放置锻造蓝图</gray>"
    click_action: none

  target_item:
    type: input
    item: AIR
    name: "<yellow>目标物品</yellow>"
    lore:
      - "<gray>放入需要锻造的基础物品</gray>"
    click_action: none

  required_materials:
    type: input
    item: AIR
    name: "<yellow>必需材料</yellow>"
    lore:
      - "<gray>放入锻造所需材料</gray>"
    click_action: none

  optional_materials:
    type: input
    item: AIR
    name: "<green>可选材料</green>"
    lore:
      - "<gray>放入额外材料以提升品质</gray>"
    click_action: none

  capacity_display:
    type: info
    item: EXP_BOTTLE
    name: "<aqua>锻造容量</aqua>"
    lore:
      - "<gray>当前容量: %capacity%</gray>"
      - "<gray>需求容量: %required%</gray>"
    click_action: none

  confirm:
    type: button
    item: LIME_STAINED_GLASS_PANE
    name: "<green><bold>确认锻造</bold></green>"
    lore:
      - "<gray>点击开始锻造流程</gray>"
    click_action: confirm
    sound:
      left:
        sound: "minecraft:block.note_block.pling"
        volume: 1.0
        pitch: 1.5

  result_preview:
    type: output
    item: AIR
    name: "<gold>预览结果</gold>"
    lore: []
    click_action: none

text:
  title: "<red>锻造台</red>"
  subtitle: ""
  footer: ""
```



布局示意（6×9 = 54 格）：



```mermaid
graph TB
    subgraph Row1["Row 1 (slots 0-8)"]
        BT["border_top<br/>■■■■■■■■■"]
    end
    
    subgraph Row2_3["Rows 2-4 (slots 9-26)"]
        BL1["border_left ■"]
        BP["蓝图输入<br/>(10,11)"]
        TI["目标物品<br/>(13)"]
        RM["必需材料<br/>(19,20,21)"]
        IA1["inner_area"]
        BR1["border_right ■"]
        CD["容量显示<br/>(22)"]
    end
    
    subgraph Row5["Row 5 (slots 27-44)"]
        BL2["border_left ■"]
        OM["可选材料区域<br/>(28-32)"]
        IA2["inner_area"]
        BR2["border_right ■"]
        CB["确认按钮<br/>(40)"]
        RP["预览结果<br/>(24)"]
    end
    
    subgraph Row6["Row 6 (slots 45-53)"]
        BB["border_bottom<br/>■■■■■■■■■"]
    end
    
    Row1 --> Row2_3
    Row2_3 --> Row5
    Row5 --> Row6
    
    style BT fill:#9e9e9e,color:#fff
    style BB fill:#9e9e9e,color:#fff
    style BL1 fill:#9e9e9e,color:#fff
    style BL2 fill:#9e9e9e,color:#fff
    style BR1 fill:#9e9e9e,color:#fff
    style BR2 fill:#9e9e9e,color:#fff
    style BP fill:#2196f3,color:#fff
    style TI fill:#ff9800,color:#fff
    style RM fill:#4caf50,color:#fff
    style OM fill:#00bcd4,color:#fff
    style CD fill:#9c27b0,color:#fff
    style CB fill:#4caf50,color:#fff
    style RP fill:#ffc107,color:#000
    style IA1 fill:#bdbdbd,color:#000
    style IA2 fill:#bdbdbd,color:#000
```

### 配方图鉴 GUI (recipe\_book.yml)

用于浏览已解锁配方的图鉴界面：

```yaml
id: recipe_book
title: "<light_purple>锻造图鉴</light_purple>"
rows: 4

slots:
  border: [0-8, 27-35]
  content: [9-26]
  prev_page: [36]
  next_page: [44]

virtual_items:
  border:
    type: display
    item: PURPLE_STAINED_GLASS_PANE
    name: " "
    click_action: none

  content:
    type: display
    item: AIR
    name: "<gray>%recipe_name%</gray>"
    lore:
      - "<gray>%recipe_description%</gray>"
    click_action: view_recipe
    sound:
      left:
        sound: "minecraft:item.book.page_turn"
        volume: 0.8
        pitch: 1.0

  prev_page:
    type: button
    item: ARROW
    name: "<yellow>上一页</yellow>"
    click_action: prev_page

  next_page:
    type: button
    item: ARROW
    name: "<yellow>下一页</yellow>"
    click_action: next_page

text:
  title: "<light_purple>锻造图鉴</light_purple>"
  subtitle: "<gray>第 %page% 页 / 共 %total_pages% 页</gray>"
  footer: ""
```

***

## API 使用方式

### 基本用法（同步）

同步打开适合小型 GUI 和轻量级面板。通常的使用思路是：

1. 选定一个模板。
2. 准备好本次打开需要的替换数据。
3. 交给 GUI 服务在主线程直接渲染并打开。

需要具体接口签名时，请看 [EmakiCoreLib API](EmakiCoreLib-API)。

### 异步用法

异步打开适合大界面、复杂物品渲染和外部数据参与的场景。推荐做法是：

1. 异步准备好展示数据。
2. 让 GUI 系统完成预渲染。
3. 回主线程把 Inventory 真正打开给玩家。

### 动态替换

在打开 GUI 时可以传入动态数据，用于在渲染时替换模板中的占位符：

典型替换值包括：

- 当前页码
- 玩家余额
- 当前容量与需求容量
- 配方名称、描述、品质或预览结果

这些替换值会在 `GuiItemBuilder` 构建物品时被应用到 `name` 和 `lore` 字段中。

***

## 最佳实践

### 槽位规划建议

1.   边框先行：   先用 `display` 类型的玻璃板围好边框，再规划内部功能区
2.   功能分区：   将输入区、输出区、信息区、按钮区分开布置，符合直觉
3.   留白：   不必填满每一格，适当的留白让界面更清晰
4.   一致性：   相同功能的槽位使用相同的视觉风格

### 性能优化

1.   大型 GUI 使用异步渲染：   54 格全填充且物品构建复杂时，优先使用 `openAsync()`
2.   缓存模板对象：   `GuiTemplateParser.parse()` 结果应缓存复用，不要每次打开都重新解析
3.   避免频繁刷新：   不要在每次点击后重建整个 Inventory，尽量只更新变化的槽位
4.   轻量级音效：   音效配置保持简洁，避免复杂的条件判断

### 安全注意事项

1.   始终取消点击事件：   `GuiService` 已自动处理（`event.setCancelled(true)`），但自定义 Handler 中也应注意
2.   验证会话有效性：   在 `onSlotClick` 中检查 session 和 slot 是否有效
3.   清理资源：   在 `onClose` 中释放临时资源（临时数据、定时任务等）
4.   防止重复提交：   对于确认类按钮，添加防抖机制（cooldown）

