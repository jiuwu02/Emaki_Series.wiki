# EmakiForge 配方系统

配方定义了一次完整锻造流程所需的一切信息：需要什么材料、使用什么蓝图、产出什么物品、品质如何计算、成功失败时执行什么动作等。

## 配方文件

所有配方存放在 `recipes/` 目录下，每个配方一个 `.yml` 文件。

## 基本结构

```yaml
id: "flame_sword"                              # 配方ID（唯一）
display_name: "<gold>烈焰之剑锻造配方</gold>"    # 显示名称

target_item:                                    # 目标物品（成品基础）
  item: "diamond_sword"
  forge_capacity: 35                            # 所需总容量

blueprint_requirements: [...]                    # 蓝图要求
required_materials: [...]                       # 必需材料列表
optional_materials: { ... }                     # 可选材料配置
conditions: [...]                               # 条件检查
quality: { ... }                                # 品质设置
gui: { ... }                                    # GUI布局
result: { ... }                                 # 结果处理
action:                                         # 各阶段动作
  pre: [...]
  success: [...]
  failure: [...]
permission: null                                # 权限要求
```

## 主要字段说明

### 基础信息

| 字段           | 必填 | 说明                     |
| -------------- | ---- | ------------------------ |
| `id`           | ✅    | 配方的唯一标识符         |
| `display_name` | ❌    | 显示名称（支持颜色代码） |
| `permission`   | ❌    | 执行此配方所需的权限节点 |

### 目标物品 (target_item)

定义锻造产出的基础物品：

```yaml
target_item:
  item: "diamond_sword"           # 物品类型或自定义物品ID
  forge_capacity: 35              # 此配方需要的锻造容量
```

**注意：** `forge_capacity` 可以写在 `target_item` 内部或作为顶层字段，两者取其一即可。

### 蓝图要求 (blueprint_requirements)

支持灵活的蓝图匹配规则：

```yaml
blueprint_requirements:
  - requirement_mode: "any_of"     # 任一满足即可（OR逻辑）
    blueprint_options:
      - selector:
          kind: "id"               # 按ID匹配
          value: "weapon_sword"    # 蓝图ID
        count: 1                   # 需要数量

      - selector:
          kind: "id"
          value: "universal_blueprint"
        count: 1

  - requirement_mode: "all_of"     # 全部需要（AND逻辑）
    blueprint_options:
      - selector:
          kind: "tag"              # 按标签匹配
          value: "rare"
        count: 2
```

**匹配模式：**
- `"any_of"` - 列表中的任一选项满足即可
- `"all_of"` - 列表中的所有选项都必须满足

**选择器类型：**
- `"id"` - 按 Blueprint 的 ID 匹配
- `"tag"` - 按 Blueprint 的标签匹配

### 必需材料 (required_materials)

列出锻造必须的材料：

```yaml
required_materials:
  - id: "iron_essence"       # 材料ID（对应 materials/ 目录下的文件）
    count: 3                 # 需要数量
  - id: "flame_crystal"
    count: 1
```

每个材料必须在 `materials/` 目录中有对应的定义文件。

### 可选材料 (optional_materials)

允许玩家额外放入可选材料来影响结果：

```yaml
optional_materials:
  enabled: true                      # 是否启用可选材料功能
  whitelist:                         # 允许放入的白名单（材料ID列表）
    - "chi_yan_jing"
    - "qing_feng_mu"
    - "yun_lei_sha"
  blacklist: []                      # 禁止放入的黑名单
  max_count: 3                       # 最多放入多少个
```

**默认值：**
- `enabled`: false（默认关闭）
- `whitelist`: 空列表（空=允许所有材料）
- `max_count`: 5

当 `enabled=false` 时，GUI 中不会显示可选材料槽位。

### 条件检查 (conditions)

限制哪些玩家可以使用这个配方：

```yaml
condition_type: "all_of"             # 求值模式
conditions:
  - "%player_level% >= 10"           # 示例：等级>=10才能锻造
  - "%player_has_permission% == true" # 示例：权限检查
```

**支持的求值模式：**
| 模式         | 含义              |
| ------------ | ----------------- |
| `all_of`     | 所有条件必须通过  |
| `any_of`     | 任一条件通过即可  |
| `at_least N` | 至少 N 个条件通过 |
| `exactly N`  | 恰好 N 个条件通过 |

条件表达式语法与 CoreLib 动作系统的 `@if` 条件一致。

### 品质配置 (quality)

可以在配方级别覆盖全局品质设置：

```yaml
quality:
  enabled: true                     # 是否启用品质（false=使用全局设置）
  custom_pool: []                   # 自定义品质池（空=使用全局池）
  guarantee:
    enabled: true                   # 是否启用保底机制
    attempts: 60                    # 保底重试次数上限
    minimum: "无暇"                 # 保底最低品质名称
```

**与全局配置的关系：**
- `enabled: false` → 使用 `config.yml` 中的全局品质设置
- `custom_pool: ["平庸-60-1.0", "精良-30-1.05"]` → 仅使用此配方的专属品质池
- 保底参数始终可以在此处覆盖全局设置

### GUI 布局 (gui)

将配方所需的槽位映射到 GUI 模板的物理位置：

```yaml
gui:
  template: "forge_gui"             # 使用的GUI模板ID
  slots:
    blueprint_inputs: [10, 11]      # 蓝图槽位
    target_item: [13]               # 目标物品槽位
    required_materials: [19, 20, 21]   # 必需材料槽位
    optional_materials: [28, 29, 30, 31, 32]  # 可选材料槽位
    capacity_display: [22]          # 容量显示槽位
    confirm: [40]                   # 确认按钮
    result_preview: [24]            # 结果预览槽位
```

槽位值支持范围语法 `[0-8]` 和离散列表 `[10,11,12]`。

### 结果处理 (result)

定义生成成品后的额外操作：

```yaml
result:
  output_item:                       # 覆盖目标物品（通常不写）
    item: "diamond_sword"

  action:                            # 结果生成后的动作列表
    - 'sendmessage text="<green>成功!</green>"'
    - "playsound sound=minecraft:block.anvil.use"

  meta_actions:                      # 物品元数据修改
    name_modifications:              # 名称修改
      - action: "replace"
        value: "<gold>烈焰锻剑</gold>"
    lore_actions:                    # Lore修改
      - action: "append"
        content:
          - "<gray>锻造属性:</gray>"
          - "<dark_gray>由 EmakiForge 锻造</dark_gray>"
```

**名称修改操作 (name_modifications)：**

| 操作             | 效果             |
| ---------------- | ---------------- |
| `replace`        | 替换整个名称     |
| `prepend_prefix` | 在名称前添加前缀 |
| `append_suffix`  | 在名称后添加后缀 |

**Lore修改操作 (lore_actions)：**

| 操作              | 效果             |
| ----------------- | ---------------- |
| `append`          | 追加到 Lore 末尾 |
| `prepend`         | 插入到 Lore 开头 |
| `insert_below`    | 在匹配行下方插入 |
| `replace_pattern` | 替换匹配的行     |

### 动作阶段 (action)

定义锻造流程不同时机触发的动作序列：

```yaml
action:
  pre:                               # 锻造开始前（点击确认后、消耗材料前）
    - 'sendactionbar text="<gray>正在熔铸...</gray>"'

  result:                            # 结果物品生成后
    - 'sendmessage text="<green>锻造成功!</green>"'

  success:                           # 整体流程成功完成后
    - 'sendmessage text="<aqua>全部完成!</aqua>"'

  failure:                           # 任何步骤失败时
    - '@if="%forge_error_key% == forge.error.action_failed" sendmessage text="<red>操作失败</red>"'
```

各阶段的详细说明和可用占位符请查看 [CoreLib 动作系统 — Forge 集成](CoreLib-Action-System) 文档。

## 完整示例

以下是一个真实可用的配方文件（`flame_sword.yml`）：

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
  max_count: 3

quality:
  enabled: true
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
  failure:
    - '@if="%forge_error_key% == forge.error.action_failed" sendmessage text="<red>锻造前置操作失败: %forge_failure_reason%</red>"'
```

## 配方匹配机制

当玩家在锻造界面放入材料后，系统会自动寻找匹配的配方：

1. 收集玩家放入的所有物品
2. 遍历所有已加载的配方
3. 对每个配方检查：
   - 蓝图要求是否满足
   - 必需材料是否齐全且数量足够
   - 条件表达式是否全部通过
4. 收集所有完全匹配的配方
5. 如果有多个匹配，按优先级选择最佳匹配

## 常见问题

**Q: 如何让某个配方只能被特定职业使用？**

A: 使用 `conditions` 字段配合 PlaceholderAPI 的职业变量：
```yaml
conditions:
  - '%player_job% == "战士"'
```

**Q: 可以让同一个材料在不同配方中数量不同吗？**

A: 可以，每个配方的 `required_materials` 是独立配置的。

**Q: 配方修改后需要重载吗？**

A: 是的，使用 `/emakiforge reload` 重载配置。
