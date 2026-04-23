# EmakiForge GUI 模板

本页按当前资源文件说明 Forge 模块的 GUI 模板结构。当前默认包含三份模板：

- `forge_gui.yml`
- `recipe_book.yml`
- `editor_gui.yml`

其中玩家最常接触的是锻造台与配方图鉴，管理员最常接触的是编辑器。

## 模板文件列表

| 文件 | `id` | 行数 | 当前用途 |
| ---- | ---- | ---- | ---- |
| `forge_gui.yml` | `forge_gui` | `5` | 玩家锻造台 |
| `recipe_book.yml` | `recipe_book` | `6` | 配方图鉴 |
| `editor_gui.yml` | `editor_gui` | `6` | 配方编辑器 |

## 锻造台模板 `forge_gui.yml`

### 基础信息

| 项目 | 当前值 |
| ---- | ---- |
| `id` | `forge_gui` |
| `title` | `<dark_gray>锻造台 - {recipe}</dark_gray>` |
| `rows` | `5` |

### 当前物理槽位分布

| 逻辑槽位 | 物理槽位 | 说明 |
| ---- | ---- | ---- |
| `blueprint_inputs` | `10`、`19` | 图纸输入 |
| `capacity_display` | `16` | 容量只读显示 |
| `required_materials` | `20`、`11`、`29` | 必需材料槽 |
| `optional_materials` | `13`、`14`、`22`、`23`、`31`、`32` | 可选材料槽 |
| `confirm` | `34` | 确认按钮 |

当前默认模板没有单独声明 `target_item` 逻辑槽位；`25` 号位仍属于 `core_frame` 区域。

### 边框与装饰槽

| 区域 | 物理槽位 |
| ---- | ---- |
| `top_frame` | `0-8` |
| `side_frame` | `36-44` |
| `core_frame` | `9`、`12`、`15`、`17`、`18`、`21`、`24`、`25`、`26`、`27`、`28`、`30`、`33`、`35` |

### 当前布局示意

```mermaid
flowchart TD
    row1["0 1 2 3 4 5 6 7 8<br/>top_frame"]
    row2["9 | 10 蓝图 | 11 必需材料 | 12 | 13 可选 | 14 可选 | 15 | 16 容量 | 17"]
    row3["18 | 19 蓝图 | 20 必需材料 | 21 | 22 可选 | 23 可选 | 24 | 25 core_frame | 26"]
    row4["27 | 28 | 29 必需材料 | 30 | 31 可选 | 32 可选 | 33 | 34 确认 | 35"]
    row5["36 37 38 39 40 41 42 43 44<br/>side_frame"]
```

### 当前模板对玩家的提示文本

当前默认 `forge_gui.yml` 里，玩家真正直接可见且有明确逻辑用途的槽位，主要是图纸、材料、容量显示和确认按钮。旧 Wiki 中把 `25` 号位写成 `target_item` 的说法，已经不再符合当前模板资源。

#### `required_materials`

当前文案是“这里会接收配方固定材料”。

#### `optional_materials`

当前文案明确提示“可选材料会按配方生效并消耗容量”。

#### `capacity_display`

当前会显示：

- 当前容量 `{current}`
- 容量上限 `{max}`
- 容量状态 `{capacity_state}`

### 当前虚拟物品

`forge_gui.yml` 当前定义了一个关键虚拟物品：

#### `confirm_blocked`

当可选材料容量超限时，确认按钮会切换为：

- `item: BARRIER`
- `display_name: <red>无法锻造</red>`

并提示：

- 当前容量 `{current}/{max}`
- 可选材料容量已超出上限
- 减少材料后再试一次

### 当前文本模板

`texts.capacity_state` 当前包含四个状态：

| 键 | 当前值 |
| ---- | ---- |
| `waiting` | 等待图纸 |
| `overflow` | 已超限 |
| `warning` | 接近上限 |
| `normal` | 正常 |

## 配方图鉴模板 `recipe_book.yml`

### 基础信息

| 项目 | 当前值 |
| ---- | ---- |
| `id` | `recipe_book` |
| `rows` | `6` |
| `title` | `<dark_gray>配方图鉴</dark_gray>` |

### 当前槽位结构

| 逻辑槽位 | 物理槽位 | 用途 |
| ---- | ---- | ---- |
| `recipe_list` | `0-44` | 配方内容区 |
| `prev_page` | `45` | 上一页 |
| `footer_fill` | `46`、`47`、`48`、`50`、`51`、`52` | 页脚填充 |
| `close` | `49` | 关闭 |
| `next_page` | `53` | 下一页 |

### 当前图鉴条目虚拟物品

`virtual_items.recipe_entry` 会显示：

- `{recipe_name}`
- `{unlock_state}`
- `配方ID`
- `{crafted_state}`
- `{click_hint}`

对应文本模板包括：

- `unlocked`
- `locked`
- `crafted`
- `uncrafted`
- `click_hint`

## 编辑器模板 `editor_gui.yml`

编辑器不是单页布局，而是一个多页面模板系统。当前定义了五类页面：

| 页面 | 作用 |
| ---- | ---- |
| `index` | 入口页 |
| `list` | 资源列表页 |
| `document` | 文档树编辑页 |
| `grid` | 槽位网格编辑页 |
| `confirm` | 关闭确认页 |

### 当前 `index` 页

- `recipe` 按钮在 `22`
- `close` 按钮在 `49`

### 当前 `list` 页

- `content_slots`: `0-44`
- `back`: `45`
- `prev_page`: `46`
- `create`: `47`
- `summary`: `49`
- `next_page`: `52`
- `close`: `53`

### 当前 `document` 页

页面支持多种内容模板：

- `map`
- `list`
- `boolean`
- `number`
- `scalar`

底部按钮包括：

- `back`
- `prev_page`
- `add`
- `save`
- `context`
- `context_source`
- `grid`
- `delete`
- `next_page`
- `close`

### 当前 `grid` 页

主要用于编辑槽位型节点，底部按钮包括：

- `back_document`
- `prev_page`
- `save`
- `summary`
- `next_page`
- `close`

## 当前模板设计对运维的意义

### 玩家层

- 锻造台的必需材料和可选材料是物理分开的
- 容量状态是模板原生展示的一部分
- 图鉴与锻造台是两个独立 GUI

### 管理层

- 编辑器已经支持列表页、文档页和网格页切换
- 新建 / 编辑 / 删除配方都围绕 `editor_gui.yml`

## 当前排查建议

### 打开 GUI 后槽位和文档不一致

优先检查：

- 当前资源文件是否被自定义覆盖
- 是否已经 `reload`
- 你看的文档是不是旧版截图或旧版模板

### 确认按钮变成屏障

优先理解为容量问题，而不是权限问题。先看：

- 根级 `forge_capacity`
- 可选材料的 `capacity_cost`
- 是否用了扩容材料

## 相关页面

- [EmakiForge-Workflow](./EmakiForge-Workflow.md)
- [EmakiForge-Recipes](./EmakiForge-Recipes.md)
