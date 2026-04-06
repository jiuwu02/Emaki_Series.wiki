# Emaki 系列 Wiki

这套 Wiki 现在按“使用文档优先、API 文档分离”的思路整理。

如果你是：

- 服主
- 策划
- 配置作者
- 只想知道插件怎么装、怎么配、怎么用的人

优先阅读各模块的使用文档即可，不需要先看源码，也不需要先理解内部实现。

如果你是：

- 二次开发者
- 想接入 API 的插件作者
- 需要看接口、生命周期和扩展边界的人

再进入对应模块的 API 文档。

---

## 文档风格

- 常规文档只讲功能、配置、流程和效果。
- 源码路径、实现片段、接口细节统一放进 API 文档。
- 模块首页负责导览，功能页负责说明单一主题。
- 页面之间尽量提供直接跳转，减少反复查找。

---

## 版本基线

| 项目         | 当前值                                                                            |
| ------------ | --------------------------------------------------------------------------------- |
| 套件版本     | `2.0.0`                                                                           |
| Java         | `21`                                                                              |
| Paper API    | `1.21.11-R0.1-SNAPSHOT`                                                           |
| 构建方式     | Maven 父工程聚合，多模块打包                                                      |
| 当前模块     | `EmakiCoreLib`、`EmakiAttribute`、`EmakiForge`                                    |
| 常见可选集成 | Vault、CoinsEngine、PlaceholderAPI、MythicMobs、MMOItems、NeigeItems、CraftEngine |

---

## 推荐阅读顺序

1. [快速开始](Getting-Started)
2. [项目架构](Project-Architecture)
3. [EmakiCoreLib 模块首页](EmakiCoreLib)
4. [EmakiAttribute 模块首页](EmakiAttribute)
5. [EmakiForge 模块首页](EmakiForge)

---

## 项目入口

- [快速开始](Getting-Started)
- [构建与发布](Build-and-Release)
- [项目架构](Project-Architecture)
- [全局常见问题](FAQ)
- [Wiki 维护说明](Wiki-Maintenance)

---

## EmakiCoreLib

### 使用文档

- [模块首页](EmakiCoreLib)
- [安装说明](EmakiCoreLib-Installation)
- [动作系统](CoreLib-Action-System)
- [GUI 系统](EmakiCoreLib-GUI-System)
- [物品源系统](EmakiCoreLib-Item-Sources)
- [物品装配](CoreLib-Item-Assembly)
- [经济与占位符](EmakiCoreLib-Economy-and-Placeholders)
- [异步与监控](EmakiCoreLib-Async-and-Monitoring)
- [常见问题](EmakiCoreLib-FAQ)

### API 文档

- [API 文档](EmakiCoreLib-API)

---

## EmakiAttribute

### 使用文档

- [模块首页](EmakiAttribute)
- [安装说明](EmakiAttribute-Installation)
- [命令与权限](EmakiAttribute-Commands-and-Permissions)
- [属性系统](EmakiAttribute-Attribute-System)
- [伤害引擎](EmakiAttribute-Damage-Engine)
- [资源系统](EmakiAttribute-Resources)
- [集成说明](EmakiAttribute-Integrations)
- [常见问题](EmakiAttribute-FAQ)

### API 文档

- [API 文档](EmakiAttribute-API)

---

## EmakiForge

### 使用文档

- [模块首页](EmakiForge)
- [安装说明](EmakiForge-Installation)
- [命令与权限](EmakiForge-Commands-and-Permissions)
- [配方系统](EmakiForge-Recipes)
- [材料与蓝图](EmakiForge-Materials-and-Blueprints)
- [品质系统](EmakiForge-Quality-System)
- [GUI 模板](EmakiForge-GUI-Templates)
- [锻造流程](EmakiForge-Workflow)
- [常见问题](EmakiForge-FAQ)

### API 文档

- [API 文档](EmakiForge-API)

> [!NOTE] 注意
> 本文档全权由Codex阅读项目源代码制作而成的，使用的模型为 GPT5.4 xhigh 模式制作
