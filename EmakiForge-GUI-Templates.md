# EmakiForge GUI 模板

EmakiForge 使用 EmakiCoreLib 的 GUI 系统来渲染锻造界面。本页文档列出了 Forge 模块提供的所有 GUI 模板文件及其用途。

---

## 目录

- [EmakiForge GUI 模板](#emakiforge-gui-模板)
  - [目录](#目录)
  - [模板文件位置](#模板文件位置)
  - [锻造主界面 (forge\_gui.yml)](#锻造主界面-forge_guiyml)
    - [完整 YAML 内容](#完整-yaml-内容)
    - [布局可视化](#布局可视化)
    - [配方如何使用此 GUI](#配方如何使用此-gui)
  - [配方图鉴 (recipe\_book.yml)](#配方图鉴-recipe_bookyml)
  - [编辑器界面 (editor\_gui.yml)](#编辑器界面-editor_guiyml)
  - [GUI 与配方的映射关系](#gui-与配方的映射关系)

---

## 模板文件位置

所有 GUI 模板存放在 `EmakiForge/src/main/resources/gui/` 目录下：

| 文件              | 用途           | 行数   | 说明                            |
| ----------------- | -------------- | ------ | ------------------------------- |
| `forge_gui.yml`   | 锻造主操作界面 | 6 行   | 玩家进行锻造的主要交互窗口      |
| `recipe_book.yml` | 配方图鉴浏览   | 4 行   | 浏览已解锁/可用配方的列表       |
| `editor_gui.yml`  | 资源管理编辑器 | 多页面 | 管理/编辑材料、蓝图、配方等资源 |

---

## 锻造主界面 (forge_gui.yml)

这是玩家执行锻造操作的核心界面，**6 行 54 格**。

### 完整 YAML 内容

```yaml
id: forge_gui
title: "<red>锻造台</red>"
rows: 6

slots:
  # === 边框区域 ===
  border_top: [0-8]
  border_bottom: [45-53]
  border_left: [0, 9, 18, 27, 36, 45]
  border_right: [8, 17, 26, 35, 44, 53]

  # === 内部功能区域 ===
  inner_area: [10-16, 19-25, 28-34, 37-43]

  # === 功能槽位 ===
  blueprint_inputs: [10, 11]         # 蓝图输入（2 格）
  target_item: [13]                   # 目标物品（1 格）
  required_materials: [19, 20, 21]   # 必需材料（3 格）
  optional_materials: [28, 29, 30, 31, 32]  # 可选材料（5 格）
  capacity_display: [22]              # 容量信息显示（1 格）
  confirm: [40]                       # 确认按钮（1 格）
  result_preview: [24]                # 结果预览（1 格）

virtual_items:
  # 边框装饰（灰色玻璃板）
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

  # 内部背景（浅灰玻璃板）
  inner_area:
    type: display
    item: LIGHT_GRAY_STAINED_GLASS_PANE
    name: " "
    click_action: none

  # 蓝图输入槽
  blueprint_inputs:
    type: input
    item: AIR
    name: "<yellow>放入蓝图</yellow>"
    lore:
      - "<gray>在此处放置锻造蓝图</gray>"
    click_action: none

  # 目标物品槽
  target_item:
    type: input
    item: AIR
    name: "<yellow>目标物品</yellow>"
    lore:
      - "<gray>放入需要锻造的基础物品</gray>"
    click_action: none

  # 必需材料槽
  required_materials:
    type: input
    item: AIR
    name: "<yellow>必需材料</yellow>"
    lore:
      - "<gray>放入锻造所需材料</gray>"
    click_action: none

  # 可选材料槽
  optional_materials:
    type: input
    item: AIR
    name: "<green>可选材料</green>"
    lore:
      - "<gray>放入额外材料以提升品质</gray>"
    click_action: none

  # 容量显示槽
  capacity_display:
    type: info
    item: EXP_BOTTLE
    name: "<aqua>锻造容量</aqua>"
    lore:
      - "<gray>当前容量: %capacity%</gray>"
      - "<gray>需求容量: %required%</gray>"
    click_action: none

  # 确认按钮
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

  # 结果预览槽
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

### 布局可视化

```mermaid
graph TB
    subgraph Row1["Row 1 (slots 0-8)"]
        BT["border_top<br/>■■■■■■■■■"]
    end
    
    subgraph Row2_3["Rows 2-3 (slots 9-26)"]
        BL1["border_left ■"]
        BP["蓝图输入<br/>(10,11)"]
        TI["目标物品<br/>(13)"]
        RM["必需材料<br/>(19,20,21)"]
        IA1["inner_area"]
        BR1["border_right ■"]
        CD["容量显示<br/>(22)"]
    end
    
    subgraph Row4_5["Rows 4-5 (slots 27-44)"]
        BL2["border_left ■"]
        OM["可选材料<br/>(28-32)"]
        IA2["inner_area"]
        BR2["border_right ■"]
        CB["确认按钮<br/>(40)"]
        RP["结果预览<br/>(24)"]
    end
    
    subgraph Row6["Row 6 (slots 45-53)"]
        BB["border_bottom<br/>■■■■■■■■■"]
    end
    
    Row1 --> Row2_3
    Row2_3 --> Row4_5
    Row4_5 --> Row6
    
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

### 配方如何使用此 GUI

配方通过 `gui` 字段将逻辑槽位名映射到物理槽位：

```yaml
# recipes/flame_sword.yml
gui:
  template: "forge_gui"
  slots:
    blueprint_inputs: [10, 11]       # → forge_gui 的 blueprint_inputs 槽位
    target_item: [13]                # → target_item 槽位
    required_materials: [19, 20, 21]  # → required_materials 槽位
    optional_materials: [28, 29, 30, 31, 32]  # → optional_materials 槽位
    capacity_display: [22]           # → capacity_display 槽位
    confirm: [40]                    # → confirm 按钮
    result_preview: [24]             # → result_preview 槽位
```

---

## 配方图鉴 (recipe_book.yml)

用于展示已解锁或可用的配方列表，**4 行 36 格**。

```yaml
id: recipe_book
title: "<light_purple>锻造图鉴</light_purple>"
rows: 4

slots:
  border: [0-8, 27-35]               # 上下边框
  content: [9-26]                     # 配方列表内容区
  prev_page: [36]                      # 上一页按钮
  next_page: [44]                      # 下一页按钮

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

---

## 编辑器界面 (editor_gui.yml)

管理员使用的资源管理 GUI，支持多页面切换。**共约 270+ 行**，包含索引页、列表页、文档页、网格页等多个子视图。

主要功能：
- 浏览/搜索已加载的材料、蓝图、配方
- 查看/编辑各资源的详细配置
- 创建新的资源定义
- 导入/导出配置

由于篇幅限制，完整内容请直接查看源文件：``editor_gui.yml``

---

## GUI 与配方的映射关系

```mermaid
flowchart TD
    A["Recipe.gui.template<br/>(\"forge_gui\")"] --> B["GuiTemplate<br/>(forge_gui.yml)"]
    
    B --> C["GuiTemplate.slots"]
    C --> D["\"blueprint_inputs\" → [10,11]"]
    C --> E["\"target_item\" → [13]"]
    C --> F["... 其他槽位映射 ..."]
    
    G["Recipe.gui.slots"] -.->|"映射到模板的物理槽位"| B
    
    G --> H["blueprint_inputs: [10, 11]"]
    G --> I["target_item: [13]"]
    G --> J["..."]
    
    style A fill:#e3f2fd
    style B fill:#fff9c4
    style C fill:#e8f5e9
    style G fill:#fce4ec
    
    note["Forge 服务层在打开 GUI 时，<br/>将 Recipe.gui.slots 中的逻辑名称<br/>与 GuiTemplate 中定义的物理槽位关联"]
    
    style note fill:#f3e5f5,stroke-dasharray: 5 5
```

