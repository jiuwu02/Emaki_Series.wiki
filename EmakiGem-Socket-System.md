# EmakiGem 插槽与装备定义

本页说明 `items/*.yml` 中的装备定义，也就是“哪些装备可镶嵌、有哪些槽、默认开几个、同类 / 同 ID 限制怎么判定”。

## 当前装备定义骨架

```yaml
id: "diamond_sword"

match:
  item_sources:
    - "minecraft-diamond_sword"
  slot_groups:
    - "weapon"
  lore_contains: []

slots:
  - index: 0
    type: "attack"
    display_name: "<red>攻击插槽</red>"

default_open_slots: 2

allowed_gem_types:
  - "attack"
  - "defense"
  - "utility"
  - "universal"

max_same_type: 0
max_same_id: 1

gui:
  gem_template: "gem/default"
  open_template: "open/default"

structured_presentation: {}
```

## 当前字段级说明

### `match`

当前 `GemItemDefinition.fromConfig(...)` 会读取：

| 字段 | 说明 |
| ---- | ---- |
| `item_sources` | 允许命中的物品源列表 |
| `slot_groups` | 装备槽位组 |
| `lore_contains` | Lore 文本过滤 |

#### 当前用途

- 识别这件物品属于哪条装备定义
- 决定主 GUI、开孔 GUI 是否把它当成有效装备

### `slots`

每个插槽当前由 `SocketSlot` 表示，字段如下：

| 字段 | 说明 |
| ---- | ---- |
| `index` | 插槽索引，必须 `>= 0` |
| `type` | 插槽类型 |
| `display_name` | 显示名 |

当前 `slots` 会按 `index` 排序后使用。

### `default_open_slots`

当前语义不是“随便标几个槽开启”，而是：

- 取排序后的插槽列表
- 从前往后开启前 `N` 个

在 `GemStateService.resolveState(...)` 中，每次解析状态时都会再次应用这条规则。

### `allowed_gem_types`

当前装备级白名单。判断规则是：

- 如果集合为空，则视为不限制
- 若集合包含宝石类型，允许
- 若集合包含 `any`，也允许

### `max_same_type`

当前语义：

- `0` 表示不限制
- 大于 `0` 时才启用“同类型最大数量”校验

### `max_same_id`

当前语义：

- 至少为 `1`
- 默认样例为 `1`
- 用于控制同一个宝石 ID 在同一件装备上最多镶嵌多少次

### `gui`

当前装备定义里可以指定两套模板：

| 字段 | 说明 |
| ---- | ---- |
| `gem_template` | 主宝石 GUI 模板 |
| `open_template` | 开孔 GUI 模板 |

## 当前默认样例 `diamond_sword.yml`

### 插槽定义

| 索引 | 类型 | 含义 |
| ---- | ---- | ---- |
| `0` | `attack` | 攻击槽 |
| `1` | `universal` | 通用槽 |
| `2` | `defense` | 防御槽 |

### 默认开孔数

`default_open_slots: 2`

这意味着：

- `0`、`1` 默认开启
- `2` 需要通过开孔器或开孔 GUI 解锁

## 当前兼容性判断的两层结构

当前一颗宝石要镶嵌成功，要同时通过两层判断：

### 1. 装备整体允许该类型

由 `allowed_gem_types` 决定。

### 2. 具体槽位允许该类型

由：

- 槽位的 `type`
- 宝石定义的 `socket_compatibility`

共同决定。

### 当前直观理解

- 装备级是总白名单
- 槽位级是实际落点限制

## 当前插槽类型语义

默认样例中使用了：

| 类型 | 当前常见含义 |
| ---- | ---- |
| `attack` | 武器输出槽 |
| `defense` | 防御槽 |
| `utility` | 功能槽 |
| `universal` | 通用槽 |

### 当前通用兼容规则

若宝石的 `socket_compatibility` 包含：

- 目标槽位类型
- 或 `universal`

则宝石可进入该槽。

## 当前展示配置

装备定义当前只保留一套展示入口：

- `structured_presentation`

当前推荐主路径是：

```yaml
structured_presentation:
  name_contributions:
    - slot_id: "gem.item.prefix"
      position: "PREFIX"
      order: 100
      content_template: "<gold>✦</gold> "
  lore_sections:
    - section_id: "gem.overview"
      order: 101
      lines:
        - "<dark_gray>─────────────</dark_gray>"
```

这样做的原因是：

- 装备展示可与宝石层共存
- 清理 `gem` 层时更容易整体回退

## 当前与状态系统的关系

`GemStateService` 读取装备定义后，会：

1. 读取物品已有状态
2. 若没有状态或定义 ID 不一致，则创建空状态
3. 把 `defaultOpenSlots` 对应的默认槽再次设为开启

这也是为什么“默认开孔数”在当前实现里不是一次性初始化脚本，而是持续生效的基础定义。

## 当前策划建议

1. 把高价值槽位放在后面，再配合 `default_open_slots` 做开孔成长线。
2. 用 `max_same_id: 1` 防止某一颗同名宝石重复堆叠。
3. 装备前缀和概览块优先用 `structured_presentation`。

## 相关页面

- [EmakiGem-Gem-System](./EmakiGem-Gem-System.md)
- [EmakiGem-Opener-System](./EmakiGem-Opener-System.md)
- [EmakiGem-GUI-Templates](./EmakiGem-GUI-Templates.md)
