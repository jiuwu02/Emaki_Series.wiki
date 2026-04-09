# EmakiStrengthen

EmakiStrengthen 是套件中的装备强化模块。它负责装备的后期成长线，让已经成型的装备继续通过星级、锻印、里程碑和材料体系获得持续投入价值。

## 基本信息

| 项目     | 说明                                              |
| -------- | ------------------------------------------------- |
| 插件名   | EmakiStrengthen                                   |
| 主命令   | `/emakistrengthen`（别名：`/estrengthen`、`/es`） |
| 版本     | 2.0.0                                             |
| 必需依赖 | EmakiCoreLib                                      |
| 可选依赖 | EmakiAttribute、EmakiForge、PlaceholderAPI        |

## 主要功能

- **装备强化** - 对可识别来源的装备叠加 `strengthen` 强化层
- **配方系统** - 每个强化配方内含匹配规则、星级成长、材料需求和经济配置，根据槽位、来源、Lore 与属性痕迹自动命中配方
- **锻印机制** - 失败会累积锻印并在后续提高成功率，而不是直接碎装备
- **星级里程碑** - 在特定星级追加额外属性、Lore 展示和动作反馈
- **GUI 操作流** - 通过可配置 GUI 完成预览、确认和锻印处理
- **运维接口** - 提供刷新、检查、直接设星、发放材料等管理员命令

## 默认内容

插件首次启动时默认会释放：

- 6 个示例强化配方（`weapon_physical`、`weapon_spell`、`weapon_projectile`、`armor_guard`、`offhand_focus`、`generic_visual`）
- 1 个默认 GUI 模板
- 1 份主配置与 1 份中文语言文件

## 文档导航

**安装与运维：**
- [安装指南](./EmakiStrengthen-Installation.md)
- [命令与权限](./EmakiStrengthen-Commands-and-Permissions.md)

**核心功能：**
- [强化系统](./EmakiStrengthen-Strengthening-System.md) - 星级、锻印、成功率与里程碑
- [强化配方](./EmakiStrengthen-Recipes.md) - 配方 YAML 配置结构与默认示例
- [强化流程](./EmakiStrengthen-Workflow.md) - 玩家视角和系统结算顺序

**开发相关：**
- [API 文档](./EmakiStrengthen-API.md)

**帮助：**
- [常见问题](./EmakiStrengthen-FAQ.md)

## 配置目录说明

插件数据目录下会生成：

| 目录/文件    | 用途                                       |
| ------------ | ------------------------------------------ |
| `config.yml` | 主配置（全局成功率等）                     |
| `lang/`      | 语言文件                                   |
| `gui/`       | GUI 模板                                   |
| `recipes/`   | 强化配方定义（含匹配规则、星级、材料等）   |

## 快速上手

1. 安装并启动 `EmakiCoreLib` 与 `EmakiStrengthen`
2. 玩家使用 `/emakistrengthen open`、`/estrengthen open` 或 `/es open` 打开强化界面
3. 放入待强化装备与配方要求的材料
4. 按需要加入可选材料（保护材料等）
5. 查看预览后点击确认，完成强化

如果装备已经带有锻造层，强化层会继续叠加在上面，不会覆盖原有 `forge` 层。

## 当前边界说明

- 当前版本没有独立的 Strengthen PAPI 占位符页面，也没有对外单独注册 Strengthen 占位符。
- 默认 `offhand_focus` 配方使用 `spell_damage_bonus`、`mana`、`spell_crit_rate`、`mana_regen`、`health`、`dodge_chance` 属性 ID，不再使用已移除的 `skill_*` 属性。
