# 安装指南

本章节将指导您完成 EmakiForge 的安装与基础配置。

## 环境要求

### 服务端要求

| 项目       | 要求               |
| ---------- | ------------------ |
| 服务端类型 | Paper 或其分支     |
| 服务端版本 | 1.21 或更高版本    |
| Java版本   | Java 21 或更高版本 |

### 依赖插件

| 插件           | 必需性   | 说明             |
| -------------- | -------- | ---------------- |
| EmakiCoreLib   | **必需** | 核心库，必须安装 |
| PlaceholderAPI | 推荐     | 提供变量解析支持 |
| MMOItems       | 可选     | 物品来源支持     |
| NeigeItems     | 可选     | 物品来源支持     |
| CraftEngine    | 可选     | 物品来源支持     |

## 安装步骤

### 第一步：安装 EmakiCoreLib

EmakiForge 依赖 EmakiCoreLib，请确保已正确安装。详见 [EmakiCoreLib 安装指南](EmakiCoreLib-Installation)。

### 第二步：安装 EmakiForge

将 `EmakiForge-x.x.x.jar` 文件放入服务器的 `plugins` 目录。

### 第三步：启动服务器

启动服务器后，插件会自动生成配置文件和默认数据。

### 第四步：验证安装

使用以下命令验证插件是否正确加载：

```
/plugins
```

确认列表中显示 `EmakiForge` 且为绿色。

### 第五步：测试功能

使用以下命令打开锻造界面：

```
/forge
```

## 配置文件结构

首次启动后，插件会在 `plugins/EmakiForge/` 目录下生成以下文件：

```
plugins/EmakiForge/
├── config.yml              # 主配置文件
├── recipes/                # 配方目录
│   └── flame_sword.yml
├── materials/              # 材料目录
│   ├── iron_essence.yml
│   └── flame_crystal.yml
├── blueprints/             # 蓝图目录
│   ├── universal_blueprint.yml
│   └── weapon_sword.yml
├── gui/                    # GUI模板目录
│   ├── forge_gui.yml
│   └── recipe_book.yml
├── player_data/            # 玩家数据目录
│   └── <uuid>.yml
└── lang/
    └── zh_CN.yml           # 语言文件
```

## 主配置文件

`config.yml` 包含插件的核心配置：

```yaml
config_version: "1.1"
language: "zh_CN"
release_default_data: true

# 品质系统配置
quality:
  tiers:
    - "平庸-60-1.0"
    - "精良-30-1.05"
    - "有缺-10-0.95"
    - "优质-5-1.1"
    - "无暇-2-1.15"
    - "完美-1-1.2"
  default_tier: "平庸"
  guarantee:
    enabled: true
    threshold: 60
    minimum: "无暇"

# 数值格式化
number_format:
  default: "0.##"
  integer: "0"
  percentage: "0.##%"

# 权限配置
permission:
  op_bypass: false

# 条件配置
condition:
  invalid_as_failure: true

# 历史记录配置
history:
  enabled: true
  auto_save: true
  save_interval: 6000

# 调试模式
debug: false
```

## 命令与权限

### 命令

| 命令            | 别名                 | 说明         |
| --------------- | -------------------- | ------------ |
| `/emakiforge`   | `/forge`, `/emforge` | 打开锻造界面 |
| `/forge book`   | -                    | 打开配方书   |
| `/forge reload` | -                    | 重载配置     |
| `/forge debug`  | -                    | 显示调试信息 |

### 权限

| 权限                     | 默认 | 说明             |
| ------------------------ | ---- | ---------------- |
| `emakiforge.use`         | true | 使用锻造台权限   |
| `emakiforge.book`        | true | 使用配方书权限   |
| `emakiforge.reload`      | op   | 重载配置权限     |
| `emakiforge.debug`       | op   | 调试命令权限     |
| `emakiforge.admin`       | op   | 管理员权限       |
| `emakiforge.recipe.<id>` | true | 特定配方使用权限 |

## 常见问题

### Q: 提示"EmakiCoreLib not found"

**原因**：未安装 EmakiCoreLib 或版本不兼容。

**解决方案**：
1. 确认已安装 EmakiCoreLib
2. 确认 EmakiCoreLib 版本兼容
3. 检查服务器日志中的错误信息

### Q: 配方不显示

**原因**：配方配置错误或缺少材料。

**解决方案**：
1. 检查 `recipes/` 目录下的配置文件
2. 确认材料ID正确
3. 检查物品来源插件是否正确配置

### Q: 锻造无反应

**原因**：材料不匹配或条件不满足。

**解决方案**：
1. 使用 `/forge debug` 查看详细信息
2. 检查配方条件配置
3. 确认材料数量和类型正确

### Q: 物品来源无法识别

**原因**：物品来源插件未安装或配置错误。

**解决方案**：
1. 确认已安装对应的物品插件（MMOItems/NeigeItems等）
2. 检查物品ID格式是否正确
3. 查看服务器日志中的错误信息

## 下一步

- [配置说明](EmakiForge-Configuration) - 详细了解各项配置参数
- [配方系统](EmakiForge-Recipe-System) - 学习创建锻造配方
- [材料系统](EmakiForge-Material-System) - 了解材料配置
- [蓝图系统](EmakiForge-Blueprint-System) - 蓝图设计说明
