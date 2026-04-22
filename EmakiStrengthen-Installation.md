# EmakiStrengthen 安装指南

本页说明如何按当前源码落地 `EmakiStrengthen 3.2.0`。重点覆盖真实依赖、默认资源、首启检查、命令入口，以及和旧版资料最容易冲突的地方。

## 当前版本基线

| 项目 | 当前要求 | 依据 |
| ---- | ---- | ---- |
| 插件版本 | `3.2.0` | `EmakiStrengthen/pom.xml` |
| Java | `21` | 根 `pom.xml` |
| 服务端 API | `1.21.11-R0.1-SNAPSHOT` | 根 `pom.xml` |
| 硬依赖 | `EmakiCoreLib` | `plugin.yml -> depend` |
| 软依赖 | `EmakiAttribute`、`PlaceholderAPI` | `plugin.yml -> softdepend` |

## 先理解 Strengthen 当前在整套仓库里的位置

```mermaid
graph LR
    core["EmakiCoreLib<br/>必装"]
    attr["EmakiAttribute<br/>可选"]
    papi["PlaceholderAPI<br/>可选"]
    forge["EmakiForge<br/>可选协作模块"]
    strengthen["EmakiStrengthen 3.2.0"]

    core --> strengthen
    attr -.->|"属性桥接"| strengthen
    papi -.->|"文本与条件生态"| strengthen
    forge -.->|"装备成长链协作"| strengthen
```

### 这张图需要怎么理解

1. `EmakiCoreLib` 是真正的硬前置。
2. `EmakiAttribute` 不是硬依赖，但会影响强化后的属性接入与战斗侧表现。
3. `EmakiForge` 不是 Strengthen 的 `plugin.yml` 前置，不过如果你的装备成长线要先锻造再强化，两个模块会在物品层装配上协作。
4. `PlaceholderAPI` 不是必装，但对动作文本与条件生态扩展有帮助。

## 推荐安装方案

### 方案一：最小强化环境

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
└── EmakiStrengthen-3.2.0.jar
```

这种方式可以先把强化、星级、成功率、锻印、材料槽逻辑全部跑通。

### 方案二：接入属性体系

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
├── EmakiAttribute-3.2.0.jar
└── EmakiStrengthen-3.2.0.jar
```

适合你希望强化结果能和属性战斗体系直接联动。

### 方案三：完整装备成长链

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
├── EmakiAttribute-3.2.0.jar
├── EmakiForge-3.2.0.jar
└── EmakiStrengthen-3.2.0.jar
```

适合先锻造、再强化的完整装备成长路径。

## 标准安装步骤

### 1. 先放入前置

至少保证：

1. `EmakiCoreLib` 已经放入 `plugins/`
2. 服务器使用 Java 21
3. 你要安装的 Strengthen JAR 版本和当前文档版本线一致

### 2. 首次启动后核对默认资源

当前源码默认会释放以下文件：

```text
plugins/EmakiStrengthen/
├── config.yml
├── gui/
│   └── strengthen_gui.yml
├── lang/
│   └── zh_CN.yml
└── recipes/
    ├── armor_guard.yml
    ├── generic_visual.yml
    ├── offhand_focus.yml
    ├── weapon_physical.yml
    ├── weapon_projectile.yml
    └── weapon_spell.yml
```

> [!IMPORTANT]
> 当前默认资源中没有 `data/players/` 目录，也没有 `release_default_data` 这样的全局开关。请不要把其他模块的目录结构和配置字段直接套到 Strengthen 上。

## 首启后必须认识的三个文件区域

### `config.yml`

Strengthen 当前默认全局配置很收敛，主要只有：

- `config_version`
- `language`
- `local_broadcast_radius`
- `success_rates`

也就是说，很多旧版说明里那些“看起来像全局配置”的能力，在当前实现里其实已经下沉到配方或运行时逻辑里，而不是继续堆在 `config.yml`。

### `recipes/*.yml`

Strengthen 的绝大多数业务行为都在配方里定义，包括：

- `match`
- `limits`
- `success_rates`
- `economy`
- `stat_lines`
- `stars`
- `presentation`

如果你发现强化结果和预期不符，优先看配方，而不是先怀疑 `config.yml`。

### `gui/strengthen_gui.yml`

当前强化 GUI 的关键槽位包括：

- `target_item`: `13`
- `preview_display`: `15`
- `material_input_1`: `19`
- `material_input_2`: `20`
- `temper_display`: `22`
- `material_input_3`: `29`
- `material_input_4`: `30`
- `confirm`: `40`

这套槽位设计说明当前 Strengthen 是非常明确的“GUI 投料式流程”，不是旧版背包自动补材思路。

## 当前命令入口

Strengthen 根命令为 `/emakistrengthen`，别名为 `/estrengthen`、`/es`。

### 玩家常用命令

```text
/emakistrengthen help
/emakistrengthen open
```

### 管理命令

```text
/emakistrengthen reload
/emakistrengthen inspect [player]
/emakistrengthen refresh [player]
/emakistrengthen setstar <star> [recipe]
/emakistrengthen clearstate
/emakistrengthen clearcrack
/emakistrengthen givecatalyst <id> [amount] [player]
```

### 当前权限节点

`plugin.yml` 中显式声明：

- `emakistrengthen.use`
- `emakistrengthen.reload`
- `emakistrengthen.admin`

更细粒度的管理逻辑由命令路由内部继续控制。

## 安装成功后的最小验证清单

### 启动层面

至少满足：

1. 不再出现 “requires plugin EmakiCoreLib” 错误。
2. `plugins/EmakiStrengthen/` 目录已经生成。
3. 配方文件和 GUI 模板都能正常落盘。

### 功能层面

至少测试：

1. `/emakistrengthen help`
2. `/emakistrengthen open`
3. 放入一件能命中配方的装备
4. GUI 中放入需要的材料
5. 检查预览中是否能看到目标星级、成功率与展示变化

### 管理层面

建议额外测试：

1. `/emakistrengthen inspect`
2. `/emakistrengthen refresh <player>`

这样能快速区分“配方没命中”和“历史物品没重建”。

## 当前版本需要注意的地方

## 1. 当前材料结算以 GUI 中实际投放的材料为准

这是 Strengthen 当前最重要的认知变化之一。旧资料里常把强化写成“只要背包里有材料就行”或“某些材料是可选的所以不放也没问题”，但当前实现更偏向：

- GUI 中有什么，就按 GUI 计划校验什么
- 材料与保护、锻印等逻辑都围绕这套计划展开

所以你配置材料时，不能只看字段名字，还要结合 GUI 流程和运行时校验方式一起理解。

## 2. 失败惩罚不是简单的“碎装”

当前默认强化路线不是旧式碎装流，而是围绕：

- 掉星
- 锻印累积
- 保护材料

来设计失败后果。尤其在高星区间，理解当前 `ChanceCalculator` 的行为比死记某个旧版宣传描述更重要。

## 3. `optional: true` 不该再被简单理解为“完全不用放”

特别是在保护材料、锻印加成材料等场景下，旧版对“optional”的解释很容易误导。当前更稳妥的做法是：

1. 先看该材料是否被当前星级纳入材料计划
2. 再看运行时是否要求它出现在 GUI 中
3. 最后看它对成功率、保护或锻印有什么作用

## 4. 配方层展示建议尽量往结构化展示靠

当前 `stat_lines`、`presentation` 已经允许你把很多强化展示写成可排序、可回退的结构，而不是在最终 Lore 上做不可逆硬拼接。

## 首轮配置建议

### 如果你只是想先跑通默认强化

建议顺序：

1. 不改 `config.yml`
2. 选择一份默认配方，例如 `weapon_physical.yml`
3. 用一件能命中该配方的装备测试
4. 验证 GUI 槽位与材料流程

### 如果你要开始自定义配方

建议顺序：

1. 先改 [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)
2. 再改 [EmakiStrengthen-Strengthening-System](./EmakiStrengthen-Strengthening-System.md) 涉及的成长与失败逻辑
3. 最后再改 [EmakiStrengthen-Workflow](./EmakiStrengthen-Workflow.md) 中的玩家流程说明

## 更新旧服时的处理建议

### 先重载，再刷新历史物品

如果你改了配方、展示或材料计划，推荐至少执行：

```text
/emakistrengthen reload
/emakistrengthen refresh <player>
```

这样能尽快验证：

- 配置是否读入成功
- 在线玩家背包中的强化层是否已被刷新

### 不要把旧 `skill_*` 习惯继续带进来

如果你的属性体系已经更新到当前版本，旧属性命名习惯可能已经不再成立。涉及属性联动时，优先回到：

- [EmakiAttribute-Attribute-System](./EmakiAttribute-Attribute-System.md)
- [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)

核对当前真实属性 ID。

## 下一步建议阅读

1. [EmakiStrengthen](./EmakiStrengthen.md)
2. [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)
3. [EmakiStrengthen-Strengthening-System](./EmakiStrengthen-Strengthening-System.md)
4. [EmakiStrengthen-Workflow](./EmakiStrengthen-Workflow.md)
5. [EmakiStrengthen-FAQ](./EmakiStrengthen-FAQ.md)
