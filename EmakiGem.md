# EmakiGem

`EmakiGem` 是当前仓库中的宝石模块，负责：

- 独立宝石定义
- 装备插槽定义
- 镶嵌与取出
- 开孔
- 宝石升级
- 宝石层状态与展示重建

## 模块定位

| 项目 | 当前值 |
| ---- | ---- |
| 插件名 | `EmakiGem` |
| 版本 | `1.1.0` |
| 主类 | `emaki.jiuwu.craft.gem.EmakiGemPlugin` |
| 主命令 | `/emakigem` |
| 命令别名 | `/egem`、`/eg` |
| 硬依赖 | `EmakiCoreLib` |
| 软依赖 | `EmakiAttribute`、`PlaceholderAPI` |

## 当前 Gem 的五个核心结论

### 1. 玩家主流程已经全面 GUI 化

当前推荐的玩家入口是：

- `/emakigem gui inlay` -> 打开镶嵌模式宝石 GUI
- `/emakigem gui open` -> 打开开孔 GUI
- `/emakigem gui upgrade` -> 打开升级 GUI

### 2. `/emakigem` 打开的不是固定模式，而是全局默认模式

`config.yml` 中当前有：

```yaml
gui:
  default_mode: "inlay"
```

因此直接执行 `/emakigem` 时，打开的是 `default_mode` 指定的模式。

### 3. 装备上的宝石状态属于独立 `gem` 层

Gem 当前不会直接把展示写死在最终物品文本里，而是通过 `GemStateService` 维护状态，再构建 `gem` 层并交给 CoreLib 装配。

### 4. 开孔与升级的玩家主流程已经独立出来

当前不再推荐：

- 副手右键开孔
- 手持宝石直接升级

文档主路径已经改成独立 GUI 流程。

### 5. 默认升级 GUI 不会自动从主手预载目标宝石

当前 `GemGuiService.openUpgradeFromHand(player)` 实际调用的是 `openUpgrade(player, null)`，也就是升级 GUI 默认不会自动带入主手宝石，玩家需要手动放入 `target_gem` 槽。

## 当前玩家入口

| 子命令 | 作用 |
| ---- | ---- |
| `/emakigem` | 打开默认模式主 GUI |
| `/emakigem gui inlay` | 打开镶嵌模式 |
| `/emakigem gui extract` | 打开取出模式 |
| `/emakigem gui open` | 打开开孔 GUI |
| `/emakigem gui upgrade` | 打开升级 GUI |

## 当前管理员入口

| 子命令 | 作用 |
| ---- | ---- |
| `/emakigem reload` | 重载宝石、装备、GUI 与开孔器配置 |
| `/emakigem give gem <id> [player] [amount]` | 发放宝石 |
| `/emakigem give opener <id> [player] [amount]` | 发放开孔器 |
| `/emakigem inspect [player]` | 查看主手装备的宝石状态 |
| `/emakigem clearstate` | 清理主手物品的宝石层并重建 |

## 默认资源目录

```text
plugins/EmakiGem/
├── config.yml
├── conditions/
│   └── gem.yml
├── gems/
│   ├── emerald_utility.yml
│   ├── ruby_attack.yml
│   └── sapphire_defense.yml
├── items/
│   ├── diamond_sword.yml
│   ├── executioner_greatsword.yml
│   └── iron_armor.yml
├── gui/
│   ├── gem/default.yml
│   ├── open/default.yml
│   └── upgrade/default.yml
└── lang/
    └── zh_CN.yml
```

## 当前运行时结构

```mermaid
graph TD
    player["玩家"] --> gui["Gem GUI / Open GUI / Upgrade GUI"]
    gui --> state["GemStateService"]
    state --> inlay["GemInlayService"]
    state --> extract["GemExtractService"]
    state --> open["SocketOpenerService"]
    state --> upgrade["GemUpgradeService"]
    inlay --> assembly["CoreLib Assembly"]
    extract --> assembly
    open --> assembly
    upgrade --> assembly
```

## 当前模块的三类核心配置

| 类别 | 文件位置 | 作用 |
| ---- | ---- | ---- |
| 宝石定义 | `gems/*.yml` | 定义宝石本体、成本、升级与展示 |
| 装备定义 | `items/*.yml` | 定义可镶嵌装备、插槽与数量限制 |
| 开孔器定义 | `config.yml -> socket_openers` | 定义开孔器类型与开孔行为 |

## 当前最关键的状态模型

Gem 的当前状态由 `GemState` 与 `GemStateService` 共同维护。它至少包含：

- 当前命中的装备定义 ID
- 已开启槽位集合
- 槽位 -> 宝石实例映射

### 一个重要实现细节

`GemStateService.resolveState(...)` 会在读取旧状态后再次套用 `defaultOpenedSlotIndexes()`。也就是说，装备定义里的默认开孔数属于持续生效的基础状态，而不是“一次性初始化后就不管”。

## 当前与 EmakiAttribute 的关系

如果安装了 `EmakiAttribute`：

- 宝石的 `ea_attributes` 会写入装备战斗属性层
- 清理 `gem` 层时会同时清理 Gem 这部分属性写入

如果没安装：

- 镶嵌、取出、开孔、升级仍可正常工作
- 只是战斗属性层不会参与

## 文档导航

- [安装说明](./EmakiGem-Installation.md)
- [命令与权限](./EmakiGem-Commands-and-Permissions.md)
- [宝石系统](./EmakiGem-Gem-System.md)
- [插槽与装备定义](./EmakiGem-Socket-System.md)
- [开孔器系统](./EmakiGem-Opener-System.md)
- [升级系统](./EmakiGem-Upgrade-System.md)
- [GUI 模板](./EmakiGem-GUI-Templates.md)
- [API 文档](./EmakiGem-API.md)
- [常见问题](./EmakiGem-FAQ.md)
