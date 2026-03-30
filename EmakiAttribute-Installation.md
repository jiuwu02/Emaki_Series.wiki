# 安装指南

本章节将指导您完成 EmakiAttribute 的安装与基础配置。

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
| MythicMobs     | 可选     | 怪物属性支持     |
| MMOItems       | 可选     | 物品属性来源     |

## 安装步骤

### 第一步：安装 EmakiCoreLib

EmakiAttribute 依赖 EmakiCoreLib，请确保已正确安装。详见 [EmakiCoreLib 安装指南](EmakiCoreLib-Installation)。

### 第二步：安装 EmakiAttribute

将 `EmakiAttribute-x.x.x.jar` 文件放入服务器的 `plugins` 目录。

### 第三步：启动服务器

启动服务器后，插件会自动生成配置文件和默认数据。

### 第四步：验证安装

使用以下命令验证插件是否正确加载：

```
/plugins
```

确认列表中显示 `EmakiAttribute` 且为绿色。

### 第五步：测试功能

使用以下命令测试属性系统：

```
/eattr debug
```

此命令会显示当前玩家的属性快照。

## 配置文件结构

首次启动后，插件会在 `plugins/EmakiAttribute/` 目录下生成以下文件：

```
plugins/EmakiAttribute/
├── config.yml              # 主配置文件
├── attribute_balance.yml   # 属性平衡配置
├── attributes/             # 属性定义目录
│   ├── physical_attack.yml
│   ├── physical_defense.yml
│   └── ...
├── damage_types/           # 伤害类型目录
│   ├── physical.yml
│   ├── projectile.yml
│   ├── spell.yml
│   └── skill.yml
├── lore_formats/           # Lore格式目录
│   ├── default_flat.yml
│   ├── default_percent.yml
│   └── ...
├── profiles/               # 默认属性配置
│   └── global.yml
└── lang/
    └── zh_CN.yml           # 语言文件
```

## 主配置文件

`config.yml` 包含插件的核心配置：

```yaml
config_version: "1.2"
debug: false
language: zh_CN

# 伤害锁定
hard_lock_damage: true

# 默认伤害类型
default_damage_type: physical

# 属性同步间隔（tick）
regen_interval_ticks: 20
sync_delay_ticks: 1

# 合成打击反馈
synthetic_hit_feedback:
  knockback: true
  knockback_strength: 0.4
  hurt_sound: true

# 允许的伤害来源
allowed_damage_causes:
  - cause: CONTACT
    damage_type: physical
    damage: 1
  # ... 更多配置
```

## 命令与权限

### 命令

| 命令              | 别名                     | 说明         |
| ----------------- | ------------------------ | ------------ |
| `/emakiattribute` | `/eattr`, `/ea`, `/attr` | 主命令       |
| `/eattr reload`   | -                        | 重载配置     |
| `/eattr resync`   | -                        | 重新同步属性 |
| `/eattr debug`    | -                        | 显示调试信息 |

### 权限

| 权限                    | 默认 | 说明         |
| ----------------------- | ---- | ------------ |
| `emakiattribute.use`    | true | 基础使用权限 |
| `emakiattribute.reload` | op   | 重载配置权限 |
| `emakiattribute.resync` | op   | 重新同步权限 |
| `emakiattribute.debug`  | op   | 调试命令权限 |
| `emakiattribute.admin`  | op   | 管理员权限   |

## 常见问题

### Q: 提示"EmakiCoreLib not found"

**原因**：未安装 EmakiCoreLib 或版本不兼容。

**解决方案**：
1. 确认已安装 EmakiCoreLib
2. 确认 EmakiCoreLib 版本兼容
3. 检查服务器日志中的错误信息

### Q: 伤害计算不生效

**原因**：配置错误或伤害类型未正确设置。

**解决方案**：
1. 检查 `config.yml` 中的 `hard_lock_damage` 设置
2. 确认伤害类型配置正确
3. 使用 `/eattr debug` 查看属性快照

### Q: 属性不显示

**原因**：Lore格式未配置或物品无属性数据。

**解决方案**：
1. 检查 `lore_formats/` 目录下的格式配置
2. 确认物品Lore符合格式要求
3. 检查属性定义中的 `lore_format_id`

### Q: 与其他插件冲突

**原因**：多个插件同时处理伤害事件。

**解决方案**：
1. 禁用其他属性插件的伤害处理
2. 调整插件加载顺序
3. 检查事件优先级配置

## 下一步

- [配置说明](EmakiAttribute-Configuration) - 详细了解各项配置参数
- [属性定义](EmakiAttribute-Attribute-Definition) - 学习创建自定义属性
- [伤害类型](EmakiAttribute-Damage-Types) - 了解伤害计算系统
- [API参考](EmakiAttribute-API-Reference) - 开发者集成指南
