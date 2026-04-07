# Emaki 系列 Wiki

这套文档涵盖 Emaki 插件套件的安装、配置和使用方法。套件包含四个模块：

- **EmakiCoreLib** - 基础功能库（动作系统、GUI、物品装配等）
- **EmakiAttribute** - RPG 属性与战斗系统
- **EmakiForge** - 锻造系统
- **EmakiStrengthen** - 装备强化与后期成长系统

## 文档使用说明

**如果你是服主或策划：**

直接阅读各模块的使用文档，了解如何安装、配置和使用这些插件。不需要任何编程基础。

**如果你是开发者：**

在熟悉基本功能后，可以查看 API 文档了解扩展接口和集成方法。

---

## 快速开始

1. [环境要求与安装顺序](Getting-Started)
2. 选择你要使用的模块：
   - [EmakiCoreLib 使用文档](EmakiCoreLib)
   - [EmakiAttribute 使用文档](EmakiAttribute)
   - [EmakiForge 使用文档](EmakiForge)
   - [EmakiStrengthen 使用文档](EmakiStrengthen)

## 版本信息

| 项目       | 版本         |
| ---------- | ------------ |
| 套件版本   | 2.0.0        |
| Java       | 21           |
| 服务端要求 | Paper 1.21.x |

## 可选依赖

以下插件不是必须的，但安装后可以解锁额外功能：

| 插件                     | 作用         |
| ------------------------ | ------------ |
| Vault                    | 经济系统支持 |
| CoinsEngine              | 多货币支持   |
| PlaceholderAPI           | 占位符变量   |
| MythicMobs               | 怪物属性桥接 |
| MMOItems                 | 装备属性读取 |
| NeigeItems / CraftEngine | 外部物品源   |

---

## 模块导航

### EmakiCoreLib

**使用文档**
- [安装指南](EmakiCoreLib-Installation)
- [动作系统](CoreLib-Action-System)
- [GUI 系统](EmakiCoreLib-GUI-System)
- [物品源与装配](EmakiCoreLib-Item-Sources)
- [经济与占位符](EmakiCoreLib-Economy-and-Placeholders)
- [异步与监控](EmakiCoreLib-Async-and-Monitoring)
- [常见问题](EmakiCoreLib-FAQ)

**开发文档**
- [API 参考](EmakiCoreLib-API)

### EmakiAttribute

**使用文档**
- [安装指南](EmakiAttribute-Installation)
- [命令与权限](EmakiAttribute-Commands-and-Permissions)
- [属性系统](EmakiAttribute-Attribute-System)
- [伤害引擎](EmakiAttribute-Damage-Engine)
- [资源系统](EmakiAttribute-Resources)
- [外部集成](EmakiAttribute-Integrations)
- [常见问题](EmakiAttribute-FAQ)

**开发文档**
- [API 参考](EmakiAttribute-API)

### EmakiForge

**使用文档**
- [安装指南](EmakiForge-Installation)
- [命令与权限](EmakiForge-Commands-and-Permissions)
- [配方系统](EmakiForge-Recipes)
- [材料与蓝图](EmakiForge-Materials-and-Blueprints)
- [品质系统](EmakiForge-Quality-System)
- [GUI 模板](EmakiForge-GUI-Templates)
- [锻造流程](EmakiForge-Workflow)
- [常见问题](EmakiForge-FAQ)

**开发文档**
- [API 参考](EmakiForge-API)

### EmakiStrengthen

**使用文档**
- [安装指南](EmakiStrengthen-Installation)
- [命令与权限](EmakiStrengthen-Commands-and-Permissions)
- [强化系统](EmakiStrengthen-Strengthening-System)
- [材料、画像与规则](EmakiStrengthen-Materials-and-Profiles)
- [强化流程](EmakiStrengthen-Workflow)
- [常见问题](EmakiStrengthen-FAQ)

**开发文档**
- [API 参考](EmakiStrengthen-API)

- [常见问题汇总](FAQ)

---

> \[!NOTE] 注意  
> 本文档全权由Codex阅读项目源代码制作而成的，使用的模型为 GPT5.4 xhigh 模式制作  
> 如有问题，请联系项目维护者或在Discord服务器中联系

[Join Discord Community](https://discord.gg/FV4GFQbvCM) | [QQ Group](https://qm.qq.com/q/GqGrzHp0wU)
