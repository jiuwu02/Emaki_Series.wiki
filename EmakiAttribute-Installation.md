# EmakiAttribute 安装指南

本页只按当前源码与默认资源说明 `EmakiAttribute 3.2.0` 的真实安装口径，重点是依赖、首启目录、默认配置入口和最小验证步骤。

## 当前版本基线

| 项目 | 当前要求 | 依据 |
| ---- | ---- | ---- |
| 插件版本 | `3.2.0` | `EmakiAttribute/pom.xml` |
| Java | `21` | 根 `pom.xml` |
| 服务端 API | `1.21.11-R0.1-SNAPSHOT` | 根 `pom.xml` |
| 硬依赖 | `EmakiCoreLib` | `plugin.yml -> depend` |
| 软依赖 | `MythicMobs`、`PlaceholderAPI`、`MMOItems` | `plugin.yml -> softdepend` |

## 安装前先理解当前依赖关系

```mermaid
graph LR
    core["EmakiCoreLib<br/>必装"]
    mythic["MythicMobs<br/>可选"]
    papi["PlaceholderAPI<br/>可选"]
    mmo["MMOItems<br/>可选"]
    attr["EmakiAttribute 3.2.0"]

    core --> attr
    mythic -.->|"怪物 / 技能桥接"| attr
    papi -.->|"占位符输出"| attr
    mmo -.->|"装备属性读取"| attr
```

### 这张图在当前源码里的含义

1. 没有 `EmakiCoreLib`，Attribute 不能启动。
2. 没有 `PlaceholderAPI`，只是不注册 `%emakiattribute_*%` 占位符。
3. 没有 `MMOItems`，不会影响 Attribute 本体启动，只是少了 MMOItems 属性桥接。
4. 没有 `MythicMobs`，不会影响 Attribute 本体启动，只是少了 Mythic 伤害与条件桥接。

## 标准安装步骤

### 1. 先放入前置

至少确认：

1. `EmakiCoreLib` 已安装并成功启动。
2. 服务端使用 Java 21。
3. 你要放入的 `EmakiAttribute` JAR 与当前版本线一致。

### 2. 放入插件

```text
plugins/
├── EmakiCoreLib-3.2.0.jar
└── EmakiAttribute-3.2.0.jar
```

如果需要外部生态联动，再额外加入：

```text
plugins/
├── PlaceholderAPI-*.jar
├── MMOItems-*.jar
└── MythicMobs-*.jar
```

### 3. 首次启动后核对默认资源

当前源码会释放以下主要文件：

```text
plugins/EmakiAttribute/
├── attribute_balance.yml
├── config.yml
├── attributes/
│   ├── attack_speed.yml
│   ├── attack_speed_vanilla.yml
│   ├── attribute_power.yml
│   ├── ...
│   └── spell_defense.yml
├── conditions/
│   ├── default_bind.yml
│   ├── default_equipment_level.yml
│   ├── forge.yml
│   └── strengthen.yml
├── damage_types/
│   ├── physical.yml
│   ├── projectile.yml
│   └── spell.yml
├── lang/
│   └── zh_CN.yml
└── lore_formats/
    ├── default_flat.yml
    ├── default_percent.yml
    ├── default_regen.yml
    └── default_resource.yml
```

> [!IMPORTANT]
> 当前默认资源目录里有 `42` 份属性定义文件。不要再按旧文档去找 `profiles/global.yml` 作为默认属性入口；当前默认档案来自 `config.yml -> default_profile`。

## 首启后最应该先看的文件

### `config.yml`

当前主配置的核心字段是：

- `config_version`
- `language`
- `hard_lock_damage`
- `default_damage_type`
- `regen_interval_ticks`
- `sync_delay_ticks`
- `default_profile.resources`
- `default_profile.attributes`
- `synthetic_hit_feedback`
- `allowed_damage_causes`

需要特别注意：

1. 当前 bundled `config.yml` 没有单独的 `debug: false` 开关。
2. 资源定义现在直接写在 `default_profile.resources` 下，不再通过独立 `profiles/*.yml` 文件提供默认值。
3. 默认的生命/法力回复基线来自 `default_profile.attributes.health_regen` 与 `default_profile.attributes.mana_regen`。

### `attributes/*.yml`

这里定义每个属性的：

- `id`
- `display_name`
- `value_kind`
- `target_type`
- `target_id`
- `default_value`
- `min_value` / `max_value`
- `lore_format_id`
- `attribute_power`
- 可选的 `mmoitems_stat`

如果你怀疑某个属性不显示、不参与快照或不进入桥接，优先看这里。

### `damage_types/*.yml`

这里定义物理、投射物、法术三条伤害线的：

- 基础伤害流程
- 参与的属性
- 阶段修正
- 命中后动作

### `attribute_balance.yml`

这里维护战斗力权重、属性分组与摘要，不是玩家运行时数据文件。

### `lore_formats/*.yml`

这里控制不同类型属性的展示格式。当前默认已经有：

- `default_flat`
- `default_percent`
- `default_regen`
- `default_resource`

## 当前命令入口

主命令：

- `/emakiattribute`
- 别名：`/eattribute`、`/ea`

当前主要子命令：

```text
/emakiattribute help
/emakiattribute reload
/emakiattribute resync [player|all]
/emakiattribute preview [player] [slot]
/emakiattribute dump [player]
/emakiattribute debug [player] [action]
/emakiattribute lint
```

需要特别注意：

1. `reload` 当前是异步重载流程，不是瞬时同步命令。
2. `preview` / `dump` / `debug` 需要 `emakiattribute.debug` 或 `emakiattribute.admin`。
3. `lint` 需要 `emakiattribute.reload` 或 `emakiattribute.admin`。

## 安装成功后的最小验证清单

### 启动层面

至少确认：

1. 不再出现缺失 `EmakiCoreLib` 的依赖错误。
2. `plugins/EmakiAttribute/` 已生成核心目录与语言文件。
3. 控制台没有持续报属性定义、伤害类型或 Lore 模板加载失败。

### 命令层面

建议至少测试：

```text
/emakiattribute help
/emakiattribute lint
```

如果你是管理员，再额外测试：

```text
/emakiattribute preview
/emakiattribute dump
/emakiattribute debug
```

### 功能层面

建议至少验证：

1. 玩家加入后生命值能正常同步。
2. 换装后 `resync` 能刷新属性快照。
3. 安装 PlaceholderAPI 后，占位符能读取 `%emakiattribute_physical_attack%` 之类的值。

## 当前版本最容易和旧资料冲突的地方

### 1. 默认档案入口已经收敛到 `config.yml -> default_profile`

当前源码会把默认资源和属性基线从 `config.yml` 直接读进 `DefaultProfileRegistry`。  
旧文档里那种“去改 `profiles/global.yml`”的说法，已经不再适合作为当前主路径。

### 2. bundled `config.yml` 没有单独 `debug` 开关

当前调试主要通过命令与语言输出控制，而不是靠一个顶层 `debug: false` 字段。

### 3. 当前默认属性数量是 `42`

旧文档里常见的 `43+` 口径已经和当前 `attributes/` 目录不一致。  
如果后续源码新增属性，再同步更新文档数量，不要继续沿用模糊写法。

## 建议的首轮配置顺序

### 如果你只是想先跑通 Attribute

建议按这个顺序：

1. 不改 `config.yml`
2. 先执行 `/emakiattribute lint`
3. 再执行 `/emakiattribute preview`
4. 最后在联动模块里验证属性是否被正确写入

### 如果你要接 MMOItems / MythicMobs

建议顺序：

1. 先确认 Attribute 单独运行正常
2. 再接入外部插件
3. 用 `/emakiattribute dump` 和调试命令检查桥接结果

## 相关页面

- [EmakiAttribute](./EmakiAttribute.md)
- [EmakiAttribute-Commands-and-Permissions](./EmakiAttribute-Commands-and-Permissions.md)
- [EmakiAttribute-Attribute-System](./EmakiAttribute-Attribute-System.md)
- [EmakiAttribute-Damage-Engine](./EmakiAttribute-Damage-Engine.md)
- [EmakiAttribute-Resources](./EmakiAttribute-Resources.md)
- [EmakiAttribute-Integrations](./EmakiAttribute-Integrations.md)
