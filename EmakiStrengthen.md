# EmakiStrengthen

EmakiStrengthen 是 Emaki 插件套件中的 **装备强化与后期成长系统 v3.0.0**。它提供了完整的装备强化流程，包括星级成长、成功率计算、失败惩罚、保护机制以及图形化 GUI 界面。

## 基本信息

| 项目     | 说明                                              |
| -------- | ------------------------------------------------- |
| 插件名   | EmakiStrengthen                                   |
| 主命令   | `/emakistrengthen`（别名：`/estrengthen`、`/es`） |
| 版本     | **3.0.0**                                         |
| 必需依赖 | EmakiCoreLib 3.0.0                                |
| 可选依赖 | EmakiAttribute（PDC 属性读取）、PlaceholderAPI    |
| API      | Spigot 1.21.11 / Adventure 4.26.1                 |

## 系统架构概览

```mermaid
graph TB
    subgraph 输入层["输入层"]
        PLAYER["玩家操作"]
        ITEM["待强化装备"]
        RECIPE["强化配方<br/>StrengthenRecipe"]
        MATERIAL["强化材料<br/>AttemptMaterial"]
    end

    subgraph 处理层["核心处理层"]
        RESOLVE["配方解析<br/>RecipeResolver"]
        CHANCE["成功率计算<br/>ChanceCalculator"]
        ATTEMPT["强化尝试<br/>AttemptService"]
        ECON["经济系统<br/>EconomyService"]
    end

    subgraph 输出层["输出与集成"]
        RESULT["结果判定<br/>Success/Failure"]
        SNAPSHOT["快照构建<br/>SnapshotBuilder"]
        ACTION["动作链<br/>ActionCoordinator"]
        GUI["GUI 界面<br/>StrengthenGuiService"]
        PDC["PDC 属性读取<br/>PdcAttributeGateway"]
        API["公开 API<br/>EmakiStrengthenApi"]
    end

    PLAYER --> GUI
    ITEM --> RESOLVE
    RECIPE --> RESOLVE
    MATERIAL --> ECON

    RESOLVE --> CHANCE
    CHANCE --> ATTEMPT
    ECON --> ATTEMPT

    ATTEMPT --> RESULT
    RESULT --> SNAPSHOT
    RESULT --> ACTION

    SNAPSHOT --> GUI
    ITEM --> PDC
    API --> RESOLVE
```

## 主要功能模块

### ⬆️ 强化系统 (Strengthening System)

完整的装备强化框架：

- **等级成长** - 可配置的强化等级上限（默认 20 级）
- **成功率公式** - 基础成功率 + 等级递减 + 最低保底
- **失败惩罚** - 多种失败处理模式（降级/销毁/重置）
- **保护机制** - 消耗保护道具避免失败惩罚
- **锻印累积** - 失败后提升后续成功率（可选机制）
- **条件检查** - 表达式驱动的强化前置条件

#### 成功率公式

```yaml
default_success_rate:
  base: 100              # 基础成功率（%）
  decay_per_level: 5     # 每级递减率（%）
  minimum: 5             # 最低成功率（%）
```

**计算示例：**
- Level 1: `100 - 5×0 = 100%`
- Level 5: `100 - 5×5 = 75%`
- Level 10: `100 - 5×10 = 50%`
- Level 19: `100 - 5×19 = 5%`（触及最低保底）

详见 [强化系统文档](./EmakiStrengthen-Strengthening-System.md)

### 📜 强化配方 (Strengthen Recipes)

灵活的配方定义系统：

- **自动匹配** - 根据物品槽位、来源、Lore 自动匹配配方
- **材料需求** - 支持多种物品源（CoreLib 提供）
- **经济消耗** - 配置每次强化的货币成本
- **等级限制** - 每个配方独立的 max_level
- **成功/失败动作** - 可配置的事件响应链
- **属性加成** - 每级成长的属性数值配置

**默认包含 6 个示例配方：**

| 配方名            | 适用类型   | 主要属性加成方向               |
| ----------------- | ---------- | ------------------------------ |
| weapon_physical   | 物理武器   | physical_attack, physical_crit |
| weapon_spell      | 法术武器   | spell_attack, spell_crit       |
| weapon_projectile | 投射物武器 | projectile_attack              |
| armor_guard       | 防具       | physical_defense, health       |
| offhand_focus     | 副手物品   | spell_damage_bonus, mana       |
| generic_visual    | 通用视觉类 | 自定义 Lore 展示               |

详见 [强化配方文档](./EmakiStrengthen-Recipes.md)

### 🔄 强化流程 (Workflow)

完整的强化生命周期：

```mermaid
sequenceDiagram
    participant Player as 玩家
    participant GUI as 强化界面
    participant Resolver as 配方解析器
    participant Chance as 成功率计算
    participant Attempt as 强化执行
    participant Econ as 经济系统
    participant Result as 结果处理

    Player->>GUI: 打开强化界面
    Player->>GUI: 放入装备和材料
    GUI->>Resolver: 解析匹配的配方
    Resolver->>Chance: 计算当前等级成功率
    Chance-->>GUI: 显示预览信息
    Player->>GUI: 点击确认

    GUI->>Econ: 扣除材料和经济
    Econ->>Attempt: 发起强化尝试
    Attempt->>Attempt: 随机判定成功/失败

    alt 成功
        Attempt->>Result: 等级+1，应用属性加成
        Result->>Player: 显示成功效果
    else 失败
        Attempt->>Result: 应用失败惩罚
        Result->>Player: 显示失败提示
    end
```

详见 [强化流程文档](./EmakiStrengthen-Workflow.md)

### 🛡️ 保护机制 (Protection System)

失败时的安全保障：

```yaml
protection:
  enabled: true                    # 是否启用保护
  item: "minecraft:nether_star"   # 保护物品
  cost: 1                          # 消耗数量
  condition: "above_level"         # 触发条件
  threshold: 10                    # 等级阈值
```

- 仅在**等级 > 10** 时才需要保护道具
- 消耗 **1 个下界星** 避免失败惩罚
- 保护道具在判定**失败后**才消耗

### 🔌 属性集成 (Attribute Integration)

通过 **ReflectivePdcAttributeGateway** 软依赖 EmakiAttribute：

- **可选功能** - 未安装 EmakiAttribute 时自动禁用
- **属性读取** - 从装备 PDC 中读取现有属性数据
- **属性叠加** - 强化时在原有属性基础上叠加新属性
- **源注册** - 使用 `strengthen` 作为属性来源 ID

> [!NOTE] 注意
> 从 v3.0.0 开始，EmakiStrengthen **不再硬依赖** EmakiAttribute 和 EmakiForge。只有在需要读写属性数据时才需要安装对应插件。

### 🔓 公开 API (Public API)

v3.0.0 新增完整的开发者接口：

- **EmakiStrengthenApi** - Bukkit Service 注册的公开接口
- **编程式强化** - 允许其他插件触发强化操作
- **状态查询** - 查询装备的当前强化等级
- **事件扩展** - 自定义强化前后的钩子逻辑

详见 [API 文档](./EmakiStrengthen-API.md)

## 文档导航

**安装与配置：**
- [安装指南](./EmakiStrengthen-Installation.md)
- [命令与权限](./EmakiStrengthen-Commands-and-Permissions.md)

**核心功能：**
- [强化系统](./EmakiStrengthen-Strengthening-System.md)
- [强化配方](./EmakiStrengthen-Recipes.md)
- [强化流程](./EmakiStrengthen-Workflow.md)

**开发相关：**
- [API 文档](./EmakiStrengthen-API.md)

**帮助：**
- [常见问题](./EmakiStrengthen-FAQ.md)

## 配置文件结构

插件数据目录 `plugins/EmakiStrengthen/` 下会生成：

```
EmakiStrengthen/
├── config.yml                     # 主配置文件
│   ├── language                   # 语言设置
│   ├── release_default_data       # 是否释放默认数据
│   ├── global_max_level          # 全局强化上限
│   ├── default_success_rate      # 默认成功率配置
│   ├── default_failure_penalty    # 默认失败惩罚
│   ├── protection                 # 保护机制配置
│   ├── number_format              # 数值格式化
│   ├── permission                 # 权限配置
│   └── condition                  # 条件配置
├── recipes/                       # 强化配方目录
│   ├── weapon_physical.yml       # 物理武器配方
│   ├── weapon_spell.yml          # 法术武器配方
│   ├── weapon_projectile.yml     # 投射物武器配方
│   ├── armor_guard.yml           # 防具配方
│   ├── offhand_focus.yml         # 副手物品配方
│   └── generic_visual.yml        # 通用配方
├── gui/
│   └── strengthen_gui.yml        # 强化界面模板
└── lang/
    └── zh_CN.yml                 # 中文语言包
```

## 快速上手

### 1. 安装并启动插件

确保 `EmakiCoreLib-3.0.0.jar` 已安装，然后放入 `EmakiStrengthen-3.0.0.jar` 并重启服务器。

### 2. 打开强化界面

```bash
/emakistrengthen open   # 或 /estrengthen open, /es open
```

### 3. 进行首次强化

1. 在 GUI 中放入待强化的装备
2. 放入配方要求的强化材料
3. （可选）放入保护道具（如需要）
4. 查看预览：显示成功率、属性加成、失败惩罚等
5. 点击确认开始强化
6. 等待结果判定，获得强化后的装备

### 4. 管理员操作

```bash
/emakistrengthen reload     # 重载配置
/emakistrengthen refresh    # 刷新玩家数据
```

### 5. 与锻造系统的配合

如果装备已经经过 EmakiForge 锻造（带有 `forge` 层），强化系统会在其上继续叠加 `strengthen` 层，两者互不冲突。

## v3.0.0 更新亮点

### 🆕 新增功能

- **Adventure API 集成** - 富文本支持
- **公开 API 接口** - 完整的 Bukkit Service API
- **增强的成功率公式** - 更灵活的配置选项
- **保护机制完善** - 条件触发的保护道具消耗
- **PDC 属性网关** - 通过反射软依赖 EmakiAttribute

### 🔧 改进优化

- **Spigot API 升级至 1.21.11**
- **配方模型重构** - Replace 模型统一
- **性能优化** - 异步处理改进
- **用户体验** - 更清晰的预览信息和反馈

### ⚠️ 架构变更

- **移除对 EmakiAttribute 的硬依赖** - 改为可选软依赖
- **移除对 EmakiForge 的硬依赖** - 改为可选软依赖
- **移除旧版 skill_* 属性** - 统一使用标准属性 ID

---

> 💡 **提示**: EmakiStrengthen 可以完全独立工作。如果你不需要属性系统集成，可以只安装 CoreLib + Strengthen。强化系统会正常运作，只是不会读写属性数据。
