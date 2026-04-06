# EmakiForge 配方系统

配方（Recipe）是 EmakiForge 的核心配置单元，定义了一次完整锻造流程所需的全部信息——从输入物品、蓝图要求到品质配置和动作反馈。

---

## 目录

- [EmakiForge 配方系统](#emakiforge-配方系统)
  - [目录](#目录)
  - [配方文件结构](#配方文件结构)
    - [顶层字段](#顶层字段)
    - [目标物品 (target\_item)](#目标物品-target_item)
    - [蓝图要求 (blueprint\_requirements)](#蓝图要求-blueprint_requirements)
    - [必需材料 (required\_materials)](#必需材料-required_materials)
    - [可选材料 (optional\_materials)](#可选材料-optional_materials)
    - [条件系统 (conditions)](#条件系统-conditions)
    - [品质配置 (quality)](#品质配置-quality)
    - [GUI 布局 (gui)](#gui-布局-gui)
    - [结果配置 (result)](#结果配置-result)
    - [动作阶段 (action)](#动作阶段-action)
  - [完整配方示例](#完整配方示例)
  - [Recipe 配置结构](#recipe-配置结构)
  - [配方匹配机制](#配方匹配机制)

---

## 配方文件结构

配方 YAML 文件存放在 `recipes/` 目录下。

### 顶层字段

```yaml
id: "flame_sword"                              # 配方唯一标识
display_name: "<gold>烈焰之剑锻造配方</gold>"    # 显示名称（MiniMessage）

target_item:                                    # 目标物品定义
  item: "diamond_sword"
  forge_capacity: 35

blueprint_requirements: [...]                    # 蓝图要求列表
required_materials: [...]                       # 必需材料列表
optional_materials: { ... }                     # 可选材料配置
condition_type: "all_of"                         # 条件模式
conditions: []                                  # 条件表达式列表
quality: { ... }                                # 品质配置
gui: { ... }                                    # GUI 布局映射
result: { ... }                                 # 结果配置
action:                                         # 动作阶段
  pre: [...]
  success: [...]
  failure: [...]
permission: null                                # 所需权限
```

| 字段                       | 类型           | 必填 | 默认值     | 说明                                      |
| -------------------------- | -------------- | ---- | ---------- | ----------------------------------------- |
| `id`                       | String         | ✅    | —          | 唯一标识符                                |
| `display_name`             | String         | ❌    | 同 id      | 显示名称                                  |
| `target_item`              | ItemSource     | ❌    | null       | 目标物品（Material + forge_capacity）     |
| `forge_capacity`           | int            | ❌    | 0          | 锻造所需总容量（也可写在 target_item 内） |
| `blueprint_requirements`   | List           | ✅    | `[]`       | 蓝图需求列表                              |
| `required_materials`       | List           | ✅    | `[]`       | 必需材料列表                              |
| `optional_materials`       | Object         | ❌    | defaults   | 可选材料配置                              |
| `condition_type`           | String         | ❌    | `"all_of"` | 条件求值模式                              |
| `condition_required_count` | int            | ❌    | `0`        | 条件通过所需数量                          |
| `conditions`               | List\<String\> | ❌    | `[]`       | 条件表达式列表                            |
| `quality`                  | Object         | ❌    | defaults   | 品质覆盖配置                              |
| `gui`                      | Object         | ❌    | `{}`       | GUI 槽位映射                              |
| `result`                   | Object         | ❌    | defaults   | 结果输出与元数据配置                      |
| `action`                   | Object         | ❌    | empty      | 四阶段动作列表                            |
| `permission`               | String         | ❌    | null       | 执行此配方所需的权限                      |

### 目标物品 (target_item)

```yaml
target_item:
  item: "diamond_sword"           # Bukkit Material 或自定义物品标识
  forge_capacity: 35              # 此配方需要的锻造容量
```

> **注意：** `forge_capacity` 也可以写在顶层（与 `target_item` 同级），两者取其一即可。如果都写了，优先使用顶层的值。

### 蓝图要求 (blueprint_requirements)

支持**多选一**或**全部需要**的灵活蓝图匹配：

```yaml
blueprint_requirements:
  - requirement_mode: "any_of"     # 任一满足即可（OR 逻辑）
    blueprint_options:
      - selector:
          kind: "id"               # 匹配方式：按 ID
          value: "weapon_sword"    # 蓝图 ID
        count: 1                   # 需要数量
      - selector:
          kind: "id"
          value: "universal_blueprint"
        count: 1

  - requirement_mode: "all_of"     # 全部需要（AND 逻辑）
    blueprint_options:
      - selector:
          kind: "tag"              # 匹配方式：按标签
          value: "rare"
        count: 2
```

**字段说明：**

| 字段                                 | 说明                                                            |
| ------------------------------------ | --------------------------------------------------------------- |
| `requirement_mode`                   | `"any_of"` = 任一选项满足即可；`"all_of"` = 所有选项都必须满足  |
| `blueprint_options[].selector.kind`  | `"id"` = 按 Blueprint.id 匹配；`"tag"` = 按 Blueprint.tags 匹配 |
| `blueprint_options[].selector.value` | 匹配的目标值                                                    |
| `blueprint_options[].count`          | 需要该蓝图/标签的数量                                           |

**Blueprint 匹配逻辑：**


### 必需材料 (required_materials)

```yaml
required_materials:
  - id: "iron_essence"       # 材料 ID（对应 materials/*.yml 中的 id）
    count: 3                 # 需要数量
  - id: "flame_crystal"
    count: 1
```

每个条目对应 ``ForgeMaterial`` 定义的材料。

### 可选材料 (optional_materials)

```yaml
optional_materials:
  enabled: true                      # 是否启用可选材料功能
  whitelist:                         # 允许放入的白名单（材料 ID 列表）
    - "chi_yan_jing"
    - "qing_feng_mu"
    - "yun_lei_sha"
    - "forge_capacity_core"
  blacklist: []                      # 禁止放入的黑名单
  max_count: 3                       # 最多放入多少个可选材料
```

**默认值：**

| 字段        | 默认值              |
| ----------- | ------------------- |
| `enabled`   | `false`             |
| `whitelist` | `[]`（空=允许所有） |
| `blacklist` | `[]`                |
| `max_count` | `5`                 |

当 `enabled=false` 时，可选材料槽位不显示，玩家无法放入可选材料。

### 条件系统 (conditions)

```yaml
condition_type: "all_of"             # 求值模式
# condition_required_count: 0       # at_least/exactly 模式时使用
conditions:                          # 条件表达式列表（留空=无条件限制）
  - "%player_level% >= 10"           # 示例：玩家等级 >= 10 才能锻造
  - "%player_has_permission% == true" # 示例：特定权限检查
```

**支持的 condition_type 值：**

| 模式         | 含义              | condition_required_count 用途 |
| ------------ | ----------------- | ----------------------------- |
| `all_of`     | 所有条件必须通过  | 忽略                          |
| `any_of`     | 任一条件通过即可  | 忽略                          |
| `at_least N` | 至少 N 个条件通过 | N 的值                        |
| `exactly N`  | 恰好 N 个条件通过 | N 的值                        |

条件表达式的语法与 CoreLib Action System 的 [@if 控制前缀](CoreLib-Action-System.md#if-条件判断) 完全一致。

### 品质配置 (quality)

配方级别可覆盖全局品质设置：

```yaml
quality:
  enabled: true                     # 是否启用品质（false 则使用全局默认）
  custom_pool: []                   # 自定义品质池（空=使用全局池）
  guarantee:
    enabled: true                   # 是否启用保底机制
    attempts: 60                    # 保底重试次数上限
    minimum: "无暇"                 # 保底最低品质名称
```

**与全局 config.yml 的关系：**
- `enabled: false` → 使用 `config.yml` 中 `quality.tiers` 的全局配置
- `custom_pool: ["平庸-60-1.0", "精良-30-1.05"]` → 仅使用此配方专属的品质池
- 保底参数（`guarantee.*`）始终可在此处覆盖全局设置

### GUI 布局 (gui)

将配方所需的槽位映射到 GUI 模板的逻辑槽位名：

```yaml
gui:
  template: "forge_gui"             # 使用的 GUI 模板 ID
  slots:
    blueprint_inputs: [10, 11]      # 蓝图放入这些物理槽位
    target_item: [13]               # 目标物品槽位
    required_materials: [19, 20, 21]   # 必需材料槽位
    optional_materials: [28, 29, 30, 31, 32]  # 可选材料槽位
    capacity_display: [22]          # 容量显示槽位
    confirm: [40]                   # 确认按钮槽位
    result_preview: [24]            # 结果预览槽位
```

槽位值支持范围语法 `[0-8]` 和离散列表 `[10,11,12]`。

### 结果配置 (result)

```yaml
result:
  output_item:                       # 覆盖目标物品（可选，通常不写则用 target_item）
    item: "diamond_sword"

  action:                            # 结果生成后的动作列表
    - 'sendmessage text="<green>成功!</green>"'
    - "playsound sound=minecraft:block.anvil.use volume=1 pitch=1"

  meta_actions:                      # 物品元数据修改
    name_modifications:              # 名称修改规则
      - action: "replace"
        value: "<gold>烈焰锻剑</gold>"
    lore_actions:                    # Lore 修改规则
      - action: "append"
        content:
          - "<gray>锻造属性:</gray>"
          - "<dark_gray>由 EmakiForge 锻造</dark_gray>"
```

**name_modifications 支持的 action 类型：**

| action           | 说明               |
| ---------------- | ------------------ |
| `replace`        | 替换整个名称       |
| `prepend_prefix` | 在名称前面添加前缀 |
| `append_suffix`  | 在名称后面添加后缀 |

**lore_actions 支持的 action 类型：**

| action            | 说明                            |
| ----------------- | ------------------------------- |
| `append`          | 追加到 Lore 末尾                |
| `prepend`         | 插入到 Lore 开头                |
| `insert_below`    | 在匹配指定 pattern 的行下方插入 |
| `replace_pattern` | 替换匹配指定 pattern 的行       |

### 动作阶段 (action)

配方的四阶段动作，在流程的不同时机触发：

```yaml
action:
  pre:                               # 锻造开始前（点击确认后、消耗材料前）
    - 'sendactionbar text="<gray>正在熔铸...</gray>"'

  success:                           # 整体成功完成后
    - 'sendmessage text="<aqua>锻造完成!</aqua>"'

  failure:                           # 任何步骤失败时
    - '@if="%forge_error_key% == forge.error.action_failed" sendmessage text="<red>操作失败</red>"'
```

各阶段的详细说明见 [CoreLib Action System — Forge 集成示例](CoreLib-Action-System.md#forge-集成示例)。

---

## 完整配方示例

以下是一个真实可用的完整配方文件 —— ``flame_sword.yml``：

```yaml
id: "flame_sword"
display_name: "<gold>烈焰之剑锻造配方</gold>"

target_item:
  item: "diamond_sword"
  forge_capacity: 35

blueprint_requirements:
  - requirement_mode: "any_of"
    blueprint_options:
      - selector:
          kind: "id"
          value: "weapon_sword"
        count: 1
      - selector:
          kind: "id"
          value: "universal_blueprint"
        count: 1

required_materials:
  - id: "iron_essence"
    count: 3
  - id: "flame_crystal"
    count: 1

optional_materials:
  enabled: true
  whitelist:
    - "chi_yan_jing"
    - "qing_feng_mu"
    - "yun_lei_sha"
    - "forge_capacity_core"
  blacklist: []
  max_count: 3

condition_type: "all_of"
conditions: []

quality:
  enabled: true
  custom_pool: []
  guarantee:
    enabled: true
    attempts: 60
    minimum: "无暇"

gui:
  template: "forge_gui"
  slots:
    blueprint_inputs: [10, 11]
    target_item: [13]
    required_materials: [19, 20, 21]
    optional_materials: [28, 29, 30, 31, 32]
    capacity_display: [22]
    confirm: [40]
    result_preview: [24]

result:
  meta_actions:
    name_modifications:
      - action: "replace"
        value: "<gold>烈焰锻剑</gold>"
    lore_actions:
      - action: "append"
        content:
          - "<gray>锻造属性:</gray>"
          - "<dark_gray>由 EmakiForge 示例配方锻造</dark_gray>"
  action:
    - 'sendmessage text="<green>锻造成功! 获得了 %forge_result_item_name%</green>"'
    - "playsound sound=minecraft:block.anvil.use volume=1 pitch=1"

action:
  pre:
    - 'sendactionbar text="<gray>烈焰之力正在熔铸...</gray>"'
  success: []
  failure:
    - '@if="%forge_error_key% == forge.error.action_failed" sendmessage text="<red>锻造前置操作失败: %forge_failure_reason%</red>"'
```

---

## Recipe 配置结构

配方加载后会被整理成统一结构，实际可以理解为以下几个配置块：

| 内部 Record                                                                                                                         | 说明                            |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| `BlueprintOption(Map<String, Object> selector, int count)`                                                                          | 单个蓝图选项（选择器+数量）     |
| `BlueprintRequirement(String mode, List<BlueprintOption> options)`                                                                  | 一组蓝图需求（mode + 选项列表） |
| `RequiredMaterial(String id, int count)`                                                                                            | 单个必需材料                    |
| `OptionalMaterialsConfig(boolean enabled, List<String> whitelist, List<String> blacklist, int maxCount)`                            | 可选材料配置                    |
| `QualityConfig(boolean enabled, List<String> customPool, boolean guaranteeEnabled, int guaranteeAttempts, String guaranteeMinimum)` | 配方级品质配置                  |
| `GuiConfig(String template, Map<String, List<Integer>> slots)`                                                                      | GUI 映射配置                    |
| `ResultConfig(ItemSource outputItem, List<String> action, List<Map> nameModifications, List<Map> loreActions)`                      | 结果配置                        |
| `ActionPhases(List<String> pre, List<String> success, List<String> failure)`                                                        | 四阶段动作容器                  |

**关键方法：**
- `requiresPermission()` — 是否设置了权限要求
- `requiresTargetInput()` — 是否需要玩家提供目标物品（outputItem 为 null 时为 true）
- `configuredOutputSource()` — 获取实际使用的输出物品源（优先 target_item，其次 result.outputItem）

---

## 配方匹配机制

系统会根据玩家当前放入的输入去寻找可用配方。

**匹配流程：**

```
1. 收集玩家放入的所有物品
    │
2. 遍历所有已加载的 Recipe
    │
3. 对每个 Recipe 检查：
    │  ├─ blueprint_requirements 是否满足
    │  │   └─ 每个 Requirement 按 mode (any_of/all_of) 检查 options
    │  ├─ required_materials 是否齐全且数量足够
    │  └─ conditions 条件是否全部通过（使用 ConditionEvaluator）
    │
4. 收集所有完全匹配的 Recipe → RecipeMatch 列表
    │
5. 如果有多个匹配，按优先级/ID 选择最佳匹配
```


