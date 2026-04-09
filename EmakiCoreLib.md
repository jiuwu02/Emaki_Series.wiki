# EmakiCoreLib

EmakiCoreLib 是整个套件的基础功能库。它本身不提供玩家功能，而是为其他模块提供统一的基础能力。

## 基本信息

| 项目     | 说明                               |
| -------- | ---------------------------------- |
| 插件名   | EmakiCoreLib                       |
| 版本     | 2.3.0                              |
| 必需依赖 | 无                                 |
| 可选依赖 | Vault、CoinsEngine、PlaceholderAPI |

## 主要功能

- **动作系统** - 通过 YAML 配置定义各种行为（消息、经济、物品、指令等）
- **GUI 系统** - 统一的图形界面框架，支持模板化配置
- **物品源系统** - 统一识别和创建来自不同来源的物品
- **物品装配** - 稳定地组合和重建物品的各个层（名称、Lore、属性等）
- **经济集成** - 支持 Vault 和 CoinsEngine 多种经济后端
- **占位符系统** - 内置变量解析和 PlaceholderAPI 集成
- **异步任务** - 后台任务调度和性能监控

## 文档导航

**安装与配置：**
- [安装指南](EmakiCoreLib-Installation)

**核心功能：**
- [动作系统](./EmakiCoreLib-Action-System.md) - 配置动作和执行流程
- [GUI 系统](EmakiCoreLib-GUI-System) - 创建和管理图形界面
- [物品源](EmakiCoreLib-Item-Sources) - 物品来源配置
- [物品装配](./EmakiCoreLib-Item-Assembly.md) - 物品层叠和重建
- [经济与占位符](EmakiCoreLib-Economy-and-Placeholders) - 经济和变量系统
- [异步与监控](EmakiCoreLib-Async-and-Monitoring) - 性能相关功能

**开发相关：**
- [API 文档](EmakiCoreLib-API)

**帮助：**
- [常见问题](EmakiCoreLib-FAQ)

## 配置文件说明

插件数据目录下会生成：

| 文件         | 用途                         |
| ------------ | ---------------------------- |
| `config.yml` | 主配置文件（包含动作模板等） |
| `lang/`      | 语言文件目录                 |

## 快速上手

EmakiCoreLib 主要是为其他模块提供支持，通常不需要单独配置。但如果你要使用它的动作系统，可以：

1. 打开 `config.yml`
2. 在 `action.templates` 节点下定义动作模板
3. 在其他插件的配置中引用这些模板

示例动作模板：
```yaml
action:
  templates:
    common_reward:
      - 'sendmessage text="<green>恭喜获得奖励!</green>"'
      - "givemoney amount=100"
      - "playsound sound=minecraft:entity.player.levelup"
```

## 内置动作

系统内置了 27 个动作，包括：

- **消息类** - 发送聊天消息、标题、ActionBar
- **经济类** - 给予/扣除/设置货币
- **物品类** - 创建、编辑、发送物品
- **状态类** - 治疗、伤害、传送、药水效果
- **指令类** - 以不同身份执行指令
- **表现类** - 播放声音、生成粒子

详细说明请查看 [动作系统文档](./EmakiCoreLib-Action-System.md)。
