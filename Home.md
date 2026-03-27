# Emaki Series Wiki

本 Wiki 用于维护 Emaki Series 的技术文档、安装说明、配置规范与开发参考。文档结构按照“公共能力优先、业务插件随后”的方式组织，便于服主、集成人员与二次开发者快速定位所需信息。

## 项目组成

| 模块                                        | 版本    | 类型       | 说明                                                               |
| ------------------------------------------- | ------- | ---------- | ------------------------------------------------------------------ |
| [Emaki CoreLib](Emaki_CoreLib-项目概述)     | `1.5.0` | 核心基础库 | 提供 GUI、物品源、表达式、条件评估、动作系统、占位符、YAML 工具与经济桥接能力 |
| [Emaki Forge](Emaki_Forge-项目概述)         | `1.4.0` | 功能插件   | 提供锻造工作流实现，包括图纸、材料、配方、品质与图鉴界面           |
| [Emaki Attribute](Emaki_Attribute-项目概述) | `1.1.0` | 属性系统   | 提供 RPG 属性框架，包括属性定义、战斗协议层、词条解析与资源管理      |

## 最近发布

- 上一次 GitHub Release：`CoreLib v1.3 & Forge v1.1`
- 发布时间：`2026-03-27 07:25`
- 详细说明：[`release-notes.md`](../release-notes.md)

## 适配要求

| 项目      | 要求       |
| --------- | ---------- |
| Minecraft | 1.21+      |
| 服务端    | Paper 系列 |
| Java      | 21         |

## 依赖关系

```text
Emaki Forge
    └── Emaki CoreLib
            ├── Paper API
            ├── exp4j
            ├── Vault        (optional)
            ├── CoinsEngine  (optional)
            └── PlaceholderAPI (optional)

Emaki Attribute
    └── Emaki CoreLib
            ├── Paper API
            ├── MythicMobs   (optional)
            └── PlaceholderAPI (optional)

Emaki Forge additional integrations
    ├── NeigeItems   (optional)
    └── CraftEngine  (optional)
```

## 推荐阅读路径

### 服务器部署

1. 阅读 [Emaki CoreLib / 项目概述](Emaki_CoreLib-项目概述)
2. 阅读 [Emaki CoreLib / 安装指南](Emaki_CoreLib-安装指南)
3. 阅读 [Emaki Forge / 项目概述](Emaki_Forge-项目概述)
4. 阅读 [Emaki Forge / 安装指南](Emaki_Forge-安装指南)
5. 阅读 [Emaki Attribute / 项目概述](Emaki_Attribute-项目概述)
6. 阅读 [Emaki Attribute / 安装指南](Emaki_Attribute-安装指南)

### 配置与功能接入

- CoreLib 基础能力：`GUI 系统`、`物品源系统`、`表达式引擎`、`条件评估器`、`数学工具`、`文本处理`、`动作系统`、`YAML 工具`
- Forge 业务能力：`图纸系统`、`材料系统`、`配方系统`、`品质系统`、`GUI 配置`
- Attribute 属性能力：`属性系统`、`伤害系统`、`属性平衡`、`资源系统`、`MythicMobs 集成`

### 二次开发

- CoreLib 开发入口：[API 接口文档](Emaki_CoreLib-API接口文档)
- CoreLib YAML 入口：[YAML 工具](Emaki_CoreLib-YAML工具)
- Forge 开发入口：[API 接口文档](Emaki_Forge-API接口文档)
- Attribute 开发入口：[API 接口文档](Emaki_Attribute-API接口文档)
- 配置与示例：[使用示例](Emaki_CoreLib-使用示例)、[使用示例](Emaki_Forge-使用示例)

## 文档组织原则

- `项目概述` 说明模块定位、依赖关系与架构边界。
- `安装指南` 面向部署与初始化。
- 各功能章节面向配置、运营与调试。
- `API 接口文档` 与 `使用示例` 面向开发与集成。
- `常见问题` 面向排障与维护。
- `Release-Notes` 记录发布基线、迁移规则与模块级更新摘要。

## 维护说明

- 源代码仓库：[Emaki_Series](https://github.com/jiuwu02/Emaki_Series)
- 问题反馈：[Issues](https://github.com/jiuwu02/Emaki_Series/issues)
- 文档版本以对应源码分支和实际发布包为准
