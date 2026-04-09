# 快速开始

本页介绍安装 Emaki 插件套件前的准备工作。

## 环境要求

| 项目     | 要求                  |
| -------- | --------------------- |
| Java     | 21                    |
| 服务端   | Paper 1.21.11+        |
| 构建工具 | Maven（仅开发时需要） |

## 安装顺序

如果你计划整套使用，建议按以下顺序安装：

1. **EmakiCoreLib**（基础库，必须最先安装）
2. **EmakiAttribute**（属性系统，依赖 CoreLib）
3. **EmakiForge**（锻造系统，依赖 CoreLib）
4. **EmakiStrengthen**（强化系统，依赖 CoreLib，建议在需要叠加强化的模块之后安装）

只需要将 `.jar` 文件放入服务器的 `plugins/` 文件夹即可。

> **注意**：EmakiAttribute、EmakiForge、EmakiStrengthen 均在 `plugin.yml` 中声明了 `depend: [EmakiCoreLib]`。若 CoreLib 未安装或未启用，这三个插件将无法加载。

## 可选插件

以下插件不是必需的，但可以增强功能：

**经济相关：**
- Vault 1.7+ — 统一经济后端
- CoinsEngine 2.7.0+ — 多货币系统支持

**功能扩展：**
- PlaceholderAPI 2.12.2+ — 占位符变量支持
- MythicMobs 5.11.2+ — 怪物属性桥接，并可在技能中调用 Attribute 机制
- MMOItems 6.10.1-SNAPSHOT+ — 从装备读取属性，物品源桥接
- ItemsAdder — 物品源桥接
- NeigeItems — 物品源桥接
- Nexo — 物品源桥接
- CraftEngine — 物品源桥接

## 安装后的检查

启动服务器后，确认以下几点：

1. 控制台没有报错信息，已安装的模块都显示启动成功
2. 输入 `/emakiattribute help` 能看到命令列表
3. 输入 `/emakiforge help` 能看到命令列表
4. 输入 `/emakistrengthen help` 能看到命令列表
5. 玩家输入 `/eforge` 或 `/ef` 能打开锻造界面
6. 玩家输入 `/estrengthen open` 或 `/es open` 能打开强化界面
7. 如果安装了 PlaceholderAPI，`%emakiattribute_power%` 应该能正常解析

**控制台预期输出：**

```
[EmakiCoreLib] EmakiCoreLib 已启用
[EmakiAttribute] EmakiAttribute 已启动。
[EmakiForge] 启动完成!
[EmakiStrengthen] 装备强化启动完成。
```

## 下一步

根据你要使用的功能，选择对应的文档：

- 想了解动作系统和物品装配 → [EmakiCoreLib 文档](./EmakiCoreLib.md)
- 想配置属性和战斗系统 → [EmakiAttribute 文档](./EmakiAttribute.md)
- 想设置锻造配方和品质 → [EmakiForge 文档](./EmakiForge.md)
- 想配置装备强化、裂痕与强化材料 → [EmakiStrengthen 文档](./EmakiStrengthen.md)

遇到问题？先看看 [常见问题汇总](./FAQ.md)。
