# EmakiForge

EmakiForge 是 Emaki 插件套件中的 **锻造系统 v3.0.0**。它提供了完整的装备锻造流程，包括材料投入、蓝图需求、品质随机、保底机制以及图形化 GUI 界面。

## 基本信息

| 项目     | 说明                                              |
| -------- | ------------------------------------------------- |
| 插件名   | EmakiForge                                        |
| 主命令   | `/emakiforge`（别名：`/eforge`、`/ef`）           |
| 版本     | **3.0.0**                                         |
| 必需依赖 | EmakiCoreLib 3.0.0                                |
| 可选依赖 | EmakiAttribute（PDC 属性写入）、PlaceholderAPI    |
| API      | Spigot 1.21.11 / Adventure 4.26.1                  |

## 系统架构概览

```mermaid
graph TB
    subgraph 输入层["输入层"]
        PLAYER["玩家操作"]
        RECIPE["配方定义<br/>Recipe"]
        MATERIAL["材料系统<br/>Material"]
        BLUEPRINT["蓝图系统<br/>Blueprint"]
    end

    subgraph 处理层["核心处理层"]
        MATCH["配方匹配<br/>RecipeMatchingService"]
        QUALITY["品质计算<br/>QualityCalculationService"]
        FORGE["锻造执行<br/>ForgeExecutionService"]
        ASSEMBLY["物品装配<br/>Assembly Engine"]
    end

    subgraph 输出层["输出与集成"]
        RESULT["成品产出<br/>ForgeResultItemFactory"]
        GUI["GUI 界面<br/>ForgeGuiService"]
        PDC["PDC 属性写入<br/>PdcAttributeWriter"]
        ACTION["动作链<br/>Action Coordinator"]
        BOOK["配方图鉴<br/>RecipeBookGuiService"]
    end

    PLAYER --> GUI
    RECIPE --> MATCH
    MATERIAL --> MATCH
    BLUEPRINT --> MATCH

    MATCH --> QUALITY
    QUALITY --> FORGE
    FORGE --> ASSEMBLY
    ASSEMBLY --> RESULT

    RESULT --> GUI
    RESULT --> PDC
    RESULT --> ACTION
    RECIPE --> BOOK
```

## 主要功能模块

### 🔨 配方系统 (Recipe System)

灵活的锻造配方定义框架：

- **Replace 模型** - 基于物品替换的锻造逻辑
- **材料需求** - 支持多种物品源（原版/MMOItems/ItemsAdder 等）
- **蓝图需求** - 可选的蓝图消耗机制
- **容量管理** - 材料堆叠和数量验证
- **条件表达式** - 自定义锻造前置条件
- **成功/失败动作链** - 可配置的事件响应

详见 [配方系统文档](./EmakiForge-Recipes.md)

### 📦 材料与蓝图 (Materials & Blueprints)

资源管理系统：

- **材料定义** - 物品标识符、数量、显示名称
- **蓝图定义** - 稀有度、解锁条件、消耗规则
- **物品源支持** - 6 种内置物品源（CoreLib 提供）
- **验证服务** - 材料合法性检查

详见 [材料与蓝图文档](./EmakiForge-Materials-and-Blueprints.md)

### ⭐ 品质系统 (Quality System)

v3.0.0 核心特性，包含：

#### 品质等级池

默认 **6 个品质等级**（可自定义）：

| 品质   | 权重 | 出现概率（约） | 数值倍率 | 特殊效果                     |
| ------ | ---- | -------------- | -------- | ---------------------------- |
| 平庸   | 60   | ~58%           | 1.0x     | 无                           |
| 精良   | 30   | ~29%           | 1.05x    | 无                           |
| 有缺   | 10   | ~10%           | 0.95x    | 名称前缀 `<color:#733333>`   |
| 优质   | 5    | ~5%            | 1.1x     | 名称前缀 `<color:#00FF00>`   |
| 无暇   | 2    | ~2%            | 1.15x    | 名称前缀 + 全服广播          |
| 完美   | 1    | ~1%            | 1.2x     | 名称前缀 + 全服广播          |

#### 保底机制 (Guarantee System)

```yaml
quality:
  guarantee:
    enabled: true        # 是否启用保底
    threshold: 60         # 连续锻造多少次后触发
    minimum: "无暇"       # 保底最低品质
```

- 连续 **60 次**未获得高品质后触发保底
- 保证最低获得 **无暇** 品质
- 触发后计数器重置

#### 品质对物品的影响

- **名称修改** - 自动添加品质前缀（支持 MiniMessage 颜色）
- **数值加成** - `stat_contribution` 乘以品质倍率
- **特殊动作** - 高品质可触发广播消息等事件

详见 [品质系统文档](./EmakiForge-Quality-System.md)

### 🖥️ GUI 系统 (GUI System)

完整的图形界面框架：

- **锻造界面** - 材料投入槽位、预览区域、确认按钮
- **配方图鉴** - 已解锁配方的浏览界面
- **编辑器界面** - 管理员在游戏中编辑配置（需权限）
- **模板化配置** - YAML 定义 GUI 布局和交互
- **动态渲染** - 根据状态实时更新槽位内容

详见 [GUI 模板文档](./EmakiForge-GUI-Templates.md)

### 🔧 锻造流程 (Workflow)

完整的锻造生命周期：

```mermaid
stateDiagram-v2
    [*] --> Idle: 玩家打开 GUI
    Idle --> MaterialCheck: 选择配方
    MaterialCheck --> BlueprintCheck: 材料充足
    BlueprintCheck --> QualityRoll: 蓝图满足
    QualityRoll --> Success: 品质判定通过
    QualityRoll --> Failure: 品质判定失败（如有失败处理）

    Success --> Assembly: 执行成功动作链
    Assembly --> ResultBuild: 物品装配
    ResultBuild --> AttributeWrite: 写入 PDC 属性（可选）
    AttributeWrite --> Delivery: 交付给玩家
    Delivery --> [*]

    Failure --> Penalty: 执行失败惩罚（如配置）
    Penalty --> [*]

    MaterialCheck --> Idle: 材料不足（提示）
    BlueprintCheck --> Idle: 蓝图不满足（提示）
```

详见 [锻造流程文档](./EmakiForge-Workflow.md)

### 🔌 属性集成 (Attribute Integration)

通过 **ReflectivePdcAttributeGateway** 软依赖 EmakiAttribute：

- **可选功能** - 未安装 EmakiAttribute 时自动禁用
- **属性写入** - 锻造完成后将属性数据写入物品 PDC
- **源注册** - 使用 `forge` 作为属性来源 ID
- **无缝对接** - 与 EmakiAttribute 的属性系统完全兼容

> [!NOTE] 注意
> 从 v3.0.0 开始，EmakiForge **不再硬依赖** EmakiAttribute。只有在需要将属性数据写入锻造成品时才需要安装 EmakiAttribute。

### 📊 编辑器系统 (Editor System)

管理员在游戏中直接编辑配置：

- **GUI 编辑器** - 可视化编辑配方、材料、蓝图
- **实时预览** - 修改即时生效（需 reload）
- **权限控制** - 细粒度的编辑权限管理
- **删除保护** - 防止误删重要配置

详见 [命令与权限文档](./EmakiForge-Commands-and-Permissions.md)

## 文档导航

**安装与配置：**
- [安装指南](./EmakiForge-Installation.md)
- [命令与权限](./EmakiForge-Commands-and-Permissions.md)

**核心功能：**
- [配方系统](./EmakiForge-Recipes.md)
- [材料与蓝图](./EmakiForge-Materials-and-Blueprints.md)
- [品质系统](./EmakiForge-Quality-System.md)
- [GUI 模板](./EmakiForge-GUI-Templates.md)
- [锻造流程](./EmakiForge-Workflow.md)

**参考文档：**
- [上下文占位符](./EmakiForge-Placeholders.md)

**开发相关：**
- [API 文档](./EmakiForge-API.md)

**帮助：**
- [常见问题](./EmakiForge-FAQ.md)

## 配置文件结构

插件数据目录 `plugins/EmakiForge/` 下会生成：

```
EmakiForge/
├── config.yml                 # 主配置文件
│   ├── language               # 语言设置
│   ├── release_default_data   # 是否释放默认数据
│   └── quality                # 品质系统配置
│       ├── tiers              # 品质等级定义
│       ├── default_tier       # 默认品质
│       ├── guarantee          # 保底机制
│       └── item_meta          # 品质对物品的影响
├── recipes/                   # 配方定义目录
│   └── flame_sword.yml       # 示例配方
├── gui/                       # GUI 模板目录
│   ├── forge_gui.yml         # 锻造界面
│   ├── recipe_book.yml       # 配方图鉴
│   └── editor_gui.yml        # 编辑器界面
├── lang/
│   └── zh_CN.yml             # 中文语言包
└── data/                      # 运行时数据（自动生成）
    └── players/              # 玩家数据（保底计数等）
```

## 快速上手

### 1. 安装并启动插件

确保 `EmakiCoreLib-3.0.0.jar` 已安装，然后放入 `EmakiForge-3.0.0.jar` 并重启服务器。

### 2. 打开锻造界面

```bash
/emakiforge        # 或 /eforge, /ef
```

### 3. 进行首次锻造

1. 在 GUI 中选择一个配方（如烈焰之剑）
2. 将所需材料放入材料槽
3. 如需蓝图，放入蓝图槽
4. 点击确认按钮开始锻造
5. 等待品质判定，获得成品

### 4. 查看配方图鉴

```bash
/emakiforge book   # 打开已解锁的配方图鉴
```

### 5. 管理员操作

```bash
/emakiforge reload     # 重载配置
/emakiforge editor     # 打开编辑器（需权限）
```

## v3.0.0 更新亮点

### 🆕 新增功能

- **Adventure API 集成** - 富文本品质前缀、悬停展示
- **增强的品质系统** - 6级品质 + 保底机制 + 特殊动作
- **GUI 编辑器** - 游戏内可视化配置编辑
- **配方图鉴** - 玩家已解锁配方浏览界面
- **PDC 属性网关** - 通过反射软依赖 EmakiAttribute

### 🔧 改进优化

- **Spigot API 升级至 1.21.11**
- **配方模型重构** - Replace 模型替代旧版逻辑
- **性能优化** - 异步装配、缓存改进
- **用户体验** - 更流畅的 GUI 交互反馈

### ⚠️ 架构变更

- **移除对 EmakiAttribute 的硬依赖** - 改为可选软依赖
- **物品源能力收敛** - 完全委托给 CoreLib ItemSourceService

---

> 💡 **提示**: EmakiForge 可以独立于 EmakiAttribute 工作。如果你不需要在锻造成品上写入属性数据，可以只安装 CoreLib + Forge。
