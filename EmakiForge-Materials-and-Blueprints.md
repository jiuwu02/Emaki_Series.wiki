# EmakiForge 材料与蓝图

材料和蓝图是锻造系统最核心的两个输入资源：

- 材料决定会带来什么属性、名字变化、Lore 变化和特殊修正
- 蓝图决定玩家有没有资格进入某类配方，并提供可用容量

---

## 快速跳转

- [EmakiForge Recipes](./EmakiForge-Recipes.md)
- [EmakiForge Quality System](./EmakiForge-Quality-System.md)
- [EmakiForge Workflow](./EmakiForge-Workflow.md)
- [CoreLib Item Assembly](./EmakiCoreLib-Item-Assembly.md)
- [CoreLib Item Assembly - 名称与 Lore 操作](./EmakiCoreLib-Item-Assembly.md#名称与-lore-操作)

---

## 材料

材料用于匹配玩家放入的物品，并为成品附加效果。

### 完整字段说明

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | String | ✅ | — | 唯一标识符 |
| `display_name` | String | ❌ | 同 `id` | 显示名称，支持 MiniMessage |
| `description` | List\<String\> | ❌ | `[]` | 描述文本 |
| `item` | ItemSource | ✅ | — | 匹配的物品来源 |
| `capacity_cost` | int / expression | ❌ | `0` | 占用的锻造容量 |
| `priority` | int / expression | ❌ | `0` | 匹配优先级，越高越优先 |
| `effects` | List | ❌ | `[]` | 材料效果列表 |

### 支持的材料效果

#### 1. `stat_contribution`

为成品贡献属性值。

```yaml
- type: "stat_contribution"
  stats:
    fire_damage:
      type: "constant"
      value: 10
    critical_chance:
      type: "constant"
      value: 5
```

`value` 支持表达式，例如：

- `10`
- `range(5,15)`

#### 2. `name_modify`

修改成品名称。支持的 `action` 与 CoreLib 装配系统一致，常见写法如下：

```yaml
- type: "name_modify"
  action: "append_suffix"
  value: "<red> [烈焰]</red>"
```

常用动作：

- `append_suffix`
- `prepend_prefix`
- `replace`
- `regex_replace`

更完整的名称规则请看 [CoreLib Item Assembly - 名称与 Lore 操作](./EmakiCoreLib-Item-Assembly.md#名称与-lore-操作)。

#### 3. `lore_action`

修改成品 Lore。

```yaml
- type: "lore_action"
  action:
    - action: "insert_below"
      target_pattern: "锻造属性:"
      content:
        - "<red>火焰伤害: +{fire_damage}</red>"
        - "<yellow>暴击率: +{critical_chance}%</yellow>"
```

Lore 行里可以直接写 `{stat_id}` 占位符，装配时会替换为最终数值。

更完整的 Lore 操作请看 [CoreLib Item Assembly - 名称与 Lore 操作](./EmakiCoreLib-Item-Assembly.md#名称与-lore-操作)。

#### 4. `quality_modify`

直接影响成品品质。

```yaml
- type: "quality_modify"
  mode: "force"
  tier: "完美"
```

| `mode` | 含义 |
| --- | --- |
| `force` | 直接强制为指定品质 |
| `minimum` | 至少达到指定品质 |

#### 5. `forge_capacity_bonus`

增加锻造容量，而不是占用容量。

```yaml
- type: "forge_capacity_bonus"
  amount: 20
```

这类材料适合做“容量核心”“扩容模块”之类的特殊资源。

---

## 材料文件结构

所有材料定义都放在 `materials/` 目录中。一个典型材料文件如下：

```yaml
id: "material_id"
display_name: "<gold>显示名</gold>"
description:
  - "<gray>描述行 1</gray>"
  - "<gray>描述行 2</gray>"

item: "MATERIAL_NAME"

capacity_cost:
  type: "constant"
  value: 10

priority:
  type: "constant"
  value: 20

effects:
  - type: "..."
```

---

## 材料示例

### 火焰水晶

```yaml
id: "flame_crystal"
display_name: "<gold>烈焰晶石</gold>"
description:
  - "<red>蕴含火焰之力的晶石</red>"
  - "<gray>可为武器附加火焰属性</gray>"

item: "blaze_powder"

capacity_cost:
  type: "constant"
  value: 10

priority:
  type: "constant"
  value: 20

effects:
  - type: "stat_contribution"
    stats:
      fire_damage:
        type: "constant"
        value: 10
      critical_chance:
        type: "constant"
        value: 5

  - type: "name_modify"
    action: "append_suffix"
    value: "<red> [烈焰]</red>"

  - type: "lore_action"
    action:
      - action: "insert_below"
        target_pattern: "锻造属性:"
        content:
          - "<red>火焰伤害: +{fire_damage}</red>"
          - "<yellow>暴击率: +{critical_chance}%</yellow>"
```

这个材料放进去后，通常会产生四种结果：

- 占用 10 点容量
- 贡献火焰伤害与暴击率
- 在名称上追加火焰后缀
- 在 Lore 的属性区插入对应说明

### 锻造容量核心

```yaml
id: "forge_capacity_core"
display_name: "<aqua>锻造容量核心</aqua>"
description:
  - "<aqua>蕴含空间折叠技术的神秘装置</aqua>"
  - "<yellow>可大幅增加锻造容量上限</yellow>"

item: "ender_eye"

capacity_cost:
  type: "constant"
  value: 0

priority:
  type: "constant"
  value: 50

effects:
  - type: "forge_capacity_bonus"
    amount: 25
```

这个材料的核心价值是扩容，不是加伤害。

---

## 蓝图

蓝图是某类配方的准入凭证。它通常解决两个问题：

- 玩家有没有资格做这类装备
- 这张蓝图能提供多少锻造容量

### 完整字段说明

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | String | ✅ | — | 唯一标识 |
| `display_name` | String | ❌ | 同 `id` | 显示名称 |
| `description` | List\<String\> | ❌ | `[]` | 描述文本 |
| `item` | ItemSource | ✅ | — | 对应的游戏内物品 |
| `tags` | List\<String\> | ❌ | `[]` | 标签列表，自动小写 |
| `forge_capacity` | int | ❌ | `0` | 提供的锻造容量 |

### 蓝图文件结构

所有蓝图定义都放在 `blueprints/` 目录中：

```yaml
id: "blueprint_id"
display_name: "<purple>蓝图名称</purple>"
description:
  - "<gray>描述行</gray>"

item: "MATERIAL_NAME"

forge_capacity: 40

tags:
  - "tag1"
  - "tag2"
```

---

## 蓝图示例

### 通用蓝图

```yaml
id: "universal_blueprint"
display_name: "<light_purple>通用锻造图纸</light_purple>"
description:
  - "<gray>可用于任何配方的通用图纸</gray>"
  - "<yellow>稀有物品</yellow>"

item: "writable_book"

forge_capacity: 40

tags:
  - "universal"
```

适合给：

- 通用低中阶配方
- 活动奖励图纸
- 新手阶段的过渡锻造入口

### 武器剑类蓝图

```yaml
id: "weapon_sword"
display_name: "<gold>武器·剑类图纸</gold>"
description:
  - "<gray>用于剑类武器的专用图纸</gray>"

item: "iron_sword"

forge_capacity: 30

tags:
  - "weapon"
  - "sword"
  - "melee"
```

这类蓝图适合用标签给配方分组，例如：

- 所有 `weapon` 配方可用
- 只有 `sword` 配方可用
- 同时要求 `melee` 标签

---

## 使用建议

- 让材料负责“做出差异”，让蓝图负责“控制入口”。
- 名称和 Lore 效果尽量复用 CoreLib 的统一操作，不要在不同模块里各写一套语义。
- 扩容材料、保底材料、品质材料最好分工明确，避免一个材料同时承担过多职责。
- 玩家看的文档优先讲配置效果和结果，不要把内部实现写进功能页。
