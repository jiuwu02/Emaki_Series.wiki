# EmakiStrengthen

`EmakiStrengthen` 是当前仓库中的强化模块，负责把装备从 `+1` 一直成长到配方允许的上限，并在过程中处理：

- 成功率
- 锻印
- 保护材料
- 逐级属性成长
- 强化层展示与回退

## 模块定位

| 项目 | 当前值 |
| ---- | ---- |
| 插件名 | `EmakiStrengthen` |
| 版本 | `3.2.0` |
| 主类 | `emaki.jiuwu.craft.strengthen.EmakiStrengthenPlugin` |
| 主命令 | `/emakistrengthen` |
| 命令别名 | `/estrengthen`、`/es` |
| 硬依赖 | `EmakiCoreLib` |
| 软依赖 | `EmakiAttribute`、`PlaceholderAPI` |

> [!IMPORTANT]
> 当前源码中，直接执行 `/emakistrengthen` 会显示帮助。真正打开强化 GUI 的入口是 `/emakistrengthen open`。

## 当前 Strengthen 最核心的四件事

### 1. 强化层是独立层，不是 Lore 补丁

Strengthen 的目标不是“在名称后面多拼一个 `+12`”，而是构造 `strengthen` 命名空间层，再交给 CoreLib 重建整件物品。

### 2. 成功率由“基础成功率 + 锻印加成”构成

当前 `ChanceCalculator` 的核心公式是：

```text
effectiveTemper = clamp(temperLevel + appliedTemperBonus, 0, maxTemper)
finalChance = clamp(baseChance + effectiveTemper * temperChanceBonusPerLevel, 0, successChanceCap)
```

### 3. 掉星是目标星级驱动，不是当前星级驱动

当前失败逻辑按 `targetStar = currentStar + 1` 计算：

- `targetStar >= 6` 且未触发保护 -> 失败掉 1 星
- `targetStar <= 8` -> 失败增加 1 点锻印
- `targetStar > 8` -> 失败增加 2 点锻印

### 4. 当前材料结算只认 GUI 中实际放入的材料

Strengthen 当前不会再从背包里“帮你补扣”缺失材料。玩家放了什么，预览和结算就只认什么。

## 当前对玩家的入口

| 子命令 | 作用 |
| ---- | ---- |
| `/emakistrengthen open` | 打开强化界面 |
| `/emakistrengthen inspect [player]` | 查看主手物品强化状态 |

## 当前对管理员的入口

| 子命令 | 作用 |
| ---- | ---- |
| `/emakistrengthen reload` | 重载配方与 GUI |
| `/emakistrengthen refresh [player]` | 刷新玩家背包中的强化层 |
| `/emakistrengthen setstar <star> [recipe]` | 直接设置主手物品星级 |
| `/emakistrengthen clearstate` | 移除强化层并重建 |
| `/emakistrengthen clearcrack` | 清空锻印并重建 |
| `/emakistrengthen givecatalyst <id> [amount] [player]` | 发放强化材料 |

## 默认资源目录

```text
plugins/EmakiStrengthen/
├── config.yml
├── recipes/
│   ├── weapon_physical.yml
│   ├── weapon_spell.yml
│   ├── weapon_projectile.yml
│   ├── armor_guard.yml
│   ├── offhand_focus.yml
│   └── generic_visual.yml
├── gui/
│   └── strengthen_gui.yml
└── lang/
    └── zh_CN.yml
```

## 当前运行时结构

```mermaid
graph TD
    player["玩家"] --> gui["Strengthen GUI"]
    gui --> resolver["Recipe Resolver"]
    resolver --> preview["Attempt Preview"]
    preview --> confirm["确认强化"]
    confirm --> attempt["StrengthenAttemptService"]
    attempt --> chance["ChanceCalculator"]
    chance --> snapshot["StrengthenSnapshotBuilder"]
    snapshot --> assembly["CoreLib Item Assembly"]
    assembly --> result["最终物品"]
```

## 当前模块最重要的配置块

Strengthen 的 DSL 主要分成这几块：

| 区块 | 作用 |
| ---- | ---- |
| `economy` | 经济消耗 |
| `limits` | 星级上限、锻印上限、成功率加成上限 |
| `success_rates` | 每个目标星级的基础成功率 |
| `match` | 哪些物品能命中这条配方 |
| `stat_lines` | 属性行展示规则 |
| `stars` | 每级属性、材料、里程碑、动作 |
| `presentation` | 强化层整体展示 |

详细见 [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)。

## 当前强化流程的实际节奏

1. 玩家执行 `/emakistrengthen open`
2. 在 GUI 中放入目标装备
3. 系统解析匹配配方
4. GUI 显示当前星级、目标星级、成功率、锻印和材料需求
5. 玩家把本次强化需要的材料全部放入 GUI 材料槽
6. 点击确认
7. 系统扣除经济与材料，执行成功 / 失败判定
8. 生成新的 `strengthen` 层并重建物品

## 当前模块与其他系统的关系

### 与 CoreLib

- 依赖 CoreLib 的 GUI 框架
- 依赖 CoreLib 的装配器重建展示
- 依赖 CoreLib 的物品源与文本能力

### 与 EmakiAttribute

- 是软依赖
- 若存在，则可以读取和叠加 `ea_attributes`
- 若不存在，强化系统仍可工作，只是战斗属性层不会写入

### 与 Forge / Gem

Strengthen 不硬依赖 Forge 和 Gem，但它们都可以通过同一套装配模型叠加在同一件装备上。

## 文档导航

- [安装说明](./EmakiStrengthen-Installation.md)
- [命令与权限](./EmakiStrengthen-Commands-and-Permissions.md)
- [强化系统](./EmakiStrengthen-Strengthening-System.md)
- [强化配方](./EmakiStrengthen-Recipes.md)
- [强化流程](./EmakiStrengthen-Workflow.md)
- [API 文档](./EmakiStrengthen-API.md)
- [常见问题](./EmakiStrengthen-FAQ.md)
