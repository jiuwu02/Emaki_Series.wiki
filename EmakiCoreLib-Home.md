# EmakiCoreLib

EmakiCoreLib 是 Emaki Craft 插件系列的核心基础库，为 EmakiAttribute 和 EmakiForge 提供统一的底层服务与API支持。

## 概述

EmakiCoreLib 是一个功能完备的 Minecraft 插件开发框架，封装了常用的服务组件，包括：

- **动作系统 (Action System)** - 声明式动作执行引擎，支持条件判断、延迟执行、模板复用
- **GUI系统 (GUI System)** - 基于模板的界面框架，支持动态渲染与交互处理
- **物品来源 (Item Source)** - 统一的物品获取接口，整合多种物品插件
- **PDC服务 (PDC Service)** - 数据持久化与编解码工具
- **经济系统 (Economy)** - 多后端经济支持（Vault/CoinsEngine）
- **表达式引擎 (Expression Engine)** - 数学表达式计算
- **条件评估器 (Condition Evaluator)** - 条件判断系统

## 架构设计

```
EmakiCoreLib
├── action/                 # 动作系统
│   ├── Action.java         # 动作接口
│   ├── ActionExecutor.java # 动作执行器
│   ├── ActionRegistry.java # 动作注册表
│   └── builtin/            # 内置动作实现
├── gui/                    # GUI系统
│   ├── GuiService.java     # GUI服务
│   ├── GuiTemplate.java    # 模板定义
│   └── GuiSession.java     # 会话管理
├── item/                   # 物品来源系统
│   ├── ItemSource.java     # 物品来源接口
│   └── ItemSourceResolver.java
├── pdc/                    # PDC服务
│   ├── PdcService.java     # PDC操作服务
│   └── SnapshotCodec.java  # 快照编解码
├── economy/                # 经济系统
│   ├── EconomyManager.java
│   └── EconomyProvider.java
├── expression/             # 表达式引擎
│   └── ExpressionEngine.java
├── condition/              # 条件评估器
│   └── ConditionEvaluator.java
├── placeholder/            # 占位符系统
│   └── PlaceholderRegistry.java
└── assembly/               # 物品组装系统
    └── EmakiItemAssemblyService.java
```

## 核心模块

### 动作系统

动作系统是 EmakiCoreLib 最核心的模块，提供了一套声明式的动作执行框架。通过简单的文本配置即可执行复杂的游戏逻辑。

**基本语法**：
```yaml
action:
  - 'send_message text="<green>欢迎来到服务器!</green>"'
  - 'play_sound sound=minecraft:entity.player.levelup volume=1 pitch=1'
  - '@delay=20t give_money amount=100'
```

**主要特性**：
- 支持多种内置动作（消息、音效、传送、经济等）
- 支持条件判断与分支执行
- 支持延迟执行与异步调度
- 支持动作模板与复用
- 支持占位符变量替换

### GUI系统

GUI系统提供了基于YAML模板的界面构建方案，无需编写Java代码即可创建复杂的交互界面。

**模板示例**：
```yaml
title: "锻造台"
rows: 6
slots:
  - slot: 13
    item:
      material: DIAMOND_SWORD
      name: "<gold>锻造槽位</gold>"
    click:
      left:
        - 'send_message text="点击了锻造槽位"'
```

### 物品来源系统

物品来源系统统一了不同物品插件的获取方式，支持从多种来源获取物品。

**支持的来源类型**：
| 类型        | 前缀           | 示例                      |
| ----------- | -------------- | ------------------------- |
| 原版物品    | `minecraft:`   | `minecraft:diamond_sword` |
| MMOItems    | `mmoitems:`    | `mmoitems:SWORD_FLAME`    |
| NeigeItems  | `ni:`          | `ni:flame_sword`          |
| CraftEngine | `craftengine:` | `craftengine:custom_item` |

### PDC服务

PDC（Persistent Data Container）服务提供了类型安全的数据持久化方案。

**主要功能**：
- 分区管理，避免键冲突
- 快照编解码与恢复
- 数据签名与验证

## 与其他插件的关系

```
                    ┌─────────────────┐
                    │  EmakiCoreLib   │
                    │   (基础服务)     │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
    ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
    │EmakiAttribute│  │ EmakiForge  │  │ 其他插件... │
    │  (属性系统)  │  │ (锻造系统)  │  │             │
    └─────────────┘  └─────────────┘  └─────────────┘
```

EmakiCoreLib 作为基础库，不直接面向玩家提供功能，而是为上层插件提供：
- 统一的API接口
- 可复用的服务组件
- 标准化的配置解析
- 跨插件的集成能力

## 适用场景

EmakiCoreLib 适合以下场景：

1. **服务器开发者** - 使用 EmakiAttribute 和 EmakiForge 构建RPG服务器
2. **插件开发者** - 基于EmakiCoreLib开发新的插件模块
3. **配置编辑者** - 通过YAML配置定制服务器功能

## 下一步

- [安装指南](EmakiCoreLib-Installation) - 了解如何安装和配置
- [配置说明](EmakiCoreLib-Configuration) - 详细的配置参数说明
- [动作系统](EmakiCoreLib-Action-System) - 深入了解动作系统
- [GUI系统](EmakiCoreLib-GUI-System) - 学习界面开发
- [API参考](EmakiCoreLib-API-Reference) - 开发者集成指南
