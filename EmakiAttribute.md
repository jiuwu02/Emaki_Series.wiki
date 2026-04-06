# EmakiAttribute

EmakiAttribute 是套件中的 RPG 属性与战斗系统。它提供了完整的属性定义、伤害计算、资源管理和战斗反馈功能。

## 基本信息

| 项目     | 说明                                                |
| -------- | --------------------------------------------------- |
| 插件名   | EmakiAttribute                                      |
| 主命令   | `/emakiattribute`（别名：`/eattribute`、`/ea`） |
| 版本     | 2.0.0                                               |
| 必需依赖 | EmakiCoreLib                                        |
| 可选依赖 | MythicMobs、PlaceholderAPI、MMOItems                |

## 主要功能

- **属性系统** - 定义和管理各种 RPG 属性（攻击力、防御力、暴击率等）
- **伤害引擎** - 多阶段伤害计算，支持不同伤害类型
- **资源系统** - 管理生命值、法力值等资源及其恢复
- **Lore 解析** - 从物品描述文本中读取属性值
- **战斗集成** - 与原版战斗系统无缝衔接

## 默认内容

插件首次启动时会生成以下配置：

- **46** 个预定义属性
- **3** 种伤害类型（物理、投射物、法术）
- **1** 个默认属性组
- 多种 Lore 显示格式

## 文档导航

**安装与配置：**

- [安装指南](EmakiAttribute-Installation)
- [命令与权限](EmakiAttribute-Commands-and-Permissions)

**核心功能：**

- [属性系统详解](EmakiAttribute-Attribute-System) - 如何定义和配置属性
- [伤害引擎](EmakiAttribute-Damage-Engine) - 伤害计算流程
- [资源系统](EmakiAttribute-Resources) - 生命值、法力值等
- [外部集成](EmakiAttribute-Integrations) - 与其他插件的配合

**开发相关：**

- [API 文档](EmakiAttribute-API)

**帮助：**

- [常见问题](EmakiAttribute-FAQ)

## 配置文件说明

插件数据目录下会生成以下文件和文件夹：

| 目录/文件               | 用途              |
| ----------------------- | ----------------- |
| `config.yml`            | 主配置文件        |
| `attribute_balance.yml` | 属性平衡参数      |
| `attributes/`           | 属性定义文件      |
| `damage_types/`         | 伤害类型定义      |
| `profiles/`             | 默认属性组        |
| `lore_formats/`         | Lore 显示格式模板 |
| `lang/`                 | 语言文件          |

## 快速上手

1. 安装并启动插件
2. 编辑 `attributes/` 目录下的文件来调整属性定义
3. 修改 `profiles/global.yml` 设置默认属性值
4. 使用 `/emakiattribute reload` 重载配置
5. 给物品添加 Lore 来赋予属性

示例 Lore 格式：

```
物理攻击: +15
暴击率: 12.5%
生命恢复: +2.5/s
```
