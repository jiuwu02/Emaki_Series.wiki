# EmakiCoreLib

EmakiCoreLib 是整个 Emaki 插件套件的基础功能库 v3.0.0。它本身不直接提供面向玩家的功能，而是为其他模块（EmakiAttribute、EmakiForge、EmakiStrengthen）提供统一的基础能力。

## 基本信息

| 项目     | 说明                                       |
| -------- | ------------------------------------------ |
| 插件名   | EmakiCoreLib                               |
| 版本     | **3.0.0**                                  |
| 必需依赖 | 无                                         |
| 可选依赖 | Vault、CoinsEngine、PlaceholderAPI、MMOItems 等 |
| API      | Spigot 1.21.11 / Adventure 4.26.1          |

## 主要功能模块

```mermaid
graph TB
    subgraph 核心能力层["核心能力层"]
        ACTION["动作系统<br/>Action System"]
        GUI["GUI 系统<br/>GUI Framework"]
        ASSEMBLY["物品装配<br/>Item Assembly"]
        SOURCE["物品源系统<br/>Item Sources"]
    end

    subgraph 扩展服务层["扩展服务层"]
        ECON["经济桥接<br/>Economy Bridge"]
        PAPI["占位符系统<br/>Placeholder System"]
        EXPR["表达式引擎<br/>Expression Engine"]
    end

    subgraph 基础设施层["基础设施层"]
        ASYNC["异步调度<br/>Async Scheduler"]
        MONITOR["性能监控<br/>Performance Monitor"]
        PDC["PDC 服务<br/>PDC Service"]
    end

    ACTION --> ASYNC
    GUI --> ACTION
    ASSEMBLY --> SOURCE
    ECON --> PAPI
```

### 动作系统 (Action System)

通过 YAML 配置定义各种行为，支持：

- **消息类** - 发送聊天消息、标题、ActionBar
- **经济类** - 给予/扣除/设置货币（Vault/CoinsEngine）
- **物品类** - 创建、编辑、发送物品
- **状态类** - 治疗、伤害、传送、药水效果
- **指令类** - 以不同身份执行控制台/OP/玩家指令
- **表现类** - 播放声音、生成粒子
- **模板系统** - 可复用的动作序列模板

**内置 27+ 个动作类型**，详见 [动作系统文档](./EmakiCoreLib-Action-System.md)

### GUI 系统 (GUI Framework)

统一的图形界面框架，特性包括：

- **模板化配置** - YAML 定义 GUI 布局和交互逻辑
- **点击事件处理** - 支持左键、右键、Shift 点击等
- **动态内容渲染** - 支持条件显示和动态槽位
- **声音反馈** - 内置点击音效配置
- **会话管理** - 完整的 GUI 会话生命周期管理

详见 [GUI 系统文档](./EmakiCoreLib-GUI-System.md)

### 物品源系统 (Item Sources)

统一识别和创建来自不同来源的物品，v3.0.0 支持 **6 种物品源**：

| 物品源           | 标识符前缀     | 依赖插件       | 状态   |
| ---------------- | -------------- | -------------- | ------ |
| 原版物品         | `minecraft:`   | 无             | ✅ 内置 |
| MMOItems         | `mmoi:`        | MMOItems       | ✅ 内置 |
| ItemsAdder       | `ia:` / `ia-no:` | ItemsAdder   | ✅ 内置 |
| Nexo             | `nexo:`        | Nexo           | ✅ 内置 |
| NeigeItems       | `ni:`          | NeigeItems     | ✅ 内置 |
| CraftEngine      | `ce:`          | CraftEngine    | ✅ 内置 |

详见 [物品源文档](./EmakiCoreLib-Item-Sources.md)

### 物品装配引擎 (Item Assembly)

稳定地组合和重建物品的各个层：

- **命名空间管理** - 模块化的属性命名空间隔离
- **Lore 操作** - 搜索、插入、替换 Lore 行
- **展示编译器** - 将统计数据转换为可读文本
- **快照机制** - 物品状态的序列化与反序列化
- **多层编解码器** - 支持自定义物品层格式

详见 [物品装配文档](./EmakiCoreLib-Item-Assembly.md)

### 经济与占位符

- **多后端经济** - 统一接口支持 Vault 和 CoinsEngine
- **占位符解析** - 内置变量 + PlaceholderAPI 集成
- **表达式计算** - 基于 exp4j 的数学表达式引擎

详见 [经济与占位符文档](./EmakiCoreLib-Economy-and-Placeholders.md) 和 [表达式引擎文档](./EmakiCoreLib-Expression.md)

### 异步与监控

- **异步任务调度** - 后台线程池管理
- **文件异步 I/O** - 非阻塞配置文件读写
- **性能监控** - 操作耗时统计与报告
- **缓存管理** - 智能缓存策略

详见 [异步与监控文档](./EmakiCoreLib-Async-and-Monitoring.md)

## 文档导航

**安装与配置：**
- [安装指南](./EmakiCoreLib-Installation.md)

**核心功能：**
- [动作系统](./EmakiCoreLib-Action-System.md)
- [GUI 系统](./EmakiCoreLib-GUI-System.md)
- [物品源系统](./EmakiCoreLib-Item-Sources.md)
- [物品装配](./EmakiCoreLib-Item-Assembly.md)
- [经济与占位符](./EmakiCoreLib-Economy-and-Placeholders.md)
- [表达式引擎](./EmakiCoreLib-Expression.md)
- [异步与监控](./EmakiCoreLib-Async-and-Monitoring.md)

**参考文档：**
- [内置占位符](./EmakiCoreLib-Placeholders.md)

**开发相关：**
- [API 文档](./EmakiCoreLib-API.md)

**帮助：**
- [常见问题](./EmakiCoreLib-FAQ.md)

## 配置文件结构

插件数据目录 `plugins/EmakiCoreLib/` 下会生成：

```
EmakiCoreLib/
├── config.yml          # 主配置文件
│   ├── text            # 文本显示配置
│   ├── item_source     # 物品源配置
│   ├── gui             # GUI 默认配置
│   └── action          # 动作系统配置（含模板）
└── lang/
    └── zh_CN.yml       # 中文语言包
```

## 快速上手示例

### 配置动作模板

在 `config.yml` 中定义可复用的动作序列：

```yaml
action:
  debug: false
  templates:
    forge_success_common:
      - 'sendmessage text="<green>成功获得 %forge_result_item_name%</green>"'
      - '@delay=10t playsound sound=minecraft:entity.experience_orb.pickup volume=0.8 pitch=1.2'
```

### 在其他插件中引用

其他 Emaki 插件的配方或事件可以通过 `@template=名称` 引用这些模板。

## v3.0.0 更新亮点

### 🆕 新增功能

- **Adventure API 全面集成** - 富文本渲染、组件序列化
- **新增物品源支持** - ItemsAdder、Nexo、NeigeItems、CraftEngine
- **增强的正则替换引擎** - 支持复杂的 Lore 操作模式
- **临时物品存储** - 动作链中的中间物品缓存

### 🔧 改进优化

- **Spigot API 升级至 1.21.11**
- **性能优化** - 异步文件服务、智能缓存
- **代码重构** - 服务注册表、依赖注入改进

### ⚠️ 破坏性变更

- 移除部分旧版别名兼容层（详见变更日志）

---

> 💡 **提示**: EmakiCoreLib 是所有其他 Emaki 插件的**硬依赖**，必须最先安装。如果你只需要基础的动作/GUI/物品处理能力，可以单独使用 CoreLib 而不安装其他模块。
