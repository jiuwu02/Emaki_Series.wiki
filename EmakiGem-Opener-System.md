# EmakiGem 开孔器系统

本页说明当前开孔器配置、开孔 GUI 和底层开孔判定。当前玩家主路径已经明确收敛为独立 GUI 开孔。

## 当前玩家入口

```bash
/emakigem open
```

或：

```bash
/emakigem gui open
```

## 当前开孔 GUI 模板

默认模板 `gui/open/default.yml` 当前关键槽位如下：

| 逻辑槽位 | 物理槽位 | 作用 |
| ---- | ---- | ---- |
| `target_item` | `10` | 目标装备 |
| `opener_item` | `16` | 开孔器 |
| `socket_info` | `19` | 开孔信息 |
| `socket_slots` | `12`、`13`、`14`、`21`、`22`、`23` | 可开槽位区 |
| `preview_display` | `25` | 开孔预览 |
| `confirm` | `30` | 确认开孔 |

## 当前玩家流程

```mermaid
sequenceDiagram
    participant P as 玩家
    participant G as 开孔GUI
    participant S as GemStateService
    participant O as SocketOpenerService
    participant A as CoreLib Assembly

    P->>G: /emakigem open
    P->>G: 放入装备
    P->>G: 放入开孔器
    G->>S: 解析装备定义与当前状态
    P->>G: 选择目标未开槽位
    P->>G: 点击确认
    G->>O: 执行开孔
    O->>A: 构建新 gem 层并重建物品
```

## 当前默认开孔器配置位置

开孔器不在独立目录中，而是在：

```yaml
config.yml -> socket_openers
```

当前默认包含三种：

| ID | `item_source` | `custom_model_data` | `opens_gem_types` |
| ---- | ---- | ---- | ---- |
| `attack_drill` | `minecraft:blaze_rod` | `2001` | `attack` |
| `defense_drill` | `minecraft:blaze_rod` | `2002` | `defense` |
| `universal_drill` | `minecraft:echo_shard` | `2003` | `any` |

## 当前开孔器字段

`SocketOpenerConfig` 当前支持：

| 字段 | 说明 |
| ---- | ---- |
| `enabled` | 是否启用 |
| `item_source` | 对应物品源 |
| `custom_model_data` | 自定义模型数据 |
| `display_name` | 直接显示名，可选 |
| `lore` | 直接 Lore，可选 |
| `opens_gem_types` | 支持开启的槽位类型 |
| `consume_on_success` | 成功后是否消耗 |
| `success_actions` | 成功动作 |
| `failure_actions` | 失败动作 |

### 当前默认配置的一个重要特点

当前开孔器配置直接使用 `display_name` / `lore` 来塑造物品外观，不再保留旧名称 / Lore 操作链。

## 当前开孔目标槽位如何确定

`SocketOpenerService` 当前支持两种定位方式：

### 1. 指定目标槽

若 GUI 明确指定某个槽位，则会检查：

- 该槽是否存在
- 该槽是否尚未开启
- 开孔器是否支持该槽位类型

### 2. 自动选择

若没有指定目标槽，则会调用：

`GemStateService.firstClosedSlot(...)`

按定义顺序找第一个符合开孔器类型要求的未开启槽位。

## 当前支持类型的判定方式

`SocketOpenerConfig.supportsType(...)` 当前规则是：

- 若 `opens_gem_types` 为空，则视为不限制
- 若包含目标槽位类型，则允许
- 若包含 `any`，也允许

## 当前成功后的行为

开孔成功后，系统会：

1. 在 `GemState` 中把对应槽位加入已开启集合
2. 调用 `GemStateService.applyState(...)`
3. 重建整个 `gem` 层
4. 根据 `consume_on_success` 决定是否消耗开孔器
5. 执行 `success_actions`

## 当前失败动作的执行时机

`failure_actions` 现在会在以下失败路径执行：

- 指定槽位已经开启
- 没有可用的目标槽位
- 指定槽位类型不被当前开孔器支持
- 写回装备状态失败

失败动作使用的占位符与成功动作同源，当前至少可用：

- `{player}` 目标玩家名
- `{slot}` 目标槽位索引；自动选择失败时为 `-1`
- `{opener}` 开孔器 ID
- `{item_definition_id}` 装备定义 ID

## 当前失败的主要原因

### 1. 装备无效

- 主手或 GUI 中装备未命中任何 `GemItemDefinition`

### 2. 开孔器无效

- GUI 中放的物品不匹配当前开孔器定义

### 3. 没有可用目标槽

- 装备已经没有符合条件的未开槽位
- 或你指定的槽位不属于该开孔器能开启的类型
- 这类失败现在会同时触发 `failure_actions`

## 当前管理员发放开孔器

```bash
/emakigem give opener attack_drill Player1 1
```

这是当前正确的发放路径。

## 相关页面

- [EmakiGem-Socket-System](./EmakiGem-Socket-System.md)
- [EmakiGem-GUI-Templates](./EmakiGem-GUI-Templates.md)
- [EmakiGem-Commands-and-Permissions](./EmakiGem-Commands-and-Permissions.md)
