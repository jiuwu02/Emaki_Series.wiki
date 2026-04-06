# Getting Started

本页只负责启动前的准备、依赖判断和首次检查点，不展开模块内部功能。

## 环境要求

| 项目     | 要求                                                            |
| -------- | --------------------------------------------------------------- |
| Java     | `21`                                                            |
| 服务端   | Paper `1.21.11-R0.1-SNAPSHOT` 或兼容 `api-version: 1.21` 的环境 |
| 构建工具 | Maven                                                           |
| 硬依赖链 | `EmakiAttribute` 和 `EmakiForge` 都依赖 `EmakiCoreLib`          |

## 安装顺序

1. 先安装 `EmakiCoreLib`
2. 再安装 `EmakiAttribute`
3. 最后安装 `EmakiForge`

## 可选插件

| 插件           | 作用                     |
| -------------- | ------------------------ |
| Vault          | 提供统一货币后端         |
| CoinsEngine    | 多货币支持               |
| PlaceholderAPI | 占位符桥接               |
| MythicMobs     | 技能伤害与怪物属性桥接   |
| MMOItems       | 装备属性读取和物品源支持 |
| NeigeItems     | Forge 外部物品源支持     |
| CraftEngine    | Forge 外部物品源支持     |

## 第一次启动后应该检查什么

1. 控制台应看到三个插件都成功启动。
2. `EmakiAttribute` 能响应 `/emakiattribute help`。
3. `EmakiForge` 能响应 `/emakiforge help`。
4. 如果安装了 PlaceholderAPI，`%emakiattribute_power%` 应可解析。
5. 玩家执行 `/forge` 时应能打开锻造 GUI。

## 什么时候看模块页

- 想知道动作系统和装配系统：看 [EmakiCoreLib](EmakiCoreLib)
- 想知道属性、伤害和资源：看 [EmakiAttribute](EmakiAttribute)
- 想知道锻造、配方、品质和 GUI：看 [EmakiForge](EmakiForge)
