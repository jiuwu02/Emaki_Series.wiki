# EmakiSkills 资源与消耗

本页只讨论当前技能施法前会检查什么资源、`resource_costs` 怎么写，以及为什么“本地法力定义已经有了，但现在还不能直接当成完整资源系统来用”。

## 当前支持的三类消耗 / 门槛

`resource_costs` 当前支持的 `type` 只有三种：

| 类型 | 说明 |
| ---- | ---- |
| `ea-resource` | 读取并可扣除 EmakiAttribute 资源当前值 |
| `ea-attribute-check` | 读取 EmakiAttribute 属性值做门槛判断 |
| `local-resource` | 读取玩家技能档案里的本地资源状态 |

## `resource_costs` 的字段

| 字段 | 说明 |
| ---- | ---- |
| `type` | 资源类型 |
| `target_id` | 资源或属性 ID |
| `amount` | 检查阈值或消耗量 |
| `operation` | `consume` 或 `require` |
| `failure_message` | 不足时发送给玩家的提示文本 |

## `operation` 当前的真实含义

### `consume`

- 施法前先检查是否足够
- 施法成功后再执行扣除

### `require`

- 只检查是否达到阈值
- 成功施法后不执行扣除

> [!NOTE]
> `ea-attribute-check` 本身就是只读检查；即使你把 `operation` 写成 `consume`，当前实现也不会去扣属性值。

## 使用 EmakiAttribute 的推荐写法

### 直接消耗 EA 资源 `mana`

```yaml
resource_costs:
  - type: "ea-resource"
    target_id: "mana"
    amount: 30.0
    operation: "consume"
    failure_message: "法力不足，需要 30 点法力"
```

### 只检查 EA 属性值 `mana`

```yaml
resource_costs:
  - type: "ea-attribute-check"
    target_id: "mana"
    amount: 100.0
    operation: "require"
    failure_message: "法力值上限不足，需要至少 100 点法力"
```

这也是当前 `resources/example_mana.yml` 注释里重点示范的两种写法。

## EA 桥接缺失时的真实退化

当前 `CastAttemptService` 对 EA 的处理是：

- `EaBridge` 不可用时，`ea-resource` 检查直接返回通过
- `EaBridge` 不可用时，`ea-attribute-check` 检查直接返回通过
- 成功施法后的 EA 扣除会被跳过

这意味着：

- 插件不会因为缺 EA 而彻底炸掉
- 但你的“法力门槛”会失去原本的数值约束

如果你正式服把技能平衡建立在 EA 资源上，就不应该在缺失 EA 的环境里继续按生产配置运行。

## 本地资源定义文件位置

当前目录为：

```text
plugins/EmakiSkills/resources/
```

默认样例为：

```text
resources/example_mana.yml
```

## 本地资源定义字段

当前 `LocalResourceDefinitionLoader` 会读取：

| 字段 | 说明 |
| ---- | ---- |
| `id` | 资源唯一 ID |
| `display_name` | 资源显示名 |
| `max` | 上限 |
| `default_current` | 设计上的默认当前值 |
| `regen_amount` | 设计上的每次回复量 |
| `regen_interval_ticks` | 设计上的回复间隔 |
| `clamp_min` | 最小值 |
| `clamp_max` | 最大值；`<= 0` 时回退到 `max` |

## 当前默认本地资源样例

```yaml
example_mana_version: "1.0.0"
id: mana
display_name: "<gradient:#4DA6FF:#00BFFF>魔力</gradient>"
max: 100.0
default_current: 100.0
regen_amount: 2.0
regen_interval_ticks: 20
clamp_min: 0.0
clamp_max: 100.0
```

## 但这里有一个很重要的现实限制

当前源码虽然会加载这份资源定义，也会把玩家档案里的 `local_resources` 保存到：

```text
plugins/EmakiSkills/data/<uuid>.yml
```

但它还缺两块关键运行时逻辑：

1. 新玩家档案不会自动按 `default_current` 创建本地资源状态
2. 当前没有按 `regen_amount` / `regen_interval_ticks` 自动恢复资源的服务

所以在当前版本里，如果技能写成：

```yaml
resource_costs:
  - type: "local-resource"
    target_id: "mana"
    amount: 30.0
    operation: "consume"
```

而玩家档案里又没有现成的：

```yaml
local_resources:
  mana:
    current_value: ...
```

那么这条技能通常会直接失败。

## 当前更稳妥的生产建议

### 如果你要快速上线

优先用：

- `ea-resource`
- `ea-attribute-check`

### 如果你坚持先用本地资源

那你至少还要自己补其中一条：

1. 在别的模块或二开代码里给玩家初始化 `local_resources`
2. 手动写入玩家数据文件
3. 后续再补一套本地资源初始化与恢复服务

## 当前最容易误解的地方

1. 以为 `default_current` 会在玩家第一次进入时自动生效，当前不会。
2. 以为 `regen_amount` / `regen_interval_ticks` 已经自动回蓝，当前没有对应任务。
3. 以为 `failure_message` 必须写语言键，当前直接写文本也可以，因为消息系统找不到语言项时会原样发送。

## 相关页面

- [EmakiSkills-Skill-System](./EmakiSkills-Skill-System.md)
- [EmakiSkills-GUI-and-Triggers](./EmakiSkills-GUI-and-Triggers.md)
- [EmakiSkills-FAQ](./EmakiSkills-FAQ.md)
