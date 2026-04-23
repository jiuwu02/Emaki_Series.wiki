# EmakiGem 宝石系统

本页说明当前玩家最常用的两项能力：

- 宝石镶嵌
- 宝石取出

重点会同时区分“玩家默认 GUI 主流程”和“底层服务层行为”，避免把服务层细节误写成玩家必须这样做。

## 当前主 GUI 的入口与模式

当前主宝石 GUI 使用 `gui/gem/default.yml`，支持两种模式：

- `INLAY`
- `EXTRACT`

当前稳定的玩家入口应写成：

```bash
/emakigem gui inlay
/emakigem gui extract
```

`config.yml -> gui.default_mode` 仍然存在，但当前 `/emakigem` 根命令只显示帮助，不再直接按该字段打开 GUI。

## 当前主 GUI 槽位

| 逻辑槽位 | 物理槽位 | 作用 |
| ---- | ---- | ---- |
| `target_item` | `10` | 目标装备 |
| `socket_info` | `19` | 操作说明 |
| `socket_summary` | `25` | 插槽统计 |
| `socket_slots` | `12`、`13`、`14`、`15`、`21`、`22`、`23` | 宝石槽位区 |
| `preview_display` | `16` | 操作预览 |
| `confirm` | `34` | 确认按钮 |
| `mode_inlay` | `39` | 镶嵌模式 |
| `mode_extract` | `40` | 取出模式 |

## 镶嵌系统

### 当前玩家主流程

```mermaid
sequenceDiagram
    participant P as 玩家
    participant G as 主宝石GUI
    participant S as GemStateService
    participant I as GemInlayService
    participant A as CoreLib Assembly

    P->>G: 打开主宝石GUI
    P->>G: 放入目标装备
    G->>S: 解析装备定义与当前宝石状态
    P->>G: 拖着宝石点击空闲已开孔槽
    G-->>P: 显示镶嵌预览
    P->>G: 点击确认
    G->>I: 执行镶嵌
    I->>A: 构建 gem 层并重建物品
    A-->>P: 写回装备
```

### 当前 GUI 内的交互提示

`GemGuiRenderer` 当前直接写出了用户提示：

- 镶嵌模式：`拖着宝石点击已开孔的空槽进入镶嵌预览`
- 未开孔槽：提示通过独立开孔 GUI 处理

这也是当前为什么不再推荐把“右键装备镶嵌”写成文档主路径。

### 当前镶嵌前的校验顺序

`GemInlayService.inlay(...)` 当前会依次校验：

1. 目标装备是否命中某条 `GemItemDefinition`
2. 目标槽位是否存在
3. 目标槽位是否已开启
4. 目标槽位是否为空
5. 宝石物品是否可识别
6. 装备整体是否允许该宝石类型
7. 宝石本身是否兼容该槽位类型
8. 是否超过 `max_same_type`
9. 是否超过 `max_same_id`

### 当前同类型 / 同 ID 限制

这两项都来自装备定义：

- `max_same_type`
- `max_same_id`

其中：

- `max_same_type > 0` 才真正启用限制
- `max_same_id` 至少为 `1`

## 当前镶嵌成功率与失败行为

### 全局配置入口

```yaml
inlay_success:
  enabled: false
  default_chance: 100.0
  rate_formula: "{default_chance} - ({tier} - 1) * 5"
  failure_action: "return_gem"
```

### 当前成功率规则

若 `enabled: false`，当前视为 `100%` 成功。

若启用，则会按：

- `default_chance`
- `tier_chance`
- `rate_formula`

计算最终成功率。

### 当前失败行为的真实语义

`GemInlayService` 现在对三种失败动作的处理如下：

| `failure_action` | 失败是否消耗宝石 | 失败是否扣除经济 / 材料 |
| ---- | ---- | ---- |
| `return_gem` | 否 | 否 |
| `destroy_gem` | 是 | 是 |
| `destroy_both` | 是 | 否 |

这是当前实现里很容易被旧文档写错的一点。

## 当前镶嵌成功后发生什么

镶嵌成功不是“把一段文字插进去”，而是：

1. 构造新的 `GemState`
2. 把目标槽位写入宝石实例
3. 通过 `GemStateService.applyState(...)` 生成新的 `gem` 层
4. 调用 CoreLib 重建最终装备
5. 按需写入 `ea_attributes`

## 取出系统

### 当前玩家主流程

1. 切换到 `EXTRACT` 模式
2. 点击一个已镶嵌宝石的槽位
3. GUI 显示取出预览
4. 点击确认
5. 系统扣除取出成本、移除槽位宝石、返还独立宝石物品

### 当前取出成本

取出成本来自每颗宝石定义的：

- `extract_cost.currencies`
- `extract_cost.materials`

例如默认红宝石：

```yaml
extract_cost:
  currencies:
    - provider: "vault"
      base_cost: 500
      cost_formula: "{base_cost} * {tier}"
  materials:
    - item: "minecraft-iron_nugget"
      amount: 1
```

## `extract_return` 的当前真实语义

当前支持三种返回模式：

| 模式 | 当前含义 |
| ---- | ---- |
| `original` | 原样返还当前等级宝石 |
| `downgrade` | 按概率降级后返还 |
| `destroy` | 不返还 |

### 这里最容易被误写的一点

当前 `downgrade` **不是固定必降**。`GemExtractService.createReturnedGem(...)` 的逻辑是：

- 仅当随机值 `< degraded_chance` 时才降级
- 降级等级由 `downgrade_levels` 控制
- 降到 `<= 0` 时直接不返还

也就是说：

```yaml
extract_return:
  mode: "downgrade"
  downgrade_levels: 1
  degraded_chance: 0.0
```

在当前实现里几乎等于“不会触发降级返还”。

## 当前 Gem 层为什么适合回滚

因为装备上的宝石状态由 `GemState` 表示，并通过 `GemStateService` 写成 `gem` 命名空间层。

### 清理宝石层的标准做法

```bash
/emakigem clearstate
```

这会：

1. 调用 `assemblyService.removeLayer(itemStack, "gem")`
2. 重建物品
3. 清掉 Gem 对应的 PDC 属性写入

## 当前与 EmakiAttribute 的关系

宝石定义可以同时提供：

- `stats`
- `ea_attributes`

其中：

- `stats` 面向 CoreLib 展示与结构化模板变量
- `ea_attributes` 面向 EmakiAttribute 战斗层

## 当前策划建议

1. 把装备上的宝石展示迁移到 `structured_presentation`。
2. 把“镶嵌失败要不要吞宝石、要不要吞钱”明确设计清楚，再写 `failure_action`。
3. 取出降级若要做随机退化，重点调 `degraded_chance`，不要只看 `mode`。

## 相关页面

- [EmakiGem-Socket-System](./EmakiGem-Socket-System.md)
- [EmakiGem-Opener-System](./EmakiGem-Opener-System.md)
- [EmakiGem-Upgrade-System](./EmakiGem-Upgrade-System.md)
- [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
