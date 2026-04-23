# Emaki 系列 Wiki

本套 Wiki 以当前工作区源码与默认资源文件为唯一依据，覆盖 `EmakiCoreLib`、`EmakiAttribute`、`EmakiForge`、`EmakiStrengthen`、`EmakiGem`、`EmakiCooking`、`EmakiSkills` 七个模块的当前实现。文档重点不是“概念介绍”，而是把服主、策划、配置维护者和二开开发者真正需要落地的内容写清楚，包括配置字段、GUI 槽位、命令入口、分层装配、软依赖退化和模块之间的协作关系。

> [!NOTE]
> 根 `pom.xml` 默认聚合 `EmakiCoreLib`、`EmakiAttribute`、`EmakiForge`、`EmakiStrengthen`、`EmakiCooking` 五个模块；`EmakiGem` 与 `EmakiSkills` 位于 `private-modules` profile 下。本 Wiki 仍然按工作区当前真实源码一并记录这七个模块。

## 当前版本基线

| 模块              | 当前版本 | 主职责                                            | 硬依赖         | 主要玩家入口                                               |
| ----------------- | -------- | ------------------------------------------------- | -------------- | ---------------------------------------------------------- |
| `EmakiCoreLib`    | `3.2.0`  | 动作、GUI、物品源、物品装配、结构化展示、分层回退 | 无             | 无直接玩家命令                                             |
| `EmakiAttribute`  | `3.2.0`  | 属性系统、伤害结算、条件、PDC 属性桥接            | `EmakiCoreLib` | `/emakiattribute`                                          |
| `EmakiForge`      | `3.2.0`  | 锻造、蓝图、容量、品质、结果装配                  | `EmakiCoreLib` | `/emakiforge forge`、`/emakiforge book`                    |
| `EmakiStrengthen` | `3.2.0`  | 强化、星级成长、锻印、保护材料、层重建            | `EmakiCoreLib` | `/emakistrengthen open`                                    |
| `EmakiGem`        | `1.1.0`  | 宝石镶嵌、取出、开孔、宝石升级、宝石层管理        | `EmakiCoreLib` | `/emakigem gui inlay`、`/emakigem gui open`、`/emakigem gui upgrade` |
| `EmakiCooking`    | `2.0.0`  | 四工位烹饪、工位状态持久化、旧版导入              | `EmakiCoreLib` | 世界工位交互、`/ecooking`                                  |
| `EmakiSkills`     | `1.0.0`  | 主动技能槽位、触发器、施法模式、Mythic / EA 桥接  | `EmakiCoreLib` | `/emakiskills gui`、`/emakiskills castmode`                |

## 运行时总览

```mermaid
graph TD
    subgraph runtime["运行时环境"]
        server["Spigot 1.21+"]
        adv["Adventure API 4.26.1"]
        java["Java 21"]
    end

    subgraph core["基础设施层"]
        corelib["EmakiCoreLib<br/>GUI / Action / Item Source / Assembly"]
    end

    subgraph modules["业务模块层"]
        attr["EmakiAttribute<br/>属性与伤害"]
        forge["EmakiForge<br/>锻造"]
        strengthen["EmakiStrengthen<br/>强化"]
        gem["EmakiGem<br/>宝石"]
        cooking["EmakiCooking<br/>烹饪"]
        skills["EmakiSkills<br/>主动技能"]
    end

    subgraph optional["可选生态"]
        mythic["MythicMobs"]
        craftengine["CraftEngine"]
    end

    attr --> corelib
    forge --> corelib
    strengthen --> corelib
    gem --> corelib
    cooking --> corelib
    skills --> corelib

    forge -.->|"软依赖属性网关"| attr
    strengthen -.->|"软依赖属性网关"| attr
    gem -.->|"软依赖属性网关"| attr
    skills -.->|"EA 资源 / 属性门槛"| attr
    skills -.->|"实际技能释放"| mythic
    cooking -.->|"自定义方块来源"| craftengine

    corelib --> server
    corelib --> adv
    server --> java
```

## 当前实现最重要的七个结论

### 1. 可回滚展示的主路径已经切到 `structured_presentation`

当前推荐把名称和 Lore 的可回滚展示写进结构化层，再交给 CoreLib 装配器统一渲染。也就是说：

- Forge 的品质前缀、材料 Lore、结果标题可以进入结构化展示
- Strengthen 的星级徽记、强化头部、属性行分区可以进入结构化展示
- Gem 的宝石徽记、插槽展示、升级后展示可以进入结构化展示
- 清理某一层时，靠的是移除该层快照后重建物品，而不是从最终文本里“猜哪一段该删”

详细说明见 [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)。

### 2. Forge 是否需要目标装备

当前版本已不再支持 `target_item` 配置节点，包含该节点的配方文件会在加载时被拒绝。

Forge 的结果基础来源当前只有一条路径：

- `result.output_item`

如果配方没有配置 `result.output_item`，Forge 才会进入运行期目标输入分支。需要注意的是，当前默认 `forge_gui.yml` 并没有单独声明 `target_item` 逻辑槽位。详细矩阵见 [EmakiForge-Recipes](./EmakiForge-Recipes.md)。

### 3. Strengthen 的材料结算以 GUI 中实际放入的材料为准

当前 Strengthen 不会再从玩家背包里自动补扣材料。`stars.<N>.materials` 中声明的材料，当前运行时会参与材料计划与校验；保护材料和锻印材料也属于这一套机制的一部分。详细说明见 [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)。

### 4. Gem 的开孔和升级都已经收敛为独立 GUI 流程

当前推荐玩家路径是：

- 镶嵌 / 取出：主宝石 GUI
- 开孔：`/emakigem gui open` 对应的独立开孔 GUI
- 升级：`/emakigem gui upgrade` 对应的独立升级 GUI

### 5. Cooking 走的是“世界工位 + 持久化状态”路线

当前新增的 `EmakiCooking` 与 Forge / Strengthen / Gem 的思路并不相同。它不是“再加一个总 GUI”，而是：

- 砧板 / 炒锅 / 研磨机以世界方块交互为主
- 蒸锅提供独立 GUI 工作区
- 中间状态落盘到 `data/stations/<world>/<x>_<y>_<z>.yml`
- 默认已附带四份最小示例配方

### 6. Skills 是“管理层 + 触发层”，不是技能效果本体

当前 `EmakiSkills` 负责的是：

- 技能解锁来源收集
- 技能槽位装配
- 触发器绑定
- 施法模式切换
- 冷却与资源检查
- MythicMobs / EmakiAttribute 桥接

技能效果本身仍然由 MythicMobs 配置负责。

### 7. 模块协作的核心不是“互相改 Lore”，而是“各自产层、统一装配”或“各自控制链路”

这套仓库当前最有价值的设计，不是单个模块的配置格式，而是所有模块都尽量把职责边界收清楚：

- Forge / Strengthen / Gem 负责各自产层，再交给 CoreLib 装配
- Cooking 负责世界工位流程与状态持久化
- Skills 负责主动技能控制链与桥接

这也是你排查“为什么展示回滚残留”“为什么工位不触发”“为什么技能槽能配但技能放不出来”时最该先理解的地方。

## 仓库结构总览

```text
Project/
├── pom.xml
├── EmakiCoreLib/
│   ├── src/main/java/
│   └── src/main/resources/
├── EmakiAttribute/
│   ├── src/main/java/
│   └── src/main/resources/
├── EmakiForge/
│   ├── src/main/java/
│   └── src/main/resources/
├── EmakiStrengthen/
│   ├── src/main/java/
│   └── src/main/resources/
├── EmakiGem/
│   ├── src/main/java/
│   └── src/main/resources/
├── EmakiCooking/
│   ├── src/main/java/
│   └── src/main/resources/
└── EmakiSkills/
    ├── src/main/java/
    └── src/main/resources/
```

## 你应该从哪里开始看

### 如果你是服主

建议按这个顺序阅读：

1. [Getting-Started](./Getting-Started.md)
2. 你打算启用的模块首页
3. 对应模块的安装、命令、核心系统、FAQ

### 如果你是策划 / 配置维护者

建议优先阅读：

1. [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
2. [EmakiForge-Recipes](./EmakiForge-Recipes.md)
3. [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)
4. [EmakiGem-Gem-System](./EmakiGem-Gem-System.md)
5. [EmakiGem-Socket-System](./EmakiGem-Socket-System.md)
6. [EmakiCooking-Stations-and-Workflow](./EmakiCooking-Stations-and-Workflow.md)
7. [EmakiCooking-Recipes-and-Data](./EmakiCooking-Recipes-and-Data.md)
8. [EmakiSkills-Skill-System](./EmakiSkills-Skill-System.md)
9. [EmakiSkills-Resources-and-Costs](./EmakiSkills-Resources-and-Costs.md)

### 如果你是二开开发者

建议优先阅读：

1. [EmakiCoreLib](./EmakiCoreLib.md)
2. [EmakiCoreLib-API](./EmakiCoreLib-API.md)
3. 对应业务模块的 API、命令页或实现附录

## 各模块入口

### EmakiCoreLib

- [模块首页](./EmakiCoreLib.md)
- [物品装配](./EmakiCoreLib-Item-Assembly.md)
- [GUI 系统](./EmakiCoreLib-GUI-System.md)
- [动作系统](./EmakiCoreLib-Action-System.md)

### EmakiAttribute

- [模块首页](./EmakiAttribute.md)
- [属性系统](./EmakiAttribute-Attribute-System.md)
- [伤害引擎](./EmakiAttribute-Damage-Engine.md)
- [集成说明](./EmakiAttribute-Integrations.md)

### EmakiForge

- [模块首页](./EmakiForge.md)
- [配方系统](./EmakiForge-Recipes.md)
- [材料与蓝图](./EmakiForge-Materials-and-Blueprints.md)
- [品质系统](./EmakiForge-Quality-System.md)
- [GUI 模板](./EmakiForge-GUI-Templates.md)
- [工作流](./EmakiForge-Workflow.md)

### EmakiStrengthen

- [模块首页](./EmakiStrengthen.md)
- [强化系统](./EmakiStrengthen-Strengthening-System.md)
- [强化配方](./EmakiStrengthen-Recipes.md)
- [强化流程](./EmakiStrengthen-Workflow.md)

### EmakiGem

- [模块首页](./EmakiGem.md)
- [宝石系统](./EmakiGem-Gem-System.md)
- [装备插槽系统](./EmakiGem-Socket-System.md)
- [开孔器系统](./EmakiGem-Opener-System.md)
- [升级系统](./EmakiGem-Upgrade-System.md)
- [GUI 模板](./EmakiGem-GUI-Templates.md)

### EmakiCooking

- [模块首页](./EmakiCooking.md)
- [工位与流程](./EmakiCooking-Stations-and-Workflow.md)
- [配方与数据目录](./EmakiCooking-Recipes-and-Data.md)
- [旧版导入](./EmakiCooking-Legacy-Import.md)

### EmakiSkills

- [模块首页](./EmakiSkills.md)
- [技能系统](./EmakiSkills-Skill-System.md)
- [资源与消耗](./EmakiSkills-Resources-and-Costs.md)
- [GUI 与触发器](./EmakiSkills-GUI-and-Triggers.md)

## 兼容性与环境

| 项目                       | 当前基线                                                                          |
| -------------------------- | --------------------------------------------------------------------------------- |
| Java                       | `21`                                                                              |
| API                        | `1.21.11-R0.1-SNAPSHOT`                                                           |
| Adventure                  | `4.26.1`                                                                          |
| 主聚合模块                 | `EmakiCoreLib`、`EmakiAttribute`、`EmakiForge`、`EmakiStrengthen`、`EmakiCooking` |
| `private-modules` 额外模块 | `EmakiGem`、`EmakiSkills`                                                         |

## 额外说明

- 本仓库的 `wiki/` 目录在当前 `.gitignore` 中被忽略，因此文档修改不会出现在普通 `git status` 里。
- 如果后续代码与文档不一致，请优先以源码行为为准，再回到 Wiki 修正文档，而不是反过来为了迁就旧文档修改实现。

[Join Discord Community](https://discord.gg/FV4GFQbvCM) | [QQ Group](https://qm.qq.com/q/GqGrzHp0wU)
