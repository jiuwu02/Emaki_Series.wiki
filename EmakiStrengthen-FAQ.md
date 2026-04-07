# EmakiStrengthen FAQ

## 为什么某件装备放进去还是提示不能强化

优先检查两件事：

1. 这件物品能不能被 CoreLib 识别出有效来源
2. 它能不能命中某条可用的强化画像

如果来源没识别到，会报 `no_source`；如果来源存在但规则和回退都没命中画像，会报 `no_profile`。

## 为什么失败了没有碎装备

这是当前版本的明确设计。

Strengthen 走的是“掉星 + 裂痕 + 复冲”的路线，而不是直接碎装或清空物品。

## 为什么裂痕越高，反而感觉越容易成功

因为裂痕本来就会提供成功率补正。

默认每层裂痕额外提供 `+5%` 成功率，这就是它存在的核心意义之一。

## 为什么到了 +8 以后突然还要额外材料

因为默认规则中高段强化被设计成“突破段”：

- `+8`、`+9` 需要 `breakthrough_catalyst_basic`
- `+10` 及以上需要 `breakthrough_catalyst_advanced`

这部分是画像外的流程门槛，由突破材角色控制。

## 为什么我改了画像文件却没马上生效

因为在线玩家背包里已有的强化物品需要重建。

改完 `profiles/`、`rules/`、`materials/` 或 `gui/` 后，建议直接执行：

```text
/emakistrengthen reload
```

它会重新加载资源并刷新在线玩家背包中的强化层。

## 为什么副手画像好像没有真正加成

检查你当前 `profiles/offhand_focus.yml` 里是不是还在使用：

- `skill_damage_bonus`
- `skill_cdr`
- `skill_crit_rate`

如果你的 `EmakiAttribute` 已经移除了 `skill_*` 属性，这个默认副手画像就需要你自己改成现在仍存在的属性 ID。

## 为什么我看不到 Strengthen 的独立占位符文档

因为当前版本没有独立的 Strengthen PlaceholderAPI 扩展实现。

也就是说，Strengthen 目前不是靠一套对外 PAPI 占位符来工作，而是主要通过物品装配层与 GUI / 动作系统协作。
