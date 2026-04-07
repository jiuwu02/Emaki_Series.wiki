# EmakiStrengthen

EmakiStrengthen 是套件中的装备强化模块。它负责装备的后期成长线，让已经成型的装备继续通过星级、裂痕、里程碑和材料体系获得持续投入价值。

## 基本信息

| 项目     | 说明                                               |
| -------- | -------------------------------------------------- |
| 插件名   | EmakiStrengthen                                    |
| 主命令   | `/emakistrengthen`（别名：`/estrengthen`、`/es`） |
| 版本     | 1.0.0                                              |
| 必需依赖 | EmakiCoreLib                                       |
| 可选依赖 | EmakiAttribute、EmakiForge、PlaceholderAPI         |

## 主要功能

- **装备强化** - 对可识别来源的装备叠加 `strengthen` 强化层
- **画像与规则系统** - 根据槽位、来源、Lore 与属性痕迹自动命中强化画像
- **材料体系** - 支持基础材料、辅助材料、保护材料、突破材料和裂痕清除材料
- **裂痕机制** - 失败会累积裂痕并在后续提高成功率，而不是直接碎装备
- **里程碑表现** - 在特定星级追加额外属性、Lore 和动作反馈
- **GUI 操作流** - 通过可配置 GUI 完成预览、确认和裂痕处理
- **运维接口** - 提供刷新、检查、直接设星、发放材料等管理员命令

## 默认内容

插件首次启动时默认会释放：

- 6 个示例强化画像
- 4 条示例匹配规则
- 6 种示例强化材料
- 1 个默认 GUI 模板
- 1 份主配置与 1 份中文语言文件

## 文档导航

**安装与运维：**
- [安装指南](EmakiStrengthen-Installation)
- [命令与权限](EmakiStrengthen-Commands-and-Permissions)

**核心功能：**
- [强化系统](EmakiStrengthen-Strengthening-System) - 星级、裂痕、成功率与里程碑
- [材料、画像与规则](EmakiStrengthen-Materials-and-Profiles) - YAML 配置结构与默认示例
- [强化流程](EmakiStrengthen-Workflow) - 玩家视角和系统结算顺序

**开发相关：**
- [API 文档](EmakiStrengthen-API)

**帮助：**
- [常见问题](EmakiStrengthen-FAQ)

## 配置目录说明

插件数据目录下会生成：

| 目录/文件    | 用途                               |
| ------------ | ---------------------------------- |
| `config.yml` | 主配置（上限、成功率、经济等）     |
| `lang/`      | 语言文件                           |
| `gui/`       | GUI 模板                           |
| `profiles/`  | 强化画像定义                       |
| `rules/`     | 画像匹配规则                       |
| `materials/` | 强化材料定义                       |

## 快速上手

1. 安装并启动 `EmakiCoreLib` 与 `EmakiStrengthen`
2. 玩家使用 `/emakistrengthen open`、`/estrengthen open` 或 `/es open` 打开强化界面
3. 放入待强化装备与必需材料 `基础催化剂`
4. 按需要加入辅助材料、保护材料或突破材料
5. 查看预览后点击确认，完成强化

如果装备已经带有锻造层，强化层会继续叠加在上面，不会覆盖原有 `forge` 层。

## 当前边界说明

- 当前版本没有独立的 Strengthen PAPI 占位符页面，也没有对外单独注册 Strengthen 占位符。
- 默认 `offhand_focus` 画像仍然使用 `skill_damage_bonus`、`skill_cdr`、`skill_crit_rate` 这类属性 ID。
  如果你的 `EmakiAttribute` 已经移除了 `skill_*` 属性，需要把这个画像改成你当前仍存在的属性 ID。
