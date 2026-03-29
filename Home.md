# Emaki Series Wiki

欢迎来到 **Emaki Series** 官方 Wiki 文档。本 Wiki 提供完整的技术文档、安装指南、配置规范与开发参考，帮助服主快速部署和配置插件。

***

## 项目组成

| 模块                                        | 版本    | 类型       | 说明                                                                      |
| ------------------------------------------- | ------- | ---------- | ------------------------------------------------------------------------- |
| [Emaki CoreLib](Emaki_CoreLib-项目概述)     | `1.5.0` | 核心基础库 | 提供 GUI、物品源、表达式、条件评估、动作系统、物品组装、PDC服务等核心能力 |
| [Emaki Forge](Emaki_Forge-项目概述)         | `1.4.0` | 功能插件   | 提供锻造工作流实现，包括图纸、材料、配方、品质系统                        |
| [Emaki Attribute](Emaki_Attribute-项目概述) | `1.1.0` | 属性系统   | 提供 RPG 属性框架，包括属性定义、伤害计算、词条解析、资源管理、原版同步   |

***

## 快速开始

### 环境要求

| 项目      | 要求       |
| --------- | ---------- |
| Minecraft | 1.21+      |
| 服务端    | Paper 系列 |
| Java      | 21         |

### 安装步骤

1. 下载并安装 [Emaki CoreLib](Emaki_CoreLib-安装指南)
2. 根据需要安装功能插件：
   - [Emaki Forge](Emaki_Forge-安装指南) - 锻造系统
   - [Emaki Attribute](Emaki_Attribute-安装指南) - 属性系统
3. 重启服务器，插件将自动生成配置文件
4. 根据文档修改配置文件

### 依赖关系

```
Emaki Forge ──────┐
                  ├──► Emaki CoreLib ───► Paper API
Emaki Attribute ──┘
```

**可选依赖：**
- PlaceholderAPI - 占位符支持
- Vault / CoinsEngine - 经济系统
- NeigeItems / CraftEngine - 自定义物品
- MythicMobs - 怪物集成

***

## 功能概览

### Emaki CoreLib

| 功能                                                                              | 说明                                    |
| --------------------------------------------------------------------------------- | --------------------------------------- |
| [GUI 系统](Emaki_CoreLib-GUI系统)                                                 | 模板化 GUI 设计，支持动态渲染和事件处理 |
| [动作系统](Emaki_CoreLib-动作系统)                                                | 声明式动作配置，支持条件执行和延迟调度  |
| [表达式引擎](Emaki_CoreLib-表达式引擎)                                            | 数学表达式计算，支持多种随机分布        |
| [物品源系统](Emaki_CoreLib-物品源系统)                                            | 统一的物品创建和管理接口                |
| [物品组装服务](Emaki_CoreLib-API接口文档#emakiitemassemblyservice---物品组装服务) | 层叠式物品构建，支持动态属性注入        |
| [PDC 服务](Emaki_CoreLib-API接口文档#pdcservice---pdc数据服务)                    | 分区化持久数据存储，支持快照序列化      |
| [条件评估器](Emaki_CoreLib-条件评估器)                                            | 灵活的条件判断系统                      |

### Emaki Forge

| 功能                             | 说明                         |
| -------------------------------- | ---------------------------- |
| [图纸系统](Emaki_Forge-图纸系统) | 定义锻造所需的图纸类型和属性 |
| [材料系统](Emaki_Forge-材料系统) | 定义锻造材料的属性贡献       |
| [配方系统](Emaki_Forge-配方系统) | 定义锻造配方和产出           |
| [品质系统](Emaki_Forge-品质系统) | 随机品质生成和保底机制       |

### Emaki Attribute

| 功能                                                                                             | 说明                      |
| ------------------------------------------------------------------------------------------------ | ------------------------- |
| [属性系统](Emaki_Attribute-属性系统)                                                             | 定义和管理 RPG 属性       |
| [伤害系统](Emaki_Attribute-伤害系统)                                                             | 灵活的伤害计算流程        |
| [资源系统](Emaki_Attribute-资源系统)                                                             | 生命值、法力值等资源管理  |
| [属性快照收集](Emaki_Attribute-API接口文档#attributesnapshotcollector---属性快照收集器)          | 多源属性收集与缓存机制    |
| [投射物伤害快照](Emaki_Attribute-API接口文档#projectiledamagesnapshot---投射物伤害快照)          | 投射物发射时属性锁定      |
| [属性贡献提供者](Emaki_Attribute-API接口文档#attributecontributionprovider---属性贡献提供者详解) | 动态属性扩展接口          |
| [原版属性同步](Emaki_Attribute-API接口文档#vanillaattributesynchronizer---原版属性同步器)        | 与 Minecraft 原版属性同步 |
| [MythicMobs 集成](Emaki_Attribute-MythicMobs集成)                                                | 与 MythicMobs 的深度集成  |

***

## 推荐阅读路径

### 服务器部署

1. [CoreLib 项目概述](Emaki_CoreLib-项目概述) → 了解核心库架构
2. [CoreLib 安装指南](Emaki_CoreLib-安装指南) → 完成基础部署
3. [Forge 安装指南](Emaki_Forge-安装指南) → 安装锻造系统
4. [Attribute 安装指南](Emaki_Attribute-安装指南) → 安装属性系统

### 功能配置

**锻造系统配置：**
1. [图纸系统](Emaki_Forge-图纸系统) → 创建锻造图纸
2. [材料系统](Emaki_Forge-材料系统) → 定义锻造材料
3. [配方系统](Emaki_Forge-配方系统) → 配置锻造配方
4. [品质系统](Emaki_Forge-品质系统) → 设置品质规则

**属性系统配置：**
1. [属性系统](Emaki_Attribute-属性系统) → 定义属性
2. [伤害系统](Emaki_Attribute-伤害系统) → 配置伤害类型
3. [资源系统](Emaki_Attribute-资源系统) → 设置资源

### 二次开发

1. [CoreLib API 文档](Emaki_CoreLib-API接口文档) → 核心库 API
2. [Forge API 文档](Emaki_Forge-API接口文档) → 锻造系统 API
3. [Attribute API 文档](Emaki_Attribute-API接口文档) → 属性系统 API

***

## 文档组织原则

| 文档类型 | 说明                         |
| -------- | ---------------------------- |
| 项目概述 | 模块定位、依赖关系与架构边界 |
| 安装指南 | 部署与初始化步骤             |
| 功能文档 | 配置方法、参数说明、使用示例 |
| API 文档 | 开发者接口参考               |
| 常见问题 | 故障排查与解决方案           |

***

## 项目资源

| 资源           | 链接                                                             |
| -------------- | ---------------------------------------------------------------- |
| 源代码仓库     | [GitHub - Emaki_Series](https://github.com/jiuwu02/Emaki_Series) |
| 问题反馈       | [GitHub Issues](https://github.com/jiuwu02/Emaki_Series/issues)  |
| PaperMC        | [papermc.io](https://papermc.io/)                                |
| PlaceholderAPI | [GitHub](https://github.com/PlaceholderAPI/PlaceholderAPI)       |
| MythicMobs     | [官网](https://mythiccraft.io/index.php?resources/mythicmobs.1/) |
| NeigeItems     | [GitHub](https://github.com/NepNep21/NeigeItems)                 |
| CraftEngine    | [GitHub](https://github.com/xenondevs/CraftEngine)               |

***

## 维护说明

- 文档版本以对应源码分支和实际发布包为准
- 发现文档问题请在 GitHub Issues 反馈
- 欢迎社区贡献文档改进
