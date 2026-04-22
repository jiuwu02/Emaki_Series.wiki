# 快速开始

本页不是一句话式的安装摘要，而是面向服主、整合包维护者和配置维护者的落地指南。内容只以当前仓库源码、`plugin.yml` 和默认资源文件为依据，帮助你在第一次部署 Emaki 系列时少走弯路。

## 当前版本与环境基线

| 项目 | 当前基线 | 说明 |
| ---- | ---- | ---- |
| Java | `21` | 聚合工程使用 `maven.compiler.release=21` |
| 服务端 API | `1.21.11-R0.1-SNAPSHOT` | 根 `pom.xml` 的 `spigot.api.version` |
| Adventure | `4.26.1` | 文本渲染与组件处理 |
| 构建方式 | Maven 多模块 | 根 `pom.xml` 默认聚合 5 个模块，`private-modules` 额外引入 2 个模块 |
| 工作区模块 | `EmakiCoreLib`、`EmakiAttribute`、`EmakiForge`、`EmakiStrengthen`、`EmakiGem`、`EmakiCooking`、`EmakiSkills` | 当前工作区实际源码列表 |

## 先决定你要装哪一套

| 目标 | 至少需要的模块 | 推荐补充 |
| ---- | ---- | ---- |
| 只想要基础设施，给其他 Emaki 模块做前置 | `EmakiCoreLib` | 无 |
| 需要 RPG 属性、伤害和资源体系 | `EmakiCoreLib` + `EmakiAttribute` | `PlaceholderAPI`、`MythicMobs`、`MMOItems` |
| 需要锻造、品质和蓝图体系 | `EmakiCoreLib` + `EmakiForge` | `EmakiAttribute` |
| 需要强化、星级和锻印体系 | `EmakiCoreLib` + `EmakiStrengthen` | `EmakiAttribute`、`EmakiForge` |
| 需要宝石镶嵌、开孔、取出和升级 | `EmakiCoreLib` + `EmakiGem` | `EmakiAttribute` |
| 需要四工位烹饪与旧版料理迁移 | `EmakiCoreLib` + `EmakiCooking` | `CraftEngine` |
| 需要主动技能槽位与触发施法 | `EmakiCoreLib` + `EmakiSkills` | `MythicMobs`、`EmakiAttribute` |
| 需要完整主线环境 | 全部 7 个模块 | `PlaceholderAPI`、`MythicMobs`、`MMOItems`、`CraftEngine` 等生态插件 |

## 依赖关系与推荐安装顺序

```mermaid
graph TD
    core["EmakiCoreLib<br/>基础设施层 / 唯一核心前置"]
    attr["EmakiAttribute<br/>属性与伤害"]
    forge["EmakiForge<br/>锻造"]
    strengthen["EmakiStrengthen<br/>强化"]
    gem["EmakiGem<br/>宝石"]
    cooking["EmakiCooking<br/>烹饪"]
    skills["EmakiSkills<br/>主动技能"]
    mythic["MythicMobs<br/>可选生态"]

    core --> attr
    core --> forge
    core --> strengthen
    core --> gem
    core --> cooking
    core --> skills

    forge -.->|"软接入属性网关"| attr
    strengthen -.->|"软接入属性网关"| attr
    gem -.->|"软接入属性网关"| attr
    skills -.->|"EA 资源 / 属性门槛"| attr
    skills -.->|"实际技能释放"| mythic
```

### 当前源码层面的关键结论

1. `EmakiAttribute`、`EmakiForge`、`EmakiStrengthen`、`EmakiGem`、`EmakiCooking`、`EmakiSkills` 都声明了 `depend: [EmakiCoreLib]`，所以 `EmakiCoreLib` 必须先安装、先启动成功。
2. `EmakiForge`、`EmakiStrengthen`、`EmakiGem` 当前都不是对 `EmakiAttribute` 的硬依赖，它们通过软接入或分层装配来与属性系统协作。
3. `EmakiCooking` 当前对 `CraftEngine` 只是软依赖；没有它也能跑原版方块工位，但无法接入 CraftEngine 自定义方块事件。
4. `EmakiSkills` 没装 `MythicMobs` 也能启用，但技能真正释放会失败；这点和“能不能打开 GUI”不是一回事。

## 建议的四种部署拓扑

### 方案一：最小化核心环境

适合你只想先验证插件能否启动、配置文件能否生成。

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
└── 任选一个业务模块
```

### 方案二：装备成长线

适合你先把锻造、强化、宝石、烹饪链路跑通，再决定是否接入战斗属性与主动技能。

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
├── EmakiForge-3.2.0.jar
├── EmakiStrengthen-3.2.0.jar
├── EmakiGem-1.1.0.jar
└── EmakiCooking-2.0.0.jar
```

### 方案三：战斗与主动技能线

适合你优先做职业、技能或战斗玩法验证。

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
├── EmakiAttribute-3.2.0.jar
├── EmakiSkills-1.0.0.jar
└── MythicMobs-*.jar
```

### 方案四：完整主线环境

适合你要直接接入完整 RPG 战斗、装备成长和主动技能。

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
├── EmakiAttribute-3.2.0.jar
├── EmakiForge-3.2.0.jar
├── EmakiStrengthen-3.2.0.jar
├── EmakiGem-1.1.0.jar
├── EmakiCooking-2.0.0.jar
├── EmakiSkills-1.0.0.jar
└── MythicMobs-*.jar
```

## 第一次部署的标准步骤

### 第 1 步：确认运行环境

至少确认三件事：

1. 服务端实际运行的是 Java 21。
2. 服务端核心是 Spigot 或兼容 `1.21.11-R0.1-SNAPSHOT` 的分支。
3. 你准备安装的模块 JAR 版本彼此匹配，至少要和当前文档版本线一致。

### 第 2 步：把 JAR 放入 `plugins/`

建议一次性把你要启用的模块都放进去，不要分散多次试错。这样第一次启动时能更快暴露依赖顺序、资源释放和软依赖接入问题。

### 第 3 步：首次启动后核对默认文件

以下目录树是按当前源码中的 `src/main/resources` 整理的默认释放内容。

#### EmakiCoreLib

```text
plugins/EmakiCoreLib/
├── config.yml
└── lang/
    └── zh_CN.yml
```

#### EmakiAttribute

```text
plugins/EmakiAttribute/
├── config.yml
├── attribute_balance.yml
├── attributes/
├── conditions/
├── damage_types/
├── lang/
│   └── zh_CN.yml
└── lore_formats/
```

#### EmakiForge

```text
plugins/EmakiForge/
├── config.yml
├── gui/
│   ├── editor_gui.yml
│   ├── forge_gui.yml
│   └── recipe_book.yml
├── lang/
│   └── zh_CN.yml
└── recipes/
    └── flame_sword.yml
```

#### EmakiStrengthen

```text
plugins/EmakiStrengthen/
├── config.yml
├── gui/
│   └── strengthen_gui.yml
├── lang/
│   └── zh_CN.yml
└── recipes/
    ├── armor_guard.yml
    ├── generic_visual.yml
    ├── offhand_focus.yml
    ├── weapon_physical.yml
    ├── weapon_projectile.yml
    └── weapon_spell.yml
```

#### EmakiGem

```text
plugins/EmakiGem/
├── config.yml
├── conditions/
│   └── gem.yml
├── gems/
│   ├── emerald_utility.yml
│   ├── ruby_attack.yml
│   └── sapphire_defense.yml
├── gui/
│   ├── gem/
│   │   └── default.yml
│   ├── open/
│   │   └── default.yml
│   └── upgrade/
│       └── default.yml
├── items/
│   ├── diamond_sword.yml
│   ├── executioner_greatsword.yml
│   └── iron_armor.yml
└── lang/
    └── zh_CN.yml
```

#### EmakiCooking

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

#### EmakiSkills

```text
plugins/EmakiSkills/
├── config.yml
├── gui/
│   ├── skills_gui.yml
│   └── trigger_select_gui.yml
├── lang/
│   └── zh_CN.yml
├── skills/
│   └── example_fireball.yml
├── resources/
│   └── example_mana.yml
└── data/
```

### 第 4 步：执行最小功能验证

建议至少做下面这些命令级检查。

#### CoreLib

CoreLib 没有给玩家直接使用的主命令，所以它的验证方式主要是：

1. 启动日志中没有异常。
2. 其他 Emaki 模块能正常启用。
3. GUI、动作、物品源、装配相关功能在上层模块中能正常工作。

#### Attribute

```text
/emakiattribute help
```

#### Forge

```text
/emakiforge help
/emakiforge forge
/emakiforge book
```

#### Strengthen

```text
/emakistrengthen help
/emakistrengthen open
```

#### Gem

```text
/emakigem help
/emakigem
/emakigem gui open
/emakigem gui upgrade
```

#### Cooking

```text
/ecooking help
/ecooking inspect hand
```

#### Skills

```text
/emakiskills help
/emakiskills gui
/emakiskills castmode toggle
```

如果你是管理员，还建议继续测试：

```text
/emakiskills reload
/emakiskills debug <你的名字>
/emakiskills inspect <你的名字>
```

## 首次启动后，建议先改什么

### 如果你先调 CoreLib

优先理解：

1. [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
2. [EmakiCoreLib-GUI-System](./EmakiCoreLib-GUI-System.md)
3. [EmakiCoreLib-Action-System](./EmakiCoreLib-Action-System.md)

### 如果你先调 Forge

优先检查：

1. `recipes/flame_sword.yml`
2. `gui/forge_gui.yml`
3. `config.yml -> quality`

### 如果你先调 Strengthen

优先检查：

1. `recipes/*.yml`
2. `gui/strengthen_gui.yml`
3. `config.yml -> success_rates`

### 如果你先调 Gem

优先检查：

1. `gems/*.yml`
2. `items/*.yml`
3. `gui/gem/default.yml`
4. `gui/open/default.yml`
5. `gui/upgrade/default.yml`

### 如果你先调 Cooking

优先检查：

1. `config.yml -> stations.*`
2. `recipes/chopping_board/`
3. `recipes/wok/`
4. `recipes/grinder/`
5. `recipes/steamer/`

### 如果你先调 Skills

优先检查：

1. `skills/*.yml`
2. `resources/*.yml`
3. `gui/skills_gui.yml`
4. `gui/trigger_select_gui.yml`
5. `config.yml -> triggers.*`

## 升级旧环境时要特别注意的三件事

### 1. 先以源码行为为准，不要信旧 Wiki

出现冲突时请优先以当前源码和本 Wiki 为准。

### 2. 展示回滚不要继续走“最终文本逆向删除”

Forge、Strengthen、Gem 现在更适合通过 CoreLib 的结构化展示与分层回退来做可逆展示，而不是对最终名称与 Lore 文本做硬删改。

### 3. 不是所有“看起来像有字段”的配置都已经连到运行时

当前比较典型的例子就是：

- `EmakiSkills -> cast_mode.entry_key`
- `EmakiSkills -> 本地资源 default_current / regen_*`

它们已经有配置结构，但当前运行时语义还没有全部落地。上线前一定要按实际代码链路验证，不要只看字段名猜行为。

## 下一步建议阅读

### 面向服主

1. [Home](./Home.md)
2. [Architecture](./Architecture.md)
3. 你要启用模块的安装页与核心系统页

### 面向策划与配置维护者

1. [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
2. [EmakiForge-Recipes](./EmakiForge-Recipes.md)
3. [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)
4. [EmakiGem-Gem-System](./EmakiGem-Gem-System.md)
5. [EmakiCooking-Recipes-and-Data](./EmakiCooking-Recipes-and-Data.md)
6. [EmakiSkills-Skill-System](./EmakiSkills-Skill-System.md)

### 面向二开开发者

1. [Architecture](./Architecture.md)
2. [EmakiCoreLib-API](./EmakiCoreLib-API.md)
3. 对应业务模块的 API 页或实现附录
