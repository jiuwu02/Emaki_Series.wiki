# EmakiForge

EmakiForge 是一个功能丰富的 Minecraft 锻造系统插件，提供完整的物品锻造、品质评定和材料管理功能。

## 概述

EmakiForge 允许服务器创建自定义的锻造配方，玩家可以通过收集材料、使用蓝图来锻造强大的装备。插件支持品质系统、材料效果叠加、锻造容量等高级功能。

### 核心功能

- **配方系统** - 定义锻造配方，支持必需材料和可选材料
- **材料系统** - 定义锻造材料，支持属性贡献和Lore效果
- **蓝图系统** - 锻造蓝图作为配方解锁凭证
- **品质系统** - 锻造结果随机获得不同品质
- **锻造容量** - 限制单次锻造的材料数量
- **GUI界面** - 直观的锻造操作界面
- **配方书** - 浏览所有可用配方

## 架构设计

```
EmakiForge
├── loader/                     # 数据加载器
│   ├── RecipeLoader.java       # 配方加载器
│   ├── MaterialLoader.java     # 材料加载器
│   ├── BlueprintLoader.java    # 蓝图加载器
│   └── GuiTemplateLoader.java  # GUI模板加载器
├── model/                      # 数据模型
│   ├── Recipe.java             # 配方定义
│   ├── ForgeMaterial.java      # 材料定义
│   ├── Blueprint.java          # 蓝图定义
│   ├── ForgeResult.java        # 锻造结果
│   └── QualitySettings.java    # 品质设置
├── service/                    # 服务层
│   ├── ForgeService.java       # 锻造服务
│   ├── RecipeMatchingService.java
│   ├── QualityCalculationService.java
│   └── ForgeGuiService.java
└── config/                     # 配置管理
    └── AppConfig.java
```

## 锻造流程

```
玩家打开锻造台
      │
      ▼
┌─────────────┐
│  放入蓝图    │  ← 解锁可用配方
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  放入材料    │  ← 必需材料 + 可选材料
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  配方匹配    │  ← 检测材料是否满足配方要求
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  确认锻造    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  品质判定    │  ← 随机决定锻造品质
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  属性计算    │  ← 汇总材料属性贡献
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  生成成品    │
└──────┬──────┘
       │
       ▼
   交付玩家
```

## 品质系统

锻造结果会随机获得不同品质，品质影响最终属性：

| 品质 | 几率 | 属性系数 |
| ---- | ---- | -------- |
| 平庸 | 60%  | 1.0      |
| 精良 | 30%  | 1.05     |
| 有缺 | 10%  | 0.95     |
| 优质 | 5%   | 1.1      |
| 无暇 | 2%   | 1.15     |
| 完美 | 1%   | 1.2      |

### 保底机制

品质系统支持保底机制，连续失败一定次数后保证获得高品质：

```yaml
quality:
  guarantee:
    enabled: true
    threshold: 60    # 60次未出高品质后触发
    minimum: "无暇"  # 保底最低品质
```

## 材料系统

材料是锻造的核心，每种材料都有独特的效果：

### 材料属性

- **容量消耗** - 材料占用的锻造容量
- **优先级** - 材料效果的应用顺序
- **属性贡献** - 材料提供的属性加成
- **Lore效果** - 材料在成品Lore中的展示

### 材料示例

```yaml
id: "iron_essence"
display_name: "<white>铁精粹</white>"

capacity_cost:
  type: "constant"
  value: 5

effects:
  - type: "stat_contribution"
    stats:
      physical_damage:
        type: "constant"
        value: 5
      max_health:
        type: "constant"
        value: 2
```

## 与其他插件的关系

### 依赖关系

| 插件           | 必需性   | 说明         |
| -------------- | -------- | ------------ |
| EmakiCoreLib   | **必需** | 核心库       |
| PlaceholderAPI | 推荐     | 占位符支持   |
| MMOItems       | 可选     | 物品来源支持 |
| NeigeItems     | 可选     | 物品来源支持 |
| CraftEngine    | 可选     | 物品来源支持 |

### 物品来源支持

EmakiForge 支持从多种物品插件获取锻造材料和成品：

| 插件        | 前缀           | 示例                      |
| ----------- | -------------- | ------------------------- |
| 原版        | `minecraft:`   | `minecraft:diamond`       |
| MMOItems    | `mmoitems:`    | `mmoitems:MATERIAL_IRON`  |
| NeigeItems  | `ni:`          | `ni:iron_essence`         |
| CraftEngine | `craftengine:` | `craftengine:custom_item` |

## 快速开始

### 1. 安装插件

将 EmakiForge.jar 放入 plugins 目录，确保 EmakiCoreLib 已安装。

### 2. 配置配方

在 `recipes/` 目录下创建配方定义文件。

### 3. 配置材料

在 `materials/` 目录下创建材料定义文件。

### 4. 配置蓝图（可选）

在 `blueprints/` 目录下创建蓝图定义文件。

### 5. 开始锻造

玩家使用 `/forge` 命令打开锻造界面。

## 下一步

- [安装指南](EmakiForge-Installation) - 详细的安装步骤
- [配置说明](EmakiForge-Configuration) - 完整配置参数参考
- [配方系统](EmakiForge-Recipe-System) - 配方创建指南
- [材料系统](EmakiForge-Material-System) - 材料配置详解
- [蓝图系统](EmakiForge-Blueprint-System) - 蓝图设计说明
