# Emaki Craft 插件系列

欢迎来到 **Emaki Craft** 插件系列的官方文档。这是一套专为 Minecraft Paper 服务器设计的高性能RPG属性与锻造系统插件。

## 项目概览

Emaki Craft 由三个相互协作的插件组成，共同构建了一个完整的RPG战斗与装备锻造体验：

| 插件               | 核心功能                               | 依赖关系          |
| ------------------ | -------------------------------------- | ----------------- |
| **EmakiCoreLib**   | 核心库，提供通用API与基础设施          | 独立运行          |
| **EmakiAttribute** | 属性系统，实现自定义伤害计算与属性管理 | 依赖 EmakiCoreLib |
| **EmakiForge**     | 锻造系统，提供物品锻造与品质系统       | 依赖 EmakiCoreLib |

## 快速导航

### EmakiCoreLib 文档
- [项目概述](EmakiCoreLib/Home) - 核心库简介与架构设计
- [安装指南](EmakiCoreLib/Installation) - 环境要求与安装步骤
- [配置说明](EmakiCoreLib/Configuration) - 完整配置参数参考
- [API参考](EmakiCoreLib/API-Reference) - 开发者集成指南
- [动作系统](EmakiCoreLib/Action-System) - 动作执行器详解
- [GUI系统](EmakiCoreLib/GUI-System) - 界面框架使用指南

### EmakiAttribute 文档
- [项目概述](EmakiAttribute/Home) - 属性系统简介
- [安装指南](EmakiAttribute/Installation) - 环境要求与安装步骤
- [配置说明](EmakiAttribute/Configuration) - 主配置与属性配置
- [属性定义](EmakiAttribute/Attribute-Definition) - 自定义属性创建指南
- [伤害类型](EmakiAttribute/Damage-Types) - 伤害类型配置详解
- [API参考](EmakiAttribute/API-Reference) - 开发者事件与接口

### EmakiForge 文档
- [项目概述](EmakiForge/Home) - 锻造系统简介
- [安装指南](EmakiForge/Installation) - 环境要求与安装步骤
- [配置说明](EmakiForge/Configuration) - 主配置与品质系统
- [配方系统](EmakiForge/Recipe-System) - 锻造配方创建指南
- [材料系统](EmakiForge/Material-System) - 锻造材料配置详解
- [蓝图系统](EmakiForge/Blueprint-System) - 锻造蓝图设计

## 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                      Minecraft Server                        │
│                        (Paper 1.21+)                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  EmakiCoreLib                        │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │   │
│  │  │  Action  │ │   GUI    │ │  Item    │ │  PDC   │ │   │
│  │  │  System  │ │  System  │ │  Source  │ │Service │ │   │
│  │  └──────────┘ └──────────┘ └──────────┘ └────────┘ │   │
│  └─────────────────────────────────────────────────────┘   │
│                          ▲                                  │
│              ┌───────────┴───────────┐                     │
│              │                       │                     │
│  ┌───────────┴────────┐  ┌──────────┴────────────┐        │
│  │  EmakiAttribute    │  │     EmakiForge        │        │
│  │  ┌──────────────┐  │  │  ┌────────────────┐  │        │
│  │  │   Damage     │  │  │  │    Recipe      │  │        │
│  │  │   Engine     │  │  │  │    System      │  │        │
│  │  ├──────────────┤  │  │  ├────────────────┤  │        │
│  │  │  Attribute   │  │  │  │   Quality      │  │        │
│  │  │  Registry    │  │  │  │   System       │  │        │
│  │  └──────────────┘  │  │  └────────────────┘  │        │
│  └────────────────────┘  └──────────────────────┘        │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

## 核心特性

### 统一的动作系统
EmakiCoreLib 提供了一套强大的动作执行系统，支持条件判断、延迟执行、模板复用等高级功能，被 EmakiAttribute 和 EmakiForge 共同使用。

### 灵活的属性框架
EmakiAttribute 支持自定义属性定义、多种伤害类型、复杂的伤害计算流程，以及与原版属性的同步机制。

### 完整的锻造体验
EmakiForge 实现了从材料收集、配方匹配到品质评定的完整锻造流程，支持自定义材料效果和品质系统。

## 兼容性

| 依赖插件       | 用途                  | 必需性 |
| -------------- | --------------------- | ------ |
| PlaceholderAPI | 变量解析              | 推荐   |
| Vault          | 经济系统              | 可选   |
| CoinsEngine    | 经济系统（替代Vault） | 可选   |
| MythicMobs     | 怪物属性支持          | 可选   |
| MMOItems       | 物品来源支持          | 可选   |
| NeigeItems     | 物品来源支持          | 可选   |
| CraftEngine    | 物品来源支持          | 可选   |

## 版本要求

- **服务端**: Paper 1.21 或更高版本
- **Java**: Java 21 或更高版本

## 获取帮助

如果您在使用过程中遇到问题，请查阅各插件的故障排查章节，或通过以下方式获取支持：

- 查阅各项目的详细文档
- 检查服务器日志中的错误信息
- 确认配置文件格式正确

## 许可证

本项目采用私有许可证，未经授权不得分发或修改。
