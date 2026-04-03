# EmakiForge

`EmakiForge` 是套件中的锻造业务模块，负责蓝图、材料、配方、品质、GUI、玩家历史和结果发放。

## 模块定位

| 项目 | 当前值 |
| --- | --- |
| 插件名 | `EmakiForge` |
| 版本 | `2.0.0` |
| 主命令 | `/emakiforge` |
| 别名 | `/emforge`、`/forge` |
| 硬依赖 | `EmakiCoreLib` |
| 软依赖 | PlaceholderAPI、MMOItems、NeigeItems、CraftEngine |
| 默认蓝图数 | `2` |
| 默认材料数 | `7` |
| 默认配方数 | `1` |
| 默认 GUI 模板数 | `2` |

## 这个模块解决什么问题

- 让玩家通过图纸和材料执行锻造
- 让品质和保底机制进入结果生成流程
- 让材料贡献、名称修改、Lore 修改进入统一成品装配
- 让 GUI、配方图鉴、历史记录和自动保存形成完整业务闭环

## 页面分工

| 主题 | 页面 |
| --- | --- |
| 安装与启动 | [EmakiForge Installation](EmakiForge-Installation) |
| 命令与权限 | [EmakiForge Commands and Permissions](EmakiForge-Commands-and-Permissions) |
| 配方结构 | [EmakiForge Recipes](EmakiForge-Recipes) |
| 材料和蓝图 | [EmakiForge Materials and Blueprints](EmakiForge-Materials-and-Blueprints) |
| 品质与保底 | [EmakiForge Quality System](EmakiForge-Quality-System) |
| GUI 模板与槽位 | [EmakiForge GUI Templates](EmakiForge-GUI-Templates) |
| 锻造执行流、重载与历史 | [EmakiForge Workflow](EmakiForge-Workflow) |
| Java 扩展面 | [EmakiForge API](EmakiForge-API) |

## 目录说明

| 目录 | 作用 |
| --- | --- |
| `blueprints/` | 图纸定义 |
| `materials/` | 材料定义 |
| `recipes/` | 配方定义 |
| `gui/` | GUI 模板 |
| `lang/` | 语言文件 |
| 玩家数据目录 | 历史与保底计数器 |

## 当前版本重点

- 成品已经统一走 CoreLib 装配系统
- 默认 GUI 不再展示随机结果预览
- 停服时会等待异步保存完成
- 重载时会校验配置里声明的外部物品源

## 推荐阅读顺序

1. [EmakiForge Installation](EmakiForge-Installation)
2. [EmakiForge Commands and Permissions](EmakiForge-Commands-and-Permissions)
3. [EmakiForge Recipes](EmakiForge-Recipes)
4. [EmakiForge Materials and Blueprints](EmakiForge-Materials-and-Blueprints)
5. [EmakiForge Quality System](EmakiForge-Quality-System)
6. [EmakiForge GUI Templates](EmakiForge-GUI-Templates)
7. [EmakiForge Workflow](EmakiForge-Workflow)
8. [EmakiForge API](EmakiForge-API)
