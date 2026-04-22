# EmakiAttribute 条件系统

条件系统用于在属性绑定到物品或实体之前，检查是否满足特定前置要求。当前版本的条件文件主写法是根级 `conditions:`，每个条目都是一条结构化条件项。

> **源码位置**：`src/main/resources/conditions/`

---

## 目录

- [条件文件结构](#条件文件结构)
- [默认绑定条件](#默认绑定条件)
- [装备等级条件](#装备等级条件)
- [条件求值模式](#条件求值模式)
- [占位符支持](#占位符支持)

---

## 条件文件结构

每个条件定义存放在 `conditions/` 目录下，为一个 `.yml` 文件：

```yaml
enabled: true                    # 是否启用此条件
source_id: condition_identifier  # 条件标识符
condition_type: all_of           # 求值模式
required_count: 2               # 仅部分模式需要
invalid_as_failure: true         # 求值失败时是否视为不通过
conditions:
  - type: pdc_meta
    key: required_level
    condition: "%value% <= %player_level%"
  - type: lore_regex
    pattern: "装备等级需求: Lv\\.(\\d+)"
    condition: "$1 <= %player_level%"
```

| 字段                 | 类型    | 必填 | 默认值  | 说明                                 |
| -------------------- | ------- | ---- | ------- | ------------------------------------ |
| `enabled`            | boolean | ❌    | `true`  | 是否启用                             |
| `source_id`          | string  | ✅    | —       | 条件唯一标识，用于日志和引用         |
| `condition_type`     | string  | ❌    | `all_of` | 条件项组合方式（见下方说明）         |
| `required_count`     | number  | ❌    | `1`     | `at_least` / `exactly` 模式的阈值    |
| `invalid_as_failure` | boolean | ❌    | `true`  | 条件表达式无法解析时是否视为条件不通过 |
| `conditions`         | list    | ✅    | `[]`    | 条件项列表，当前推荐主写法           |

> 兼容说明：当前源码仍兼容旧字段 `checks:`，但 Wiki、默认资源和后续示例都以 `conditions:` 作为主写法。

### `conditions` 条目字段

每个 `conditions` 条目当前支持以下字段：

| 字段 | 说明 |
| ---- | ---- |
| `type` | 条件类型，支持 `pdc_meta`、`pdc_attribute`、`lore_regex`、`source_id` |
| `key` | `pdc_meta` / `pdc_attribute` 读取的键名 |
| `pattern` | `lore_regex` 或先正则再比较时使用的正则 |
| `condition` | 真正执行比较的表达式，可用 `%value%` 和 `$1..$n` |
| `require_match` | 对正则类条件，未命中时是否视为失败，默认 `true` |

## 条件求值模式

| 模式 | 含义 |
| ---- | ---- |
| `all_of` | 所有条件必须全部通过（AND） |
| `any_of` | 任一条件通过即可（OR） |
| `at_least` | 至少满足 `required_count` 个条件 |
| `exactly` | 恰好满足 `required_count` 个条件 |
| `none_of` | 所有条件都不通过时才通过 |

## 默认绑定条件

**文件**：`conditions/default_bind.yml`

这是属性绑定时执行的全局前置检查。当物品上的属性被解析并准备应用到实体时，会先经过此条件链。

## 装备等级条件

**文件**：`conditions/default_equipment_level.yml`

这是一个典型的条件使用示例，用于限制只有达到特定装备等级的玩家才能获得某些属性加成。

```yaml
enabled: false
source_id: gem_equipment_level
condition_type: all_of
invalid_as_failure: true
conditions:
  - type: lore_regex
    pattern: "装备等级需求: Lv\\.(\\d+)"
    condition: "$1 <= %player_level%"
```

### 字段说明

| 字段                 | 值                                                    | 说明                           |
| -------------------- | ----------------------------------------------------- | ------------------------------ |
| `enabled`            | `false`                                               | 当前默认关闭                   |
| `source_id`          | `gem_equipment_level`                                 | 标识来源为宝石/装备的等级系统  |
| `condition_type`     | `all_of`                                              | 所有列出的条件都必须满足       |
| `invalid_as_failure` | `true`                                                | 占位符无法解析时视为条件不通过 |
| `conditions[0].type` | `lore_regex`                                           | 从 Lore 纯文本中提取等级需求   |
| `conditions[0].pattern` | `装备等级需求: Lv\.(\d+)`                         | 捕获 Lore 中的等级数字         |
| `conditions[0].condition` | `$1 <= %player_level%`                           | 捕获值 ≤ 玩家当前等级          |

### 占位符说明

| 占位符                              | 来源               | 说明                          |
| ----------------------------------- | ------------------ | ----------------------------- |
| `%source_attribute_required_level%` | 属性来源（如宝石） | 该属性/物品要求的最低装备等级 |
| `%player_level%`                    | 玩家上下文         | 玩家当前的装备等级            |

### 启用方法

将 `enabled` 改为 `true`：

```yaml
enabled: true
source_id: gem_equipment_level
condition_type: all_of
invalid_as_failure: true
conditions:
  - type: lore_regex
    pattern: "装备等级需求: Lv\\.(\\d+)"
    condition: "$1 <= %player_level%"
```

启用后，任何带有 `required_level` 元数据的属性来源都会触发此检查。若玩家等级不足，该属性将不会生效。

## 自定义条件示例

### 按来源元数据限制属性

```yaml
enabled: true
source_id: vip_only_attributes
condition_type: any_of
invalid_as_failure: true
conditions:
  - type: pdc_meta
    key: required_permission
    condition: "%value% == none"
  - type: pdc_meta
    key: required_permission
    condition: "%player_has_permission_vip.use% == true"
```

### 按世界限制属性

```yaml
enabled: true
source_id: pvp_restricted
condition_type: all_of
invalid_as_failure: true
conditions:
  - type: pdc_meta
    key: pvp_tag
    condition: "%value% == true"
  - type: source_id
    condition: "%player_world% == world_pvp"
```

### 复合条件：多维度检查

```yaml
enabled: true
source_id: advanced_check
condition_type: all_of
invalid_as_failure: true
conditions:
  - type: pdc_meta
    key: min_level
    condition: "%player_level% >= %value%"
  - type: pdc_meta
    key: min_hp
    condition: "%player_health% >= %value% || %source_meta_ignore_hp% == true"
  - type: source_id
    condition: "%player_world% != world_creative"
```

## 条件与动作系统的关系

Attribute 的条件系统语法与 CoreLib [动作系统](./EmakiCoreLib-Action-System.md) 的 `@if` 前缀共享同一套表达式解析器，因此支持的运算符和逻辑组合方式一致：

| 运算符 | 含义     | 适用类型      |
| ------ | -------- | ------------- |
| `==`   | 等于     | 数值 / 字符串 |
| `!=`   | 不等于   | 数值 / 字符串 |
| `<`    | 小于     | 仅数值        |
| `<=`   | 小于等于 | 仅数值        |
| `>`    | 大于     | 仅数值        |
| `>=`   | 大于等于 | 仅数值        |
| `&&`   | 逻辑与   | 单行内有效    |
| \|\|   | 逻辑或   | 单行内有效    |

## 注意事项

1. **条件文件按文件名字典序加载**，若有多个条件文件需注意命名顺序
2. **`invalid_as_failure: true`** 是安全默认值——如果某个占位符无法解析（如依赖的外部插件未安装），条件会被判定为不通过，而不是跳过
3. **修改条件后需要 `/emakiattribute reload` 才能生效**
4. **条件表达式中的占位符会在求值前被替换**，确保所有引用的占位符在对应上下文中可用

## 配合阅读

- [属性系统](./EmakiAttribute-Attribute-System.md) — 属性定义与绑定流程
- [伤害引擎](./EmakiAttribute-Damage-Engine.md) — 属性如何参与伤害计算
- [动作系统](./EmakiCoreLib-Action-System.md) — 共享的表达式语法参考
