# Emaki Series Wiki

本 Wiki 用于维护 Emaki Series 的技术文档、安装说明、配置规范与开发参考。文档结构按照“公共能力优先、业务插件随后”的方式组织，便于服主、集成人员与二次开发者快速定位所需信息。

## 项目组成

| 模块 | 版本 | 类型 | 说明 |
|------|------|------|------|
| [Emaki CoreLib](https://github.com/jiuwu02/Emaki_Series/wiki/Emaki_CoreLib/%E9%A1%B9%E7%9B%AE%E6%A6%82%E8%BF%B0) | `1.3.0` | 核心基础库 | 提供 GUI、物品源、表达式、条件评估、动作系统、占位符与经济桥接能力 |
| [Emaki Forge](https://github.com/jiuwu02/Emaki_Series/wiki/Emaki_Forge/%E9%A1%B9%E7%9B%AE%E6%A6%82%E8%BF%B0) | `1.0.0` | 功能插件 | 提供锻造工作流实现，包括图纸、材料、配方、品质与图鉴界面 |

## 适配要求

| 项目 | 要求 |
|------|------|
| Minecraft | 1.21+ |
| 服务端 | Paper 系列 |
| Java | 21 |

## 依赖关系

```text
Emaki Forge
    └── Emaki CoreLib
            ├── Paper API
            ├── exp4j
            ├── Vault        (optional)
            ├── CoinsEngine  (optional)
            └── PlaceholderAPI (optional)

Emaki Forge additional integrations
    ├── NeigeItems   (optional)
    └── CraftEngine  (optional)
```

## 推荐阅读路径

### 服务器部署

1. 阅读 [Emaki CoreLib / 项目概述](https://github.com/jiuwu02/Emaki_Series/wiki/Emaki_CoreLib/%E9%A1%B9%E7%9B%AE%E6%A6%82%E8%BF%B0)
2. 阅读 [Emaki CoreLib / 安装指南](https://github.com/jiuwu02/Emaki_Series/wiki/Emaki_CoreLib/%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97)
3. 阅读 [Emaki Forge / 项目概述](https://github.com/jiuwu02/Emaki_Series/wiki/Emaki_Forge/%E9%A1%B9%E7%9B%AE%E6%A6%82%E8%BF%B0)
4. 阅读 [Emaki Forge / 安装指南](https://github.com/jiuwu02/Emaki_Series/wiki/Emaki_Forge/%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97)

### 配置与功能接入

- CoreLib 基础能力：`GUI 系统`、`物品源系统`、`表达式引擎`、`条件评估器`、`动作系统`
- Forge 业务能力：`图纸系统`、`材料系统`、`配方系统`、`品质系统`、`GUI 配置`

### 二次开发

- CoreLib 开发入口：[API 接口文档](https://github.com/jiuwu02/Emaki_Series/wiki/Emaki_CoreLib/API%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3)
- Forge 开发入口：[API 接口文档](https://github.com/jiuwu02/Emaki_Series/wiki/Emaki_Forge/API%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3)
- 配置与示例：[使用示例](https://github.com/jiuwu02/Emaki_Series/wiki/Emaki_CoreLib/%E4%BD%BF%E7%94%A8%E7%A4%BA%E4%BE%8B)、[使用示例](https://github.com/jiuwu02/Emaki_Series/wiki/Emaki_Forge/%E4%BD%BF%E7%94%A8%E7%A4%BA%E4%BE%8B)

## 文档组织原则

- `项目概述` 说明模块定位、依赖关系与架构边界。
- `安装指南` 面向部署与初始化。
- 各功能章节面向配置、运营与调试。
- `API 接口文档` 与 `使用示例` 面向开发与集成。
- `常见问题` 面向排障与维护。

## 维护说明

- 源代码仓库：[Emaki_Series](https://github.com/jiuwu02/Emaki_Series)
- 问题反馈：[Issues](https://github.com/jiuwu02/Emaki_Series/issues)
- 文档版本以对应源码分支和实际发布包为准
