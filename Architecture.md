# 架构总览

本页从仓库结构、模块边界、运行时依赖、GUI 驱动方式、物品分层装配和可选桥接六个角度，说明 Emaki 系列当前主线版本的整体架构。它不是单纯的“概念图”，而是为了帮助你判断某个配置应该写在哪、某个问题应该查哪个模块、某个展示为什么能回滚。

## 仓库模块树

```text
Project/
├── pom.xml
├── EmakiCoreLib/
│   ├── src/main/java/emaki/jiuwu/craft/corelib/
│   └── src/main/resources/
├── EmakiAttribute/
│   ├── src/main/java/emaki/jiuwu/craft/attribute/
│   └── src/main/resources/
├── EmakiForge/
│   ├── src/main/java/emaki/jiuwu/craft/forge/
│   └── src/main/resources/
├── EmakiStrengthen/
│   ├── src/main/java/emaki/jiuwu/craft/strengthen/
│   └── src/main/resources/
├── EmakiGem/
│   ├── src/main/java/emaki/jiuwu/craft/gem/
│   └── src/main/resources/
├── EmakiCooking/
│   ├── src/main/java/emaki/jiuwu/craft/cooking/
│   └── src/main/resources/
└── EmakiSkills/
    ├── src/main/java/emaki/jiuwu/craft/skills/
    └── src/main/resources/
```

> [!NOTE]
> 根 `pom.xml` 默认 `modules` 只聚合 `EmakiCoreLib`、`EmakiAttribute`、`EmakiForge`、`EmakiStrengthen`、`EmakiCooking`；`EmakiGem` 与 `EmakiSkills` 通过 `private-modules` profile 额外纳入构建。

## 模块职责划分

| 模块 | 主要源码包 | 主要资源目录 | 当前职责边界 |
| ---- | ---- | ---- | ---- |
| `EmakiCoreLib` | `corelib.action`、`corelib.gui`、`corelib.item`、`corelib.assembly` | `config.yml`、`lang/` | 提供通用动作链、GUI 框架、物品源识别、物品装配、占位符、经济与异步基础设施 |
| `EmakiAttribute` | `attribute.service`、`attribute.damage`、`attribute.placeholder` | `attributes/`、`damage_types/`、`profiles/` | 提供战斗属性、伤害引擎、条件与外部战斗集成 |
| `EmakiForge` | `forge.service`、`forge.model`、`forge.gui` | `recipes/`、`gui/`、`config.yml` | 处理锻造配方、蓝图、材料容量、品质和结果生成 |
| `EmakiStrengthen` | `strengthen.service`、`strengthen.model`、`strengthen.gui` | `recipes/`、`gui/`、`config.yml` | 处理强化配方、成功率、锻印、保护材料、强化层构建 |
| `EmakiGem` | `gem.service`、`gem.model`、`gem.gui` | `gems/`、`items/`、`gui/`、`config.yml` | 处理宝石定义、装备插槽、镶嵌、取出、开孔、升级和宝石层构建 |
| `EmakiCooking` | `cooking.service`、`cooking.loader`、`cooking.model` | `recipes/`、`data/stations/`、`gui/`、`config.yml` | 处理四工位烹饪、工位状态持久化、蒸锅 GUI 与旧版导入 |
| `EmakiSkills` | `skills.service`、`skills.loader`、`skills.gui`、`skills.trigger` | `skills/`、`resources/`、`gui/`、`data/`、`config.yml` | 处理主动技能定义、解锁池、技能槽、触发器、施法模式与 Mythic / EA 桥接 |

## 运行时依赖关系

```mermaid
graph TD
    core["EmakiCoreLib"]
    attr["EmakiAttribute"]
    forge["EmakiForge"]
    strengthen["EmakiStrengthen"]
    gem["EmakiGem"]
    cooking["EmakiCooking"]
    skills["EmakiSkills"]
    mythic["MythicMobs"]
    craftengine["CraftEngine"]

    forge --> core
    strengthen --> core
    gem --> core
    attr --> core
    cooking --> core
    skills --> core

    forge -.->|"ReflectivePdcAttributeGateway"| attr
    strengthen -.->|"ReflectivePdcAttributeGateway"| attr
    gem -.->|"ReflectivePdcAttributeGateway"| attr
    skills -.->|"EmakiAttributeBridge 服务接口"| attr
    skills -.->|"BukkitAPIHelper"| mythic
    cooking -.->|"自定义方块来源 / 事件"| craftengine
```

### 这张图对排错意味着什么

- 某个业务模块启动失败，先看 `EmakiCoreLib` 是否已正常启用。
- Forge / Strengthen / Gem 即使没装 `EmakiAttribute` 也能运行，只是不会做 PDC 战斗属性读写。
- Skills 即使没装 `EmakiAttribute` 和 `MythicMobs` 也能启动，但数值门槛和实际施法都不再完整。
- Cooking 即使没装 `CraftEngine` 也能运行，只是不会处理 CraftEngine 自定义方块来源与对应事件。

## 根 POM 提供的统一基线

当前聚合工程根 `pom.xml` 明确了以下技术基线：

| 项目 | 当前值 |
| ---- | ---- |
| Java Release | `21` |
| Spigot API | `1.21.11-R0.1-SNAPSHOT` |
| Adventure | `4.26.1` |
| Adventure Platform Bukkit | `4.4.1` |
| Exp4j | `0.4.8` |

## 七个模块的数据目录

```mermaid
graph TD
    root["plugins/"]
    core["EmakiCoreLib/"]
    attr["EmakiAttribute/"]
    forge["EmakiForge/"]
    strengthen["EmakiStrengthen/"]
    gem["EmakiGem/"]
    cooking["EmakiCooking/"]
    skills["EmakiSkills/"]

    root --> core
    root --> attr
    root --> forge
    root --> strengthen
    root --> gem
    root --> cooking
    root --> skills

    core --> core_conf["config.yml / lang/"]
    attr --> attr_conf["config.yml / attributes/ / damage_types/ / conditions/ / profiles/"]
    forge --> forge_conf["config.yml / recipes/ / gui/ / lang/"]
    strengthen --> str_conf["config.yml / recipes/ / gui/ / lang/"]
    gem --> gem_conf["config.yml / gems/ / items/ / gui/ / lang/"]
    cooking --> cooking_conf["config.yml / recipes/ / data/stations/ / gui/ / lang/ / old/ / backup/"]
    skills --> skills_conf["config.yml / skills/ / resources/ / gui/ / lang/ / data/"]
```

## 整套系统共享的三条核心主线

### 1. YAML 驱动主线

当前业务模块都采用“资源文件 + 加载器 + 服务层”的模式：

- Forge 从 `recipes/` 与 `gui/` 读取配方和模板
- Strengthen 从 `recipes/` 与 `gui/` 读取强化配方和模板
- Gem 从 `gems/`、`items/`、`gui/` 读取宝石、装备和 GUI 模板
- Cooking 从 `recipes/`、`config.yml`、`gui/steamer.yml` 与 `data/stations/` 读取配方、工位配置、蒸锅资源和工位持久化状态
- Skills 从 `skills/`、`resources/`、`gui/`、`config.yml` 与 `data/` 读取主动技能、资源格式、GUI、触发器与玩家档案

对服主来说，这意味着大部分玩法变化优先通过 YAML 调整，而不是改 Java 代码。

### 2. GUI / 世界交互双主线

当前业务模块并不走同一套玩家入口：

- Forge / Strengthen / Gem 主要通过 GUI 驱动
- Cooking 主要通过世界工位驱动，蒸锅补充 GUI
- Skills 通过 GUI 做装配与绑定，再通过事件触发施法

```mermaid
flowchart LR
    config["配置 / 资源"] --> session["GUI Session 或 世界交互入口"]
    session --> service["业务服务执行"]
    service --> result["物品装配 / 状态持久化 / 技能触发"]
```

### 3. 分层装配主线

所有允许回滚或叠加的展示系统，本质都围绕 `EmakiItemAssemblyService` 展开：

```mermaid
flowchart TD
    base["基础物品源<br/>baseSource / existingItem"] --> merge["合并层快照"]
    layers["forge / strengthen / gem / attribute"] --> merge
    remove["removedNamespaceIds"] --> merge
    merge --> render["聚合 stats + structured_presentation"]
    render --> item["生成最终 ItemStack"]
    item --> pdc["写入 assembly 数据与层快照"]
```

这条主线主要影响：

- Forge
- Strengthen
- Gem
- Attribute

而 Cooking 与 Skills 则更多属于“世界状态流”与“事件触发流”，不直接依赖这套物品层装配主线完成核心玩法。

## 物品装配在整套仓库中的位置

当前各模块与装配器的关系可以这样理解：

| 模块 | 产出什么 | 交给谁渲染 | 是否适合回滚 |
| ---- | ---- | ---- | ---- |
| Forge | 材料统计、品质展示、结果展示、审计信息 | `EmakiItemAssemblyService` | 是 |
| Strengthen | 星级统计、锻印、强化展示、审计信息 | `EmakiItemAssemblyService` | 是 |
| Gem | 宝石实例、插槽展示、宝石展示、审计信息 | `EmakiItemAssemblyService` | 是 |
| Skills | 技能槽与触发器状态 | 玩家档案 / GUI / ActionBar | 不走物品装配主线 |
| Cooking | 工位状态与中间产物 | 世界工位 / 状态存储 | 不走物品装配主线 |

## Skills 当前的桥接边界

### EmakiAttribute

当前 `EmakiSkills` 通过 `EmakiCoreLib` 中公开的 `EmakiAttributeBridge` 接口与 EA 协作，再从 `Bukkit ServicesManager` 取到 EA 提供的实现。

这意味着：

- Skills 不再依赖 EA 内部实现类名
- 软依赖边界更稳定
- EA 没注册服务时，Skills 能明确降级

### MythicMobs

当前 `MythicBridge` 仍然直接依赖 MythicBukkit API：

- `MythicBukkit.inst().getAPIHelper()`
- `getSkillManager().getSkill(...)`

所以 Mythic 侧目前更像“直接软依赖 API 包装层”，不是服务接口式抽象。

## 按问题定位模块

| 你遇到的问题 | 优先检查页面 |
| ---- | ---- |
| 名称 / Lore 叠加错乱、回滚后残留 | [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md) |
| 锻造无法确认、容量超限、品质异常 | [EmakiForge-Workflow](./EmakiForge-Workflow.md)、[EmakiForge-Quality-System](./EmakiForge-Quality-System.md) |
| 强化预览缺材料、锻印不对、掉星逻辑 | [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)、[EmakiStrengthen-Strengthening-System](./EmakiStrengthen-Strengthening-System.md) |
| 宝石无法镶嵌 / 开孔 / 升级 | [EmakiGem-Gem-System](./EmakiGem-Gem-System.md)、[EmakiGem-Opener-System](./EmakiGem-Opener-System.md)、[EmakiGem-Upgrade-System](./EmakiGem-Upgrade-System.md) |
| 工位不触发、料理配方不命中、旧版导入异常 | [EmakiCooking-Stations-and-Workflow](./EmakiCooking-Stations-and-Workflow.md)、[EmakiCooking-Recipes-and-Data](./EmakiCooking-Recipes-and-Data.md)、[EmakiCooking-Legacy-Import](./EmakiCooking-Legacy-Import.md) |
| 技能槽能配但技能放不出来、触发器异常、本地法力不工作 | [EmakiSkills-Skill-System](./EmakiSkills-Skill-System.md)、[EmakiSkills-GUI-and-Triggers](./EmakiSkills-GUI-and-Triggers.md)、[EmakiSkills-Resources-and-Costs](./EmakiSkills-Resources-and-Costs.md) |
| 命令权限或管理员运维入口 | 各模块 `Commands-and-Permissions` 页面 |

## 推荐阅读顺序

1. [Home](./Home.md)
2. [Getting-Started](./Getting-Started.md)
3. [EmakiCoreLib](./EmakiCoreLib.md)
4. 你要使用的业务模块首页
5. 对应模块的配方 / 工作流 / GUI 页面
