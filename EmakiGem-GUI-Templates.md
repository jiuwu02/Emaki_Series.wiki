# EmakiGem GUI 模板

本页按当前资源文件说明 Gem 模块的三套 GUI 模板。重点是给出真实槽位、真实用途和当前交互语义，而不是概念化布局。

## 当前模板总表

| 模板文件 | `id` | 行数 | 当前用途 |
| ---- | ---- | ---- | ---- |
| `gui/gem/default.yml` | `gem/default` | `5` | 镶嵌 / 取出主界面 |
| `gui/open/default.yml` | `open/default` | `4` | 开孔界面 |
| `gui/upgrade/default.yml` | `upgrade/default` | `4` | 宝石升级界面 |

## 主宝石界面 `gem/default.yml`

### 基础信息

| 项目 | 当前值 |
| ---- | ---- |
| `id` | `gem/default` |
| `title` | `<dark_gray>宝石工坊 - 装备宝石界面</dark_gray>` |
| `rows` | `5` |

### 当前物理槽位

| 逻辑槽位 | 物理槽位 | 说明 |
| ---- | ---- | ---- |
| `target_item` | `10` | 目标装备 |
| `socket_info` | `19` | 操作说明 |
| `socket_summary` | `25` | 插槽统计 |
| `socket_slots` | `12`、`13`、`14`、`15`、`21`、`22`、`23` | 宝石槽位区 |
| `preview_display` | `16` | 操作预览 |
| `confirm` | `34` | 确认操作 |
| `mode_inlay` | `39` | 镶嵌模式切换 |
| `mode_extract` | `40` | 取出模式切换 |

### 当前布局示意

```mermaid
flowchart TD
    row1["0-8 顶部边框"]
    row2["10 装备 | 12 13 14 15 槽位 | 16 预览"]
    row3["19 说明 | 21 22 23 槽位 | 25 统计"]
    row4["34 确认"]
    row5["39 镶嵌模式 | 40 取出模式"]
```

### 当前模式语义

`GemGuiRenderer` 当前写死了两条玩家提示：

- 镶嵌模式：`拖着宝石点击已开孔的空槽进入镶嵌预览`
- 取出模式：`点击已镶嵌的宝石槽进入取出确认`

这两条提示就是当前用户操作的真实语义。

## 开孔界面 `open/default.yml`

### 基础信息

| 项目 | 当前值 |
| ---- | ---- |
| `id` | `open/default` |
| `title` | `<dark_gray>开孔台</dark_gray>` |
| `rows` | `4` |

### 当前物理槽位

| 逻辑槽位 | 物理槽位 | 说明 |
| ---- | ---- | ---- |
| `target_item` | `10` | 目标装备 |
| `opener_item` | `16` | 开孔器 |
| `socket_info` | `19` | 开孔信息 |
| `socket_slots` | `12`、`13`、`14`、`21`、`22`、`23` | 可开孔位 |
| `preview_display` | `25` | 开孔预览 |
| `confirm` | `30` | 确认开孔 |

### 当前交互意义

- 装备和开孔器都需要放入 GUI
- 目标槽位由开孔 GUI 决定
- 开孔成功后会重建装备上的 `gem` 层

## 升级界面 `upgrade/default.yml`

### 基础信息

| 项目 | 当前值 |
| ---- | ---- |
| `id` | `upgrade/default` |
| `title` | `<dark_gray>宝石升级台</dark_gray>` |
| `rows` | `4` |

### 当前物理槽位

| 逻辑槽位 | 物理槽位 | 说明 |
| ---- | ---- | ---- |
| `target_gem` | `10` | 目标宝石 |
| `level_info` | `19` | 等级信息 |
| `material_slots` | `12`、`13`、`14`、`21`、`22`、`23` | 升级材料 |
| `preview` | `16` | 升级预览 |
| `success_rate` | `25` | 成功率展示 |
| `confirm` | `30` | 确认升级 |

### 当前交互意义

- 升级 GUI 不默认预载主手宝石
- 玩家必须手动把宝石放到 `10`
- 升级材料也必须手动放进 6 个材料槽

## 当前模板解析与选择方式

### 装备定义

`items/*.yml` 当前可指定：

```yaml
gui:
  gem_template: "gem/default"
  open_template: "open/default"
```

### 宝石升级定义

`gems/*.yml` 当前可指定：

```yaml
upgrade:
  gui_template: "upgrade/default"
```

### 当前默认回退

`GemGuiTemplates` 当前内置的默认模板 ID 是：

- `gem/default`
- `open/default`
- `upgrade/default`

## 当前模板对玩家体验的影响

### 主宝石界面

- 一套模板承载镶嵌与取出两种模式
- 通过 `mode_inlay` / `mode_extract` 切换

### 开孔界面

- 完全独立于主宝石界面
- 用于处理未开启槽位，不和镶嵌 / 取出混在一个界面里

### 升级界面

- 完全独立
- 只处理独立宝石升级

## 当前最常见的排查点

### 打开的是错误模板

优先检查：

- 装备定义里的 `gem_template` / `open_template`
- 宝石升级里的 `upgrade.gui_template`

### GUI 打开了但没预览

优先检查：

- 目标装备是否有效
- 目标宝石是否有效
- 当前模式是否正确
- 材料是否真的放进了 GUI 对应槽位

## 相关页面

- [EmakiGem-Gem-System](./EmakiGem-Gem-System.md)
- [EmakiGem-Opener-System](./EmakiGem-Opener-System.md)
- [EmakiGem-Upgrade-System](./EmakiGem-Upgrade-System.md)
