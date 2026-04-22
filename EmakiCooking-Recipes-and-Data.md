# EmakiCooking 配方与数据目录

本页只讨论当前源码真实使用的配方目录、最小字段、状态文件结构和几个容易写错的地方。重点不是给你一套“策划模板”，而是告诉你新版运行时到底从哪里读、至少要求什么字段、状态会往哪里写。

## 当前资源目录结构

```text
plugins/EmakiCooking/
├── config.yml
├── gui/
│   └── steamer.yml
├── lang/
│   └── zh_CN.yml
├── recipes/
│   ├── chopping_board/
│   │   └── cut_carrot.yml
│   ├── grinder/
│   │   └── bone_meal.yml
│   ├── steamer/
│   │   └── steamed_cod.yml
│   └── wok/
│       └── simple_stew.yml
├── data/
│   └── stations/
├── old/
└── backup/
```

> [!IMPORTANT]
> 当前包内已经附带四份默认示例配方，只要 `config.yml` 中 `release_default_data: true`，首启或重载时就会把它们同步到服务器的 `recipes/` 目录。

当前 bundled 默认配方为：

- `recipes/chopping_board/cut_carrot.yml`
- `recipes/wok/simple_stew.yml`
- `recipes/grinder/bone_meal.yml`
- `recipes/steamer/steamed_cod.yml`

## 来源写法先统一

当前 Cooking 的配置注释已经明确给出推荐来源格式：

- `minecraft-carrot`
- `mc-carrot`
- `v-carrot`
- `carrot`

文档下面的示例统一使用和默认资源一致的 `minecraft-...` 形式。

## 四类配方当前最小必填字段

| 工位 | 目录 | 当前加载器要求的最小字段 |
| ---- | ---- | ---- |
| 砧板 | `recipes/chopping_board/` | `schema_version`、`id`、`display_name`、`input.source`、`cuts_required` |
| 炒锅 | `recipes/wok/` | `schema_version`、`id`、`display_name`、`ingredients`、`heat_level`、`stir_total.min`、`stir_total.max`、`fault_tolerance` |
| 研磨机 | `recipes/grinder/` | `schema_version`、`id`、`display_name`、`input.source`、`grind_time_seconds` |
| 蒸锅 | `recipes/steamer/` | `schema_version`、`id`、`display_name`、`input.source`、`required_steam` |

> [!NOTE]
> 当前 bundled 默认配方额外携带 `recipe_version`，用于默认配方文件的版本化同步；自定义手写配方不依赖这个字段也能被加载。

## 砧板配方最小示例

```yaml
schema_version: "2.0.0"
id: "cut_carrot"
display_name: "切制胡萝卜"
input:
  source: "minecraft-carrot"
cuts_required: 3
tool_damage: 1
permission: "emakicooking.recipe.cut_carrot"
result:
  outputs:
    - source: "minecraft-golden_carrot"
      amount: 1
  actions:
    - 'sendmessage text="<green>砧板处理完成。</green>"'
damage_override:
  chance: 5
  value: 1
structured_presentation: {}
```

### 这里最关键的字段

- `input.source`
  当前砧板按输入物来源找配方。
- `cuts_required`
  需要多少次有效切割才能完成。
- `tool_damage`
  每次切割时对刀具施加的耐久损耗。
- `damage_override`
  仅覆盖本配方的切手概率和伤害值；不写时回退到 `config.yml`。

## 炒锅配方最小示例

```yaml
schema_version: "2.0.0"
id: "simple_stew"
display_name: "简易炖菜"
ingredients:
  - source: "minecraft-carrot"
    amount: 1
    stir_rule: "1-3"
  - source: "minecraft-cooked_chicken"
    amount: 1
    stir_rule: "2-3"
heat_level: 1
stir_total:
  min: 2
  max: 5
fault_tolerance: 0
permission: "emakicooking.recipe.simple_stew"
result:
  success:
    source: "minecraft-rabbit_stew"
    amount: 1
    actions:
      - 'sendmessage text="<green>成功出锅。</green>"'
  undercooked:
    source: "minecraft-mushroom_stew"
    amount: 1
  overcooked:
    source: "minecraft-dried_kelp"
    amount: 1
  invalid:
    source: "minecraft-stone"
    amount: 1
structured_presentation: {}
```

### 这里最关键的字段

- `ingredients`
  当前是有序列表，炒锅按顺序和数量匹配，不是无序材料池。
- `ingredients[].stir_rule`
  用于比较每种食材实际翻炒次数，可写单值或区间，例如 `2`、`1-3`。
- `heat_level`
  对应 `config.yml -> stations.wok.heat_levels` 解析出的火候等级。
- `fault_tolerance`
  允许多少个食材翻炒规则不完全命中时仍判成功。

### 炒锅结果节点的结构要点

当前 `result.success`、`result.undercooked`、`result.overcooked`、`result.invalid` 支持两种常见写法：

1. 单个输出对象
   例如 `source`、`amount`、`actions`
2. `outputs` + `actions`
   适合多掉落或复杂动作链

## 研磨机配方最小示例

```yaml
schema_version: "2.0.0"
id: "bone_meal"
display_name: "骨粉研磨"
input:
  source: "minecraft-bone"
grind_time_seconds: 6
permission: "emakicooking.recipe.bone_meal"
result:
  outputs:
    - source: "minecraft-bone_meal"
      amount: 3
  actions:
    - 'sendmessage text="<gray>研磨结束。</gray>"'
structured_presentation: {}
```

### 这里最关键的字段

- `grind_time_seconds`
  决定后台计时多久后完成，不是立即出料。
- `result.outputs`
  研磨机完成时统一走奖励分发服务发放。

## 蒸锅配方最小示例

```yaml
schema_version: "2.0.0"
id: "steamed_cod"
display_name: "清蒸鳕鱼"
input:
  source: "minecraft-cod"
required_steam: 40
permission: "emakicooking.recipe.steamed_cod"
result:
  output:
    source: "minecraft-cooked_cod"
    amount: 1
    actions:
      - 'sendmessage text="<aqua>蒸制完成。</aqua>"'
structured_presentation: {}
```

### 这里最关键的字段

- `required_steam`
  当前蒸锅按蒸汽进度推进，不按“秒数”直接写死。
- `result.output`
  蒸锅当前读取的是单个 `output` 节点，而不是顶层 `outputs` 列表。

## 输出条目的通用字段

当前新版配方与旧版导入都支持把奖励输出整理成以下字段：

| 字段 | 说明 |
| ---- | ---- |
| `source` | 结果物来源 |
| `amount` | 固定数量 |
| `amount_range.min/max` | 区间数量 |
| `chance` | 掉落概率，`1-99` 时有效 |

如果你只需要最简单的一份固定结果，通常写：

```yaml
result:
  outputs:
    - source: "minecraft-bread"
      amount: 1
```

## `structured_presentation` 当前怎么理解

旧版导入当前会给四类配方都写一个空的：

```yaml
structured_presentation: {}
```

但就当前源码来说，Cooking 运行时并没有直接消费这个节点。你可以把它理解为：

- 当前兼容性保留位
- 未来可扩展的元数据区
- 不是当前配方生效的关键字段

## 状态文件路径与命名规则

当前工位状态文件按世界与坐标存放：

```text
plugins/EmakiCooking/data/stations/<world>/<x>_<y>_<z>.yml
```

例如：

```text
plugins/EmakiCooking/data/stations/world/100_64_-20.yml
```

## 状态文件的公共根字段

四类工位都会带这些根级信息：

```yaml
station_type: "wok"
world: "world"
x: 100
y: 64
z: -20
```

## 砧板状态示例

```yaml
station_type: "chopping_board"
world: "world"
x: 100
y: 64
z: -20
input_item:
  source: "minecraft-carrot"
chopping_board:
  cut_count: 2
timestamps:
  last_interaction_ms: 1710000000000
```

## 炒锅状态示例

```yaml
station_type: "wok"
world: "world"
x: 100
y: 64
z: -20
wok:
  total_stir_count: 4
  ingredients:
    - source: "minecraft-carrot"
      amount: 1
      stir_times: 2
    - source: "minecraft-cooked_chicken"
      amount: 1
      stir_times: 2
timestamps:
  last_stir_time_ms: 1710000000000
  stir_fried_time_ms: 1710000005000
```

## 研磨机状态示例

```yaml
station_type: "grinder"
world: "world"
x: 100
y: 64
z: -20
input_item:
  source: "minecraft-bone"
grinder:
  start_time_ms: 1710000000000
  player_name: "JiuWu"
```

## 蒸锅状态示例

```yaml
station_type: "steamer"
world: "world"
x: 100
y: 64
z: -20
steamer:
  burning_until_ms: 1710000060000
  moisture: 80
  steam: 20
  player_name: "JiuWu"
gui_slots:
  - index: 0
    source: "minecraft-cod"
slot_progress:
  - index: 0
    progress: 15
```

## 当前最容易写错的地方

1. 把配方文件放错目录，例如把蒸锅配方写进了 `recipes/wok/`。
2. `input.source` 或 `ingredients[].source` 不是 CoreLib 可识别来源。
3. 炒锅把食材写成无序逻辑，但当前实现按顺序匹配。
4. 蒸锅误把结果写成 `result.outputs`，而当前读取的是 `result.output`。
5. 改完配方后忘记执行 `/ecooking reload`。

## 相关页面

- [EmakiCooking-Stations-and-Workflow](./EmakiCooking-Stations-and-Workflow.md)
- [EmakiCooking-Commands-and-Permissions](./EmakiCooking-Commands-and-Permissions.md)
- [EmakiCooking-Legacy-Import](./EmakiCooking-Legacy-Import.md)
