# 配置说明

本文档详细介绍 EmakiForge 的所有配置项及其用法。

## 配置文件位置

```
plugins/EmakiForge/
├── config.yml              # 主配置文件
├── recipes/                # 配方目录
├── materials/              # 材料目录
├── blueprints/             # 蓝图目录
├── gui/                    # GUI模板目录
└── lang/                   # 语言文件
```

## 主配置文件 (config.yml)

### 完整配置示例

```yaml
config_version: "1.1"
language: "zh_CN"
release_default_data: true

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
  item_meta:
    enabled: true
    tiers:
      完美:
        name_modifications:
          - action: "prepend_prefix"
            value: "<color:#FFD700>[完美]</color>"
        action:
          - 'broadcast_message text="<color:#FFD700>%player_name%锻造出了一个完美品质的<show_item></color>"'

number_format:
  default: "0.##"
  integer: "0"
  percentage: "0.##%"

permission:
  op_bypass: false

condition:
  invalid_as_failure: true

history:
  enabled: true
  auto_save: true
  save_interval: 6000

debug: false
```

### 配置项详解

#### config_version

| 属性   | 值               |
| ------ | ---------------- |
| 类型   | String           |
| 默认值 | "1.1"            |
| 说明   | 配置文件版本标识 |

此值由插件内部使用，**请勿手动修改**。

---

#### language

| 属性   | 值       |
| ------ | -------- |
| 类型   | String   |
| 默认值 | zh_CN    |
| 说明   | 语言设置 |

对应 `lang/` 目录下的语言文件。

---

#### release_default_data

| 属性   | 值                   |
| ------ | -------------------- |
| 类型   | Boolean              |
| 默认值 | true                 |
| 说明   | 是否释放默认数据文件 |

设为 `false` 可避免覆盖自定义配置。

---

#### quality

品质系统配置。

**子配置项**：

| 配置项         | 类型    | 说明           |
| -------------- | ------- | -------------- |
| `tiers`        | List    | 品质等级定义   |
| `default_tier` | String  | 默认品质       |
| `guarantee`    | Section | 保底机制配置   |
| `item_meta`    | Section | 品质元数据配置 |

**品质等级格式**：`名称-几率-系数`

```yaml
tiers:
  - "平庸-60-1.0"    # 60%几率，属性系数1.0
  - "精良-30-1.05"   # 30%几率，属性系数1.05
  - "完美-1-1.2"     # 1%几率，属性系数1.2
```

**保底机制**：

```yaml
guarantee:
  enabled: true
  threshold: 60    # 60次未出高品质后触发
  minimum: "无暇"  # 保底最低品质
```

**品质元数据**：

```yaml
item_meta:
  enabled: true
  tiers:
    完美:
      name_modifications:
        - action: "prepend_prefix"
          value: "<color:#FFD700>[完美]</color>"
      action:
        - 'broadcast_message text="<color:#FFD700>%player_name%锻造出了完美品质!</color>"'
```

---

#### number_format

数值格式化配置。

| 配置项       | 默认值  | 说明                  |
| ------------ | ------- | --------------------- |
| `default`    | "0.##"  | 默认格式，保留2位小数 |
| `integer`    | "0"     | 整数格式              |
| `percentage` | "0.##%" | 百分比格式            |

---

#### permission

权限配置。

| 配置项      | 默认值 | 说明               |
| ----------- | ------ | ------------------ |
| `op_bypass` | false  | OP是否绕过权限检查 |

---

#### condition

条件配置。

| 配置项               | 默认值 | 说明                   |
| -------------------- | ------ | ---------------------- |
| `invalid_as_failure` | true   | 条件无效时是否视为失败 |

---

#### history

历史记录配置。

| 配置项          | 默认值 | 说明             |
| --------------- | ------ | ---------------- |
| `enabled`       | true   | 是否启用历史记录 |
| `auto_save`     | true   | 是否自动保存     |
| `save_interval` | 6000   | 保存间隔（tick） |

---

#### debug

| 属性   | 值               |
| ------ | ---------------- |
| 类型   | Boolean          |
| 默认值 | false            |
| 说明   | 是否启用调试模式 |

## 语言文件 (lang/zh_CN.yml)

```yaml
version: "1.0"
messages:
  prefix: "<gray>[<gold>EmakiForge</gold>]</gray>"
  
  # 锻造消息
  forge_success: "<green>锻造成功! 获得了 %forge_result_item_name%</green>"
  forge_failed: "<red>锻造失败: %forge_failure_reason%</red>"
  
  # 材料消息
  material_not_enough: "<red>材料不足!</red>"
  material_invalid: "<red>无效的材料!</red>"
  
  # 品质消息
  quality_perfect: "<gold>完美品质!</gold>"
  quality_excellent: "<aqua>无暇品质!</aqua>"
```

## GUI模板配置 (gui/forge_gui.yml)

锻造界面模板配置。

```yaml
title: "<dark_aqua>锻造台</dark_aqua>"
rows: 6
template_id: "forge_gui"

filler:
  material: GRAY_STAINED_GLASS_PANE
  name: " "

slots:
  - slot: 13
    id: "target_item"
    item:
      material: AIR
      name: "<gold>目标物品</gold>"
      
  - slot: 40
    id: "confirm"
    item:
      material: EMERALD_BLOCK
      name: "<green>确认锻造</green>"
    click:
      left:
        - 'forge_confirm'
```

## 配置重载

使用以下命令重载配置：

```
/forge reload
```

**注意**：
- 配方、材料、蓝图需要重启服务器才能完全生效
- 主配置和语言文件支持热重载

## 配置最佳实践

### 1. 合理设置品质概率

确保品质概率总和合理：

```yaml
tiers:
  - "平庸-60-1.0"    # 常见
  - "精良-25-1.05"   # 较常见
  - "优质-10-1.1"    # 稀有
  - "无暇-4-1.15"    # 珍稀
  - "完美-1-1.2"     # 传说
```

### 2. 配置保底机制

为玩家提供良好的体验：

```yaml
guarantee:
  enabled: true
  threshold: 50
  minimum: "优质"
```

### 3. 定期保存历史

```yaml
history:
  enabled: true
  auto_save: true
  save_interval: 6000  # 5分钟保存一次
```

## 下一步

- [配方系统](EmakiForge-Recipe-System) - 学习创建锻造配方
- [材料系统](EmakiForge-Material-System) - 了解材料配置
- [蓝图系统](EmakiForge-Blueprint-System) - 蓝图设计说明
