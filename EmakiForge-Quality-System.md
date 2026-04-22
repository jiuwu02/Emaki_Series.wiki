# Forge 品质系统

品质系统是当前 Forge 的随机结果层。它负责把一次合法锻造，进一步判定为：

- 哪个品质档位
- 对 `stat_contribution` 乘以多少倍率
- 是否触发保底
- 是否触发品质动作
- 是否给成品加结构化前缀

## 当前品质配置来源

品质相关数据当前来自两层：

### 1. 全局 `config.yml`

`EmakiForge/src/main/resources/config.yml` 当前提供：

- `quality.tiers`
- `quality.default_tier`
- `quality.guarantee`
- `quality.item_meta`

### 2. 配方级 `quality`

`recipes/*.yml` 可单独覆盖：

- `enabled`
- `custom_pool`
- `guarantee.enabled`
- `guarantee.attempts`
- `guarantee.minimum`

## 当前全局品质配置示例

```yaml
quality:
  tiers:
    - "平庸-60-1.0"
    - "精良-30-1.05"
    - "有缺-10-0.95"
    - "优质-5-1.1"
    - "无暇-2-1.15"
    - "完美-1-1.2"

  default_tier: "平庸"

  guarantee:
    enabled: true
    threshold: 60
    minimum: "无暇"
```

## 当前品质层数据结构

`QualitySettings.QualityTier` 当前只包含三个核心字段：

| 字段 | 说明 |
| ---- | ---- |
| `name` | 品质名称 |
| `weight` | 权重 |
| `multiplier` | 数值倍率 |

### 当前默认品质池

| 品质 | 权重 | 倍率 |
| ---- | ---- | ---- |
| 平庸 | `60` | `1.0` |
| 精良 | `30` | `1.05` |
| 有缺 | `10` | `0.95` |
| 优质 | `5` | `1.1` |
| 无暇 | `2` | `1.15` |
| 完美 | `1` | `1.2` |

### 当前排序语义

品质列表的顺序不只是显示顺序，它还隐含了“高低档位”关系。保底和 `minimum` 品质修正会参考这个顺序。

## 品质如何影响最终结果

### 1. 影响数值倍率

当前品质倍率直接作用于材料的 `stat_contribution` 聚合结果。

示例：

- 某材料贡献 `physical_damage = 10`
- 若命中 `优质`，倍率为 `1.1`
- 最终用于展示与结果层的数值会提高

### 2. 影响展示

当前全局品质展示推荐写在：

```yaml
quality:
  item_meta:
    enabled: true
    tiers:
      完美:
        structured_presentation:
          name_contributions:
            - slot_id: "forge.quality.prefix"
              position: "PREFIX"
              order: 100
              content_template: "<color:#FFD700>[完美]</color>"
```

### 3. 影响动作

当前 `quality.item_meta.tiers.<品质>.action` 可以配置品质动作，例如：

```yaml
action:
  - 'broadcastmessage text="<color:#FFD700>%player_name%锻造出了一个完美品质的<show_item></color>"'
```

## 当前推荐展示方式

`QualitySettings` 当前支持的展示入口：

| 入口 | 当前状态 |
| ---- | ---- |
| `structured_presentation` | 推荐主路径 |
| `name_modifications` / `name_actions` | 可用 |
| `lore_actions` | 可用 |

### 为什么现在推荐 `structured_presentation`

- 可以和结果层、材料层稳定叠加
- 和 Strengthen / Gem 展示不容易打架
- 删除 Forge 层时更适合整体回退

## 保底机制

当前 Forge 的保底分成全局与配方级两套字段：

### 全局保底

```yaml
quality:
  guarantee:
    enabled: true
    threshold: 60
    minimum: "无暇"
```

### 配方级保底

```yaml
quality:
  enabled: true
  guarantee:
    enabled: true
    attempts: 60
    minimum: "无暇"
```

### 当前实现差异

- 全局配置里字段名是 `threshold`
- 配方配置里字段名是 `attempts`

当前 `Recipe.QualityConfig` 会把配方侧解析为：

- `guaranteeEnabled`
- `guaranteeAttempts`
- `guaranteeMinimum`

## 当前保底逻辑如何工作

`QualityCalculationService` 的关键处理顺序可以概括为：

```mermaid
flowchart TD
    start["开始品质判定"] --> force{"存在 force 修正器?"}
    force -->|"是"| forced["直接使用 force 品质"]
    force -->|"否"| guarantee{"保底启用且计数达到阈值?"}
    guarantee -->|"是"| guaranteed["先取保底最低品质"]
    guarantee -->|"否"| roll["从品质池加权抽取"]
    guaranteed --> apply["再应用 minimum / 其他修正"]
    roll --> apply
    forced --> end["得到最终品质"]
    apply --> end
```

### 当前保底计数存储位置

Forge 会通过 `playerDataStore()` 记录每个玩家、每条配方的保底计数。

### 当前计数更新规则

`applyGuaranteeOutcome(...)` 会在锻造后根据结果更新计数：

- 若这次结果低于保底最低档位，则计数递增
- 若达到或超过保底最低档位，则计数重置
- 若本次已触发保底，也会重置
- 若本次是 `force` 修正品质，则不参与保底计数更新

## 配方级自定义品质池

如果某条配方写了：

```yaml
quality:
  enabled: true
  custom_pool:
    - "普通-100-1.0"
    - "优秀-50-1.2"
    - "稀有-10-1.5"
```

那么这条配方将优先使用自己的品质池，而不是全局 `quality.tiers`。

### 当前自定义品质池的意义

适合：

- 活动配方
- 特殊副本掉落配方
- 限定高端装备线

## 材料对品质的修正

材料效果中的 `quality_modify` 会生成 `ForgeMaterial.QualityModifier`：

| 模式 | 当前含义 |
| ---- | ---- |
| `force` | 直接指定品质 |
| `minimum` | 至少达到某品质 |

### 推荐理解

- `force` 是“覆盖”
- `minimum` 是“抬底”

## 当前全局品质元数据配置

当前 `config.yml` 里的品质展示与动作写法大致如下：

```yaml
item_meta:
  enabled: true
  tiers:
    有缺:
      structured_presentation:
        name_contributions:
          - slot_id: "forge.quality.prefix"
            position: "PREFIX"
            order: 100
            content_template: "<color:#733333>[有缺]</color>"
    无暇:
      structured_presentation:
        name_contributions:
          - slot_id: "forge.quality.prefix"
            position: "PREFIX"
            order: 100
            content_template: "<color:#4B64C8>[无暇]</color>"
      action:
        - 'broadcastmessage text="<color:#4B64C8>%player_name%锻造出了一个无暇品质的<show_item></color>"'
```

## 当前最该注意的三个实现细节

### 1. 结果展示在品质之后稳定贴边

配置注释已经明确写出：品质元数据会在结果元数据和材料元数据之后执行，因此前缀 / 后缀位置更稳定。

### 2. 保底最低档位找不到时会回退到全局最低档位

如果你在配方的 `custom_pool` 中写了保底最低品质，但该名字在池子里不存在，当前实现会回退到全局最小品质。

## 当前策划建议

1. 把品质档位视为“锻造结果层”，不要把所有稀有感都压到材料上。
2. 用 `structured_presentation` 写品质前缀，减少和其他系统抢名称控制权。
3. 高品质广播放在品质动作里，而不是放在配方通用 `success` 里。

## 相关页面

- [EmakiForge-Recipes](./EmakiForge-Recipes.md)
- [EmakiForge-Materials-and-Blueprints](./EmakiForge-Materials-and-Blueprints.md)
- [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
