# Emaki 系列 Wiki

这套文档涵盖 Emaki 插件套件的安装、配置和使用方法。套件包含四个模块：

- **EmakiCoreLib** - 基础功能库（动作系统、GUI、物品装配、表达式引擎、经济桥接等）
- **EmakiAttribute** - RPG 属性与战斗系统
- **EmakiForge** - 锻造系统
- **EmakiStrengthen** - 装备强化与后期成长系统

## 架构总览

```mermaid
graph TD
    subgraph 应用层["应用层"]
        FORGE["EmakiForge<br/>锻造系统 v3.0.0"]
        ATTR["EmakiAttribute<br/>属性与战斗 v3.0.0"]
        STR["EmakiStrengthen<br/>强化系统 v3.0.0"]
    end

    subgraph 基础设施层["基础设施层"]
        CORE["EmakiCoreLib<br/>核心基础库 v3.0.0"]
    end

    subgraph 运行时环境["运行时环境"]
        PAPER["Minecraft Paper 1.21.11+"]
        ADVENTURE["Adventure API 4.26.1"]
    end

    FORGE --> CORE
    ATTR --> CORE
    STR --> CORE
    CORE --> PAPER
    CORE --> ADVENTURE

    STR -.->|软依赖 PDC 网关| ATTR
    FORGE -.->|软依赖 PDC 网关| ATTR
```

## 文档使用说明

**如果你是服主或策划：**

直接阅读各模块的使用文档，了解如何安装、配置和使用这些插件。不需要任何编程基础。

**如果你是开发者：**

在熟悉基本功能后，可以查看 API 文档了解扩展接口和集成方法。

***

## 快速开始

1. [环境要求与安装顺序](./Getting-Started.md)
2. 选择你要使用的模块：
   - [EmakiCoreLib 使用文档](./EmakiCoreLib.md)
   - [EmakiAttribute 使用文档](./EmakiAttribute.md)
   - [EmakiForge 使用文档](./EmakiForge.md)
   - [EmakiStrengthen 使用文档](./EmakiStrengthen.md)

## 版本信息

| 项目              | 版本           | 说明                  |
| --------------- | ------------ | ------------------- |
| EmakiCoreLib    | **3.0.0**    | 核心基础库               |
| EmakiAttribute  | **3.0.0**    | RPG 属性与战斗系统         |
| EmakiForge      | **3.0.0**    | 锻造系统                |
| EmakiStrengthen | **3.0.0**    | 装备强化系统              |
| Java            | 21           | 编译目标 `--release 21` |
| 服务端要求           | Spigot 1.21+ | Spigot API 1.21.11  |

## 版本兼容性矩阵

| 依赖             | 最低版本                  | 说明                    |
| -------------- | --------------------- | --------------------- |
| Java           | 21                    | 编译目标 `--release 21`   |
| Spigot API     | 1.21.11-R0.1-SNAPSHOT | `api-version: "1.21"` |
| Adventure API  | 4.26.1                | 富文本渲染与组件序列化           |
| Vault          | 1.7                   | 可选，经济桥接               |
| CoinsEngine    | 2.7.0                 | 可选，多货币经济桥接            |
| PlaceholderAPI | 2.12.2                | 可选，占位符解析              |
| MMOItems       | 6.10.1-SNAPSHOT       | 可选，物品源与属性映射           |
| MythicMobs     | 5.11.2                | 可选，Attribute 伤害桥接     |
| ItemsAdder     | —                     | 可选，物品源桥接              |
| NeigeItems     | —                     | 可选，物品源桥接              |
| Nexo           | —                     | 可选，物品源桥接              |
| CraftEngine    | —                     | 可选，物品源桥接              |

## 可选依赖

以下插件不是必须的，但安装后可以解锁额外功能：

| 插件                                           | 作用     |
| -------------------------------------------- | ------ |
| Vault                                        | 经济系统支持 |
| CoinsEngine                                  | 多货币支持  |
| PlaceholderAPI                               | 占位符变量  |
| MythicMobs                                   | 怪物属性桥接 |
| MMOItems                                     | 装备属性读取 |
| ItemsAdder / Nexo / NeigeItems / CraftEngine | 外部物品源  |

***

> \[!NOTE] 注意\
> 本项目的Wiki文档全权由Codex通过精心调配的SKILL，阅读项目源代码制作而成的，使用的模型为 GPT5.4 xhigh\
> 最后由项目维护者确认无误后发布\
> 如有问题或遗漏，请在以下渠道联系项目维护者寻求帮助

[Join Discord Community](https://discord.gg/FV4GFQbvCM) | [QQ Group](https://qm.qq.com/q/GqGrzHp0wU)
