# Emaki Series Wiki

这套 Wiki 以当前仓库 `main` 分支的 `2.0.0` 代码状态为准，目标是把 `EmakiCoreLib`、`EmakiAttribute`、`EmakiForge` 拆成详细的功能文档，而不是把安装、配置、API 和实现细节混在少数几个页面里。

## 文档组织规则

- 每个页面只负责一类功能主题。
- Java 代码层面的扩展面只写在模块 API 页面中。
- YAML 配置说明放到对应功能页中，例如伤害配置放在伤害引擎页，品质配置放在品质系统页。
- 模块首页只做导航、边界说明和阅读入口。

## 当前版本基线

| 项目 | 当前值 |
| --- | --- |
| 套件版本 | `2.0.0` |
| Java | `21` |
| Paper API | `1.21.11-R0.1-SNAPSHOT` |
| Maven 结构 | 父工程聚合，多模块打包 |
| 模块 | `EmakiCoreLib`、`EmakiAttribute`、`EmakiForge` |
| 主要可选集成 | Vault、CoinsEngine、PlaceholderAPI、MythicMobs、MMOItems、NeigeItems、CraftEngine |

## 推荐阅读顺序

1. [Getting Started](Getting-Started)
2. [Project Architecture](Project-Architecture)
3. [EmakiCoreLib](EmakiCoreLib)
4. [EmakiAttribute](EmakiAttribute)
5. [EmakiForge](EmakiForge)

## EmakiCoreLib 文档入口

- [EmakiCoreLib](EmakiCoreLib)
- [EmakiCoreLib Installation](EmakiCoreLib-Installation)
- [CoreLib Action System](CoreLib-Action-System)
- [EmakiCoreLib GUI System](EmakiCoreLib-GUI-System)
- [EmakiCoreLib Item Sources](EmakiCoreLib-Item-Sources)
- [CoreLib Item Assembly](CoreLib-Item-Assembly)
- [EmakiCoreLib Economy and Placeholders](EmakiCoreLib-Economy-and-Placeholders)
- [EmakiCoreLib Async and Monitoring](EmakiCoreLib-Async-and-Monitoring)
- [EmakiCoreLib API](EmakiCoreLib-API)

## EmakiAttribute 文档入口

- [EmakiAttribute](EmakiAttribute)
- [EmakiAttribute Installation](EmakiAttribute-Installation)
- [EmakiAttribute Commands and Permissions](EmakiAttribute-Commands-and-Permissions)
- [EmakiAttribute Attribute System](EmakiAttribute-Attribute-System)
- [EmakiAttribute Damage Engine](EmakiAttribute-Damage-Engine)
- [EmakiAttribute Resources](EmakiAttribute-Resources)
- [EmakiAttribute Integrations](EmakiAttribute-Integrations)
- [EmakiAttribute API](EmakiAttribute-API)

## EmakiForge 文档入口

- [EmakiForge](EmakiForge)
- [EmakiForge Installation](EmakiForge-Installation)
- [EmakiForge Commands and Permissions](EmakiForge-Commands-and-Permissions)
- [EmakiForge Recipes](EmakiForge-Recipes)
- [EmakiForge Materials and Blueprints](EmakiForge-Materials-and-Blueprints)
- [EmakiForge Quality System](EmakiForge-Quality-System)
- [EmakiForge GUI Templates](EmakiForge-GUI-Templates)
- [EmakiForge Workflow](EmakiForge-Workflow)
- [EmakiForge API](EmakiForge-API)

## 项目级页面

- [Getting Started](Getting-Started)
- [Build and Release](Build-and-Release)
- [Project Architecture](Project-Architecture)
- [Global FAQ](FAQ)
- [Wiki Maintenance](Wiki-Maintenance)
