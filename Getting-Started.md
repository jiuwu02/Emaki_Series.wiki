# 快速开始

本页介绍安装 Emaki 插件套件 v3.0.0 前的准备工作。

## 环境要求

| 项目          | 要求                      | 说明                             |
| ------------- | ------------------------- | -------------------------------- |
| Java          | 21                        | 编译目标 `--release 21`          |
| 服务端        | Paper 1.21.11+            | Spigot API 1.21.11-R0.1-SNAPSHOT |
| 构建工具      | Maven（仅开发时需要）     | 项目使用 Maven 多模块构建        |
| Adventure API | 4.26.1（内置 Shade 依赖） | 富文本渲染与组件序列化           |

## 安装顺序

如果你计划整套使用，建议按以下顺序安装：

```mermaid
graph LR
    CORE["① EmakiCoreLib<br/>基础库（必须）"]
    ATTR["② EmakiAttribute<br/>属性系统"]
    FORGE["③ EmakiForge<br/>锻造系统"]
    STR["④ EmakiStrengthen<br/>强化系统"]

    CORE --> ATTR
    CORE --> FORGE
    CORE --> STR

    FORGE -.->|可选 PDC 属性集成| ATTR
    STR -.->|可选 PDC 属性集成| ATTR
```

### 安装步骤

1. **EmakiCoreLib**（基础库，**必须最先安装**）
   - 所有其他模块的硬依赖
   - 提供 GUI、动作系统、物品装配等基础设施

2. **EmakiAttribute**（属性系统，可选）
   - RPG 属性与战斗引擎
   - 提供 PDC 属性读写 API
   - Forge/Strengthen 可通过软依赖接入属性系统

3. **EmakiForge**（锻造系统，可选）
   - 材料投入、品质系统、蓝图需求
   - 软依赖 EmakiAttribute（通过 PDC 网关接入）

4. **EmakiStrengthen**（强化系统，可选）
   - 装备强化等级、成功率计算
   - 软依赖 EmakiAttribute（通过 PDC 网关接入）

> [!IMPORTANT] 重要提示
> - **EmakiAttribute、EmakiForge、EmakiStrengthen** 均在 `plugin.yml` 中声明了 `depend: [EmakiCoreLib]`
> - 若 CoreLib 未安装或未启用，这三个插件将无法加载
> - **EmakiForge 和 EmakiStrengthen 不再硬依赖 EmakiAttribute**（v3.0.0 变更）
> - 仅在需要属性写入/读取功能时才需安装 EmakiAttribute

只需要将 `.jar` 文件放入服务器的 `plugins/` 文件夹即可。

## 可选插件

以下插件不是必需的，但可以增强功能：

### 经济相关

| 插件        | 最低版本 | 作用           |
| ----------- | -------- | -------------- |
| Vault       | 1.7      | 统一经济后端   |
| CoinsEngine | 2.7.0    | 多货币系统支持 |

### 功能扩展

| 插件           | 最低版本        | 作用                     |
| -------------- | --------------- | ------------------------ |
| PlaceholderAPI | 2.12.2          | 占位符变量支持           |
| MythicMobs     | 5.11.2          | 怪物属性桥接             |
| MMOItems       | 6.10.1-SNAPSHOT | 装备属性读取、物品源桥接 |
| ItemsAdder     | —               | 物品源桥接               |
| NeigeItems     | —               | 物品源桥接               |
| Nexo           | —               | 物品源桥接               |
| CraftEngine    | —               | 物品源桥接               |

## 首次启动配置

首次启动后，各插件会在 `plugins/` 目录下生成默认配置文件：

```
plugins/
├── EmakiCoreLib/
│   ├── config.yml
│   └── lang/
│       └── zh_CN.yml
├── EmakiAttribute/
│   ├── config.yml
│   ├── attribute_balance.yml
│   ├── attributes/          # 属性定义文件
│   ├── damage_types/        # 伤害类型定义
│   ├── conditions/          # 条件规则
│   ├── lore_formats/        # Lore 格式化模板
│   ├── profiles/            # 默认配置文件
│   └── lang/
│       └── zh_CN.yml
├── EmakiForge/
│   ├── config.yml
│   ├── recipes/             # 锻造配方
│   ├── gui/                 # GUI 模板
│   └── lang/
│       └── zh_CN.yml
└── EmakiStrengthen/
    ├── config.yml
    ├── recipes/             # 强化配方
    ├── gui/                 # GUI 模板
    └── lang/
        └── zh_CN.yml
```

## 安装后的检查

启动服务器后，确认以下几点：

1. ✅ 控制台没有报错信息，已安装的模块都显示启动成功
2. ✅ 输入 `/emakiattribute help` 能看到命令列表
3. ✅ 输入 `/emakiforge help` 能看到命令列表
4. ✅ 输入 `/emakistrengthen help` 能看到命令列表
5. ✅ 配置文件已正确生成（如上表所示）

## 常见问题

<details>
<summary><b>Q: 启动时报错 "Plugin EmakiXXX requires plugin EmakiCoreLib" 怎么办？</b></summary>

这表示 EmakiCoreLib 未正确安装或加载失败。请检查：

1. `plugins/` 文件夹中是否存在 `EmakiCoreLib-3.0.0.jar`
2. 控制台是否有 CoreLib 的错误日志
3. Java 版本是否为 21 或更高

</details>

<details>
<summary><b>Q: 不想使用属性系统，可以只安装 Forge 和 Strengthen 吗？</b></summary>

可以！从 v3.0.0 开始，EmakiForge 和 EmakiStrengthen **不再硬依赖 EmakiAttribute**。你可以只安装 CoreLib + Forge + Strengthen，属性相关功能会自动禁用。

</details>

<details>
<summary><b>Q: 如何确认 Adventure API 是否正常工作？</b></summary>

Adventure API 已作为 Shade 依赖内置于所有 Emaki 插件中，无需单独安装。如果看到富文本（颜色代码、悬停事件等）正常显示，即表示工作正常。

</details>

---

下一步：选择你要使用的模块开始配置

- [EmakiCoreLib 使用文档](./EmakiCoreLib.md)
- [EmakiAttribute 使用文档](./EmakiAttribute.md)
- [EmakiForge 使用文档](./EmakiForge.md)
- [EmakiStrengthen 使用文档](./EmakiStrengthen.md)
