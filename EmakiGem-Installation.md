# EmakiGem 安装指南

本页按当前源码说明如何落地 `EmakiGem 1.1.0`。内容重点是实际依赖、真实资源结构、首启校验和当前版本的 GUI / 命令入口。

## 当前版本基线

| 项目 | 当前要求 | 依据 |
| ---- | ---- | ---- |
| 插件版本 | `1.1.0` | `EmakiGem/pom.xml` |
| Java | `21` | 根 `pom.xml` |
| 服务端 API | `1.21.11-R0.1-SNAPSHOT` | 根 `pom.xml` |
| 硬依赖 | `EmakiCoreLib` | `plugin.yml -> depend` |
| 软依赖 | `EmakiAttribute`、`PlaceholderAPI` | `plugin.yml -> softdepend` |

## 当前依赖关系该怎么理解

```mermaid
graph LR
    core["EmakiCoreLib<br/>必装"]
    attr["EmakiAttribute<br/>可选"]
    papi["PlaceholderAPI<br/>可选"]
    gem["EmakiGem 1.1.0"]

    core --> gem
    attr -.->|"属性桥接"| gem
    papi -.->|"文本与条件生态"| gem
```

### 重要说明

1. `EmakiGem` 当前只有 `EmakiCoreLib` 这一条硬依赖。
2. 没有 `EmakiAttribute`，Gem 依旧能完成镶嵌、取出、开孔、升级，但与战斗属性的联动会减弱。
3. `plugin.yml` 没有直接声明 `Vault` 软依赖。如果你的宝石定义里配置了货币成本，请同时确认 CoreLib 所在环境的经济 provider 已经正确接入。

## 推荐安装方案

### 方案一：只验证宝石系统自身

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
└── EmakiGem-1.1.0.jar
```

### 方案二：宝石 + 属性

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
├── EmakiAttribute-3.2.0.jar
└── EmakiGem-1.1.0.jar
```

这是当前最推荐的正式环境起点，因为宝石展示和战斗属性的理解会更加一致。

## 标准安装步骤

### 1. 先确认前置环境

至少确认：

1. 服务器运行 Java 21
2. `EmakiCoreLib` 已放入 `plugins/`
3. 你准备安装的 Gem 版本与当前文档版本线一致

### 2. 放入插件

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
└── EmakiGem-1.1.0.jar
```

如需属性联动，再额外加入：

```text
plugins/
└── EmakiAttribute-3.2.0.jar
```

### 3. 首次启动后核对默认资源

当前源码会释放以下默认文件：

```text
plugins/EmakiGem/
├── config.yml
├── conditions/
│   └── gem.yml
├── gems/
│   ├── emerald_utility.yml
│   ├── ruby_attack.yml
│   └── sapphire_defense.yml
├── gui/
│   ├── gem/
│   │   └── default.yml
│   ├── open/
│   │   └── default.yml
│   └── upgrade/
│       └── default.yml
├── items/
│   ├── diamond_sword.yml
│   ├── executioner_greatsword.yml
│   └── iron_armor.yml
└── lang/
    └── zh_CN.yml
```

> [!IMPORTANT]
> 当前默认资源里不仅有 `diamond_sword.yml` 和 `iron_armor.yml`，还有 `executioner_greatsword.yml`。请以当前源码释放内容为准。

## 首启后必须先理解的文件

### `config.yml`

当前全局配置重点包括：

- `release_default_data`
- `socket_openers`
- `inlay_success`
- `upgrade`
- `number_format`
- `permission`
- `gui`

其中最值得先看的是：

1. `socket_openers`
2. `inlay_success`
3. `upgrade.global_success_rates`
4. `upgrade.global_failure_penalty`
5. `gui.default_mode`

### `gems/*.yml`

这里定义宝石本体，包括：

- `gem_type`
- `tier`
- `item_source`
- `stats`
- `ea_attributes`
- `socket_compatibility`
- `structured_presentation`
- `inlay_cost`
- `extract_cost`
- `extract_return`
- `upgrade`

其中 `item_source` 是宝石定义的必填核心字段。

- 缺失或无法解析时，该宝石定义会被拒绝加载
- 不再回退为任意默认原版物品

### `items/*.yml`

这里定义“哪些装备支持宝石系统”以及插槽规则。很多“为什么装备不能镶嵌”的问题，根因都在这里而不是在宝石定义本体。

### `gui/gem/default.yml`

这是主宝石 GUI，承担镶嵌与取出流程。当前关键槽位包括：

- `target_item`: `10`
- `socket_info`: `19`
- `socket_slots`: `12, 13, 14, 15, 21, 22, 23`
- `preview_display`: `16`
- `socket_summary`: `25`
- `confirm`: `34`
- `mode_inlay`: `39`
- `mode_extract`: `40`

### `gui/open/default.yml`

这是独立开孔 GUI，当前关键槽位包括：

- `target_item`: `10`
- `opener_item`: `16`
- `socket_slots`: `12, 13, 14, 21, 22, 23`
- `socket_info`: `19`
- `preview_display`: `25`
- `confirm`: `30`

### `gui/upgrade/default.yml`

这是独立升级 GUI，当前关键槽位包括：

- `target_gem`: `10`
- `material_slots`: `12, 13, 14, 21, 22, 23`
- `level_info`: `19`
- `preview`: `16`
- `success_rate`: `25`
- `confirm`: `30`

## 当前命令入口

Gem 根命令为 `/emakigem`，别名为 `/egem`、`/eg`。

### 玩家常用命令

```text
/emakigem
/emakigem gui inlay
/emakigem gui extract
/emakigem gui open
/emakigem gui upgrade
/emakigem open
/emakigem inlay
/emakigem extract
/emakigem upgrade
```

### 管理命令

```text
/emakigem help
/emakigem reload
/emakigem give gem <id> [player] [amount]
/emakigem give opener <id> [player] [amount]
/emakigem inspect [player]
/emakigem clearstate
```

### 当前权限节点

`plugin.yml` 当前显式声明：

- `emakigem.use`
- `emakigem.reload`
- `emakigem.admin`

## 安装成功后的最小验证清单

### 启动层面

至少确认：

1. 不再出现缺失 `EmakiCoreLib` 的依赖错误。
2. `plugins/EmakiGem/` 目录已经生成。
3. `gems/`、`items/`、`gui/`、`conditions/` 都已正常落盘。

### 命令层面

建议至少测试：

1. `/emakigem help`
2. `/emakigem`
3. `/emakigem gui open`
4. `/emakigem gui upgrade`

### 物品层面

建议再做两组基础验证：

1. 给自己一颗默认宝石
   ```text
   /emakigem give gem ruby_attack
   ```
2. 给自己一个默认开孔器
   ```text
   /emakigem give opener attack_drill
   ```

然后分别测试：

- 主宝石 GUI 的镶嵌 / 取出流程
- 独立开孔 GUI 的开孔流程
- 独立升级 GUI 的升级流程

## 当前版本需要注意的地方

## 1. 开孔与升级都已经整理成独立 GUI 流程

当前应该这样理解：

- 镶嵌 / 取出：主宝石 GUI
- 开孔：独立开孔 GUI
- 升级：独立升级 GUI

不要再把“副手右键开孔”“手持宝石直接升级”之类的描述当成主流程。

## 2. `/emakigem` 的默认模式只受 `gui.default_mode` 控制

当前 `config.yml` 的 `gui.default_mode` 只定义默认打开模式，例如 `inlay` 或 `extract`。开孔和升级仍然是独立 GUI，而不是把所有模式无差别揉进一个默认入口。

## 3. 升级 GUI 默认不会自动帮你预载主手宝石

当前升级流程更强调玩家在升级 GUI 中明确放入目标宝石和材料，

## 4. 开孔器与插槽匹配是显式规则，不是只看道具名字

当前开孔器是否有效，取决于：

- 开孔器本身是否被定义
- `opens_gem_types` 是否能匹配装备上的预留槽
- 装备是否还有可开启的槽位

所以“拿着一个看起来像开孔器的物品没反应”时，不要只盯着显示名看。

## 5. 失败惩罚和返还逻辑已经是明确配置项

无论是镶嵌失败还是升级失败，当前实现都更偏向“按配置解释结果”，而不是“靠玩家经验猜测”。尤其涉及：

- `inlay_success.failure_action`
- `extract_return`
- `upgrade.failure_penalty`

这些都应该回到配置与运行时优先级去理解。

## 经济与属性接入的现实建议

### 如果你暂时不想接战斗属性

那就只装 `EmakiCoreLib` + `EmakiGem`，先把 GUI、插槽、开孔和升级流程跑通。

### 如果你想让宝石真正影响战斗

建议把 `EmakiAttribute` 一起安装。这样你更容易分清：

- Lore 展示
- 物品层状态
- 实际战斗属性

### 如果你要启用货币成本

不要只看 Gem 本体，要同时确认：

1. 你的宝石定义里已经配置成本
2. 对应 provider 在运行环境中可用
3. CoreLib 侧相关经济集成已正常工作

## 下一步建议阅读

1. [EmakiGem](./EmakiGem.md)
2. [EmakiGem-Gem-System](./EmakiGem-Gem-System.md)
3. [EmakiGem-Socket-System](./EmakiGem-Socket-System.md)
4. [EmakiGem-Opener-System](./EmakiGem-Opener-System.md)
5. [EmakiGem-Upgrade-System](./EmakiGem-Upgrade-System.md)
6. [EmakiGem-GUI-Templates](./EmakiGem-GUI-Templates.md)
7. [EmakiGem-FAQ](./EmakiGem-FAQ.md)
