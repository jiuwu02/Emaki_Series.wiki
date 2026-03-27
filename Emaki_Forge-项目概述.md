# Emaki Forge - 项目概述

## 模块定位

`Emaki_Forge` 是建立在 `Emaki_CoreLib` 之上的锻造系统插件，用于提供图纸、材料、配方、品质与图鉴等完整的装备制作工作流。该模块面向实际玩法落地，重点解决内容配置、交互流程与结果产出的一致性问题。

## 设计目标

- 将锻造规则拆分为图纸、材料、配方与品质等可独立维护的配置单元。
- 支持原版物品与第三方物品系统的统一接入。
- 为服主提供可持续维护的 YAML 配置结构，而不是硬编码逻辑。
- 直接复用 CoreLib 的共享 YAML 工具，统一版本同步与嵌套合并。
- 通过图形界面降低使用门槛，同时保留足够的扩展空间。

## 功能范围

| 功能域   | 说明                                 |
| -------- | ------------------------------------ |
| 图纸系统 | 定义可用锻造蓝图、分类与前置条件     |
| 材料系统 | 定义材料来源、属性贡献与消耗规则     |
| 配方系统 | 组织输入输出关系、校验条件与产物逻辑 |
| 品质系统 | 控制品质区间、概率规则与保底机制     |
| GUI      | 提供锻造界面与配方图鉴界面           |
| 玩家数据 | 维护玩家锻造记录与相关持久化数据     |

## 技术基线

| 项目     | 说明                                    |
| -------- | --------------------------------------- |
| 运行环境 | Paper 1.21+                             |
| 开发语言 | Java 21                                 |
| 核心依赖 | Emaki CoreLib                           |
| 可选集成 | NeigeItems、CraftEngine、PlaceholderAPI |
| 配置方式 | YAML（嵌套结构 + 版本同步）             |

## 模块结构

```text
emaki.jiuwu.craft.forge
├── config
├── loader
├── model
└── service
```

其中：

- `loader` 负责配置与数据加载。
- `model` 定义锻造流程中的核心数据对象。
- `service` 承担业务逻辑、GUI 协调与运行时服务。

## 依赖关系

```text
Emaki Forge
    ├── Emaki CoreLib
    ├── NeigeItems      (optional)
    ├── CraftEngine     (optional)
    └── PlaceholderAPI  (optional)
```

## 适用场景

- MMO、RPG 或长期生存服务器中的装备成长系统。
- 需要通过配置扩展锻造内容的生产型玩法。
- 需要对接第三方物品插件的自定义装备产出链路。

## 部署说明

1. 先安装并验证 `Emaki_CoreLib`。
2. 将 `Emaki_Forge-<version>.jar` 放入服务器 `plugins/` 目录。
3. 首次启动后检查默认配置、语言文件、图纸、材料与配方目录。
4. 根据运营需求调整图纸、材料、配方与品质配置。

## 后续阅读

- [安装指南](Emaki_Forge-安装指南)
- [图纸系统](Emaki_Forge-图纸系统)
- [材料系统](Emaki_Forge-材料系统)
- [配方系统](Emaki_Forge-配方系统)
- [品质系统](Emaki_Forge-品质系统)
- [API 接口文档](Emaki_Forge-API接口文档)

## 默认目录结构

```text
plugins/Emaki_Forge/
├── blueprints/                # 图纸配置目录
│   ├── universal_blueprint.yml
│   └── weapon_sword.yml
├── materials/                 # 材料配置目录
│   ├── iron_essence.yml
│   └── flame_crystal.yml
├── recipes/                   # 配方配置目录
│   └── flame_sword.yml
└── gui/                       # GUI模板目录
    ├── forge_gui.yml
    └── recipe_book.yml
```

---

## 命令与权限

### 命令列表

| 命令                      | 说明           | 权限                |
| ------------------------- | -------------- | ------------------- |
| `/emakiforge`             | 打开通用锻造台 | `emakiforge.use`    |
| `/emakiforge forge`       | 打开通用锻造台 | `emakiforge.use`    |
| `/emakiforge book`        | 打开配方图鉴   | `emakiforge.book`   |
| `/emakiforge reload`      | 重载配置文件   | `emakiforge.reload` |
| `/emakiforge debug`       | 切换调试模式   | `emakiforge.debug`  |
| `/emakiforge list <type>` | 列出配置项     | `emakiforge.admin`  |
| `/emakiforge help`        | 显示帮助信息   | -                   |

### 权限节点

| 权限                | 默认 | 说明         |
| ------------------- | ---- | ------------ |
| `emakiforge.use`    | true | 使用锻造台   |
| `emakiforge.book`   | true | 查看配方图鉴 |
| `emakiforge.reload` | op   | 重载配置     |
| `emakiforge.debug`  | op   | 切换调试模式 |
| `emakiforge.admin`  | op   | 管理员权限   |

---

## 版本兼容性

| Emaki Forge | CoreLib | Paper API | Minecraft |
| ----------- | ------- | --------- | --------- |
| 1.4.0       | 1.4.0+  | 1.21+     | 1.21+     |

---

## 支持与反馈

- **作者**：JiuWu
- **项目地址**：Emaki Plugin Series
- **问题反馈**：请通过项目 Issue 提交

---

## 下一步

- [安装指南](Emaki_Forge-安装指南) - 详细的安装与配置说明
- [图纸系统](Emaki_Forge-图纸系统) - 了解图纸配置
- [材料系统](Emaki_Forge-材料系统) - 学习材料配置
- [配方系统](Emaki_Forge-配方系统) - 掌握配方创建
- [品质系统](Emaki_Forge-品质系统) - 配置品质机制
- [API文档](Emaki_Forge-API接口文档) - 开发者接口参考
