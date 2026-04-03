# EmakiAttribute

`EmakiAttribute` 是套件中的 RPG 属性与战斗核心，负责属性定义、Lore 解析、资源状态、多阶段伤害、自定义伤害类型和战斗反馈。

## 模块定位

| 项目 | 当前值 |
| --- | --- |
| 插件名 | `EmakiAttribute` |
| 版本 | `2.0.0` |
| 主命令 | `/emakiattribute` |
| 别名 | `/eattr`、`/ea`、`/attr` |
| 硬依赖 | `EmakiCoreLib` |
| 软依赖 | MythicMobs、PlaceholderAPI、MMOItems |
| 默认属性定义数 | `46` |
| 默认伤害类型数 | `4` |
| 默认默认组数 | `1` |

## 这个模块解决什么问题

- 让属性系统脱离原版原始数值限制
- 让物品 Lore、外部装备与默认组共同参与属性快照
- 让不同伤害类型走不同的阶段管线
- 让资源上限、资源回复和同步行为可配置
- 让技能、投射物和环境伤害都能进入同一套战斗体系

## 页面分工

| 主题 | 页面 |
| --- | --- |
| 安装与启动 | [EmakiAttribute Installation](EmakiAttribute-Installation) |
| 命令与权限 | [EmakiAttribute Commands and Permissions](EmakiAttribute-Commands-and-Permissions) |
| 属性定义、Lore、默认组、权重 | [EmakiAttribute Attribute System](EmakiAttribute-Attribute-System) |
| 伤害类型、阶段、环境伤害映射 | [EmakiAttribute Damage Engine](EmakiAttribute-Damage-Engine) |
| 资源系统与同步 | [EmakiAttribute Resources](EmakiAttribute-Resources) |
| PlaceholderAPI、MMOItems、MythicMobs 集成 | [EmakiAttribute Integrations](EmakiAttribute-Integrations) |
| Java 扩展面 | [EmakiAttribute API](EmakiAttribute-API) |

## 目录说明

| 目录 | 作用 |
| --- | --- |
| `attributes/` | 属性定义 |
| `damage_types/` | 伤害类型和阶段规则 |
| `profiles/` | 默认组和资源定义 |
| `lore_formats/` | Lore 词条格式 |
| `attribute_balance.yml` | 属性分组、摘要和权重 |
| `lang/` | 语言文件 |

## 当前版本重点

- `/emakiattribute reload` 已经是异步流程
- 伤害计算可以异步执行，再回主线程完成最终落地
- 环境伤害允许通过配置映射进 Emaki 伤害类型
- PlaceholderAPI、MythicMobs、MMOItems 都已有接入点

## 推荐阅读顺序

1. [EmakiAttribute Installation](EmakiAttribute-Installation)
2. [EmakiAttribute Commands and Permissions](EmakiAttribute-Commands-and-Permissions)
3. [EmakiAttribute Attribute System](EmakiAttribute-Attribute-System)
4. [EmakiAttribute Damage Engine](EmakiAttribute-Damage-Engine)
5. [EmakiAttribute Resources](EmakiAttribute-Resources)
6. [EmakiAttribute API](EmakiAttribute-API)
