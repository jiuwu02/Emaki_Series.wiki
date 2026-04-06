# EmakiForge 品质系统

品质系统(Quality System)为锻造结果引入了 **随机品质等级(Tier)** 机制。每次锻造会根据权重随机 roll 出一个品质，不同品质对应不同的倍率(multiplier)，影响最终成品的属性加成、名称前缀和特殊动作。

---

## 目录

- [EmakiForge 品质系统](#emakiforge-品质系统)
  - [目录](#目录)
  - [品质配置结构](#品质配置结构)
    - [QualityTier — 品质等级](#qualitytier--品质等级)
  - [全局配置 (config.yml)](#全局配置-configyml)
    - [tiers 品质池](#tiers-品质池)
    - [default\_tier 默认品质](#default_tier-默认品质)
    - [guarantee 保底机制](#guarantee-保底机制)
    - [item\_meta 品质元数据](#item_meta-品质元数据)
  - [配方级覆盖](#配方级覆盖)
  - [品质计算流程](#品质计算流程)
  - [品质在装配中的使用](#品质在装配中的使用)

---

## 品质配置结构

品质系统最终会根据以下配置项工作：


### QualityTier — 品质等级

每个品质等级至少需要以下信息：


| 字段         | 类型   | 说明                                          |
| ------------ | ------ | --------------------------------------------- |
| `name`       | String | 品质名称（如 "平庸"、"精良"、"无暇"、"完美"） |
| `weight`     | int    | **权重值**（必须 > 0），数值越大越容易被选中  |
| `multiplier` | double | **倍率**，应用于属性值的乘法系数              |

**字符串格式：** `"名称-权重-倍率"`，例如：
- `"普通-100-1.0"` → name=普通, weight=100, multiplier=1.0x
- `"完美-1-1.2"` → name=完美, weight=1, multiplier=1.2x
- `"有缺-10-0.95"` → name=有缺, weight=10, multiplier=0.95x

---

## 全局配置 (config.yml)

品质系统的主配置位于 EmakiForge 的 `config.yml` 中：

### tiers 品质池

```yaml
quality:
  tiers:
    - "平庸-60-1.0"       # 60% 概率，1.0x 倍率
    - "精良-30-1.05"      # 30% 概率，1.05x 倍率
    - "有缺-10-0.95"      # 10% 概率，0.95x 倍率（减益品质）
    - "优质-5-1.1"        # 5% 概率，1.1x 倍率
    - "无暇-2-1.15"       # 2% 概率，1.15x 倍率
    - "完美-1-1.2"        # 1% 概率，1.2x 倍率
```

**概率计算方式：** 权重总和 = 60+30+10+5+2+1 = **108**

| 品质 | 权重 | 实际概率 | 倍率  | 含义     |
| ---- | ---- | -------- | ----- | -------- |
| 平庸 | 60   | 55.6%    | 1.0x  | 普通     |
| 精良 | 30   | 27.8%    | 1.05x | 轻微提升 |
| 有缺 | 10   | 9.3%     | 0.95x | 轻微减益 |
| 优质 | 5    | 4.6%     | 1.1x  | 较好     |
| 无暇 | 2    | 1.9%     | 1.15x | 稀有     |
| 完美 | 1    | 0.9%     | 1.2x  | 极其稀有 |

### default_tier 默认品质

```yaml
quality:
  default_tier: "平庸"
```

当品质 roll 失败或无法确定品质时使用的回退品质。

### guarantee 保底机制

保底机制确保玩家在连续多次未获得高品质后，必定获得一个不低于指定等级的品质。

```yaml
quality:
  guarantee:
    enabled: true               # 是否启用保底
    threshold: 60                # 保底阈值（重试次数上限）
    minimum: "无暇"              # 保底最低保证品质
```

**保底算法：**

```
1. 正常按权重 roll 一个品质
    │
2. 如果 roll 出的品质低于 minimum（或在 threshold 次内一直 roll 出低品质）
    │
3. 触发保底：直接返回 minimum 对应的 QualityTier
    │
4. 重试计数器归零
```

> **注意：** `threshold` 的含义是「最大尝试次数」。如果在 `threshold` 次内未能 roll 出 ≥`minimum` 的品质，则强制返回 `minimum` 品质。

**实际效果示例（threshold=60, minimum="无暇"）：**
- 无暇及以上品质的自然总概率 ≈ 2.9%（无暇 1.9% + 完美 0.9%）
- 大多数情况下，玩家会在 60 次锻造内至少获得一次无瑕/完美
- 如果运气极差 60 次都没出，第 61 次必定为无瑕

### item_meta 品质元数据

品质元数据允许为每个品质等级单独配置**名称前缀**和**专属动作**：

```yaml
quality:
  item_meta:
    enabled: true                    # 启用品质元数据功能
    tiers:                           # 按品质名配置
      有缺:
        name_modifications:          # 名称修改
          - action: "prepend_prefix"
            value: "<color:#733333>[有缺]</color>"
        # action: [...]             # 该品质命中时触发的动作（可选）

      平庸:
        name_modifications:
          - action: "prepend_prefix"
            value: "<color:#999999>[平庸]</color>"

      精良:
        name_modifications:
          - action: "prepend_prefix"
            value: "<color:#1F871F>[精良]</color>"

      优质:
        name_modifications:
          - action: "prepend_prefix"
            value: "<color:#00FF00>[优质]</color>"

      无暇:
        name_modifications:
          - action: "prepend_prefix"
            value: "<color:#4B64C8>[无瑕]</color>"
        action:                           # 无暇专属动作！
          - 'broadcastmessage text="<color:#4B64C8>%player_name%锻造出了一个无暇品质的<show_item></color>"'

      完美:
        name_modifications:
          - action: "prepend_prefix"
            value: "<color:#FFD700>[完美]</color>"
        action:                           # 完美专属动作！
          - 'broadcastmessage text="<color:#FFD700>%player_name%锻造出了一个完美品质的<show_item></color>"'
```

**执行顺序说明：**
> 品质元数据会在**结果元数据（result.meta_actions）和材料元数据之后**执行。因此品质前缀/后缀与 Lore 会稳定地贴边显示在最前面/最后面。

**可用占位符：**
- `%player_name%` — 锻造者名称
- `<show_item>` / `%show_item%` — 成品的 HoverEvent 悬浮展示组件

---

## 配方级覆盖

每个配方的 `quality` 节可以覆盖全局设置：

```yaml
# recipes/flame_sword.yml
quality:
  enabled: true                     # true=使用下方配置; false=回退到全局 config.yml
  custom_pool: []                   # 空=使用全局 tiers; 非空=仅使用此池
  guarantee:
    enabled: true                  # 覆盖全局 guarantee.enabled
    attempts: 60                   # 覆盖全局 guarantee.threshold
    minimum: "无暇"                # 覆盖全局 guarantee.minimum
```

**合并优先级：** 配方级 > 全局级。如果配方级某字段未设置，则回退到全局值。

---

## 品质计算流程

品质计算阶段会按以下顺序进行：

```
1. 确定有效品质池
   ├─ recipe.quality.custom_pool 非空？→ 使用自定义池
   └─ 否则 → 使用全局 config.yml quality.tiers

2. 收集材料的品质修正（QualityModifier）
   ├─ 遍历所有放入的材料
   ├─ 检查是否有 type="quality_modify" 效果
   └─ 收集 force / minimum 类型的修正

3. 执行品质 Roll
   ├─ 按 weight 加权随机选择一个 tier
   ├─ 如果存在 force 修正 → 直接返回指定的 tier
   ├─ 如果存在 minimum 修正 且 roll 出更低品质 → 提升到 minimum
   └─ 如果启用了 guarantee 且未达标 → 重试（最多 threshold 次）

4. 返回最终 QualityTier
   ├── tier.name()      → 品质名称（如 "无暇"）
   ├── tier.multiplier() → 倍率（如 1.15）
   └── 用于后续属性缩放和元数据应用
```

---

## 品质在装配中的使用

品质 roll 结果通过以下路径影响最终成品：

```
QualityTier (name="无暇", multiplier=1.15)
    │
    ├── 1. 属性缩放
    │   所有 stat_contribution 的 value × 1.15
    │   例如：fire_damage 10 → 11.5
    │
    ├── 2. 名称前缀
    │   在已有名称前追加 "[无瑕]"
    │   最终："[无瑕]烈焰锻剑 [烈焰]"
    │
    ├── 3. 品质动作触发
    │   执行 item_meta.tiers.无暇.action 中的动作列表
    │   例如：全服广播 "%player_name%锻造出了无暇品质..."
    │
    └── 4. 注入上下文占位符
        %forge_quality% → "无暇"
        %forge_multiplier% → "1.15"（格式化后）
        %forge_multiplier_raw% → 1.15（原始 double）
```



