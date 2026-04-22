# EmakiAttribute MythicMobs 集成

本页介绍 EmakiAttribute 为 MythicMobs 插件注册的技能（Mechanics）和条件（Conditions）。

## 前置要求

- 安装 [MythicMobs](https://www.spigotmc.org/resources/mythicmobs.5702/) 插件
- 安装 EmakiAttribute 插件
- 确保 MythicMobs 在 EmakiAttribute 之后加载

安装完成后，EmakiAttribute 会自动向 MythicMobs 注册以下技能和条件，无需额外配置。

---

## 技能 (Mechanics)

### emaki_damage — 属性伤害技能

让 MythicMobs 的怪物或技能通过 EmakiAttribute 的伤害引擎造成属性化伤害。

**技能标识符：**
```
emaki_damage
emakiattribute_damage  (别名)
attribute_damage       (别名)
```

这三个名称功能完全相同，可以互换使用。

#### 可用参数

| 参数                        | 别名                                           | 类型    | 必填 | 默认值     | 说明                                                                            |
| --------------------------- | ---------------------------------------------- | ------- | ---- | ---------- | ------------------------------------------------------------------------------- |
| `damage`                    | `base`                                         | Double  | ✅    | 无         | 基础伤害值                                                                      |
| `damage_type`               | `type`                                         | String  | ❌    | `physical` | 伤害类型 ID                                                                     |
| `allow_critical`            | `critical`                                     | Boolean | ❌    | `true`     | 是否允许该次技能伤害进入暴击阶段                                                |
| `allow_target_dodge`        | `target_dodge` `allow_dodge` `dodge`           | Boolean | ❌    | `false`    | 是否允许目标用 `dodge_chance` 闪避本次伤害                                      |
| `calculate_target_defense`  | `target_defense` `calculate_defense` `defense` | Boolean | ❌    | `true`     | 是否计算目标防御阶段                                                            |
| `trigger_mythic_on_damaged` | `trigger_on_damaged` `mythic_on_damaged`       | Boolean | ❌    | `false`    | 是否额外派发 synthetic Bukkit 伤害事件，用于触发 MythicMobs 的 `onDamaged` 逻辑 |

#### 使用示例

**基础用法 — 怪物攻击时附带属性伤害：**
```yaml
FlameKing:
  Type: ZOMBIE
  Display: '&c烈焰之王'
  Health: 500
  Skills:
    # 攻击时造成10点物理属性伤害
    - emaki_damage{damage=10} @target ~onAttack
```

**指定伤害类型：**
```yaml
FireElemental:
  Type: BLAZE
  Skills:
    # 每3秒(60tick)造成25点法术伤害
    - emaki_damage{damage=25;damage_type=spell} @target ~onTimer:60
```

**配合变量和表达式：**
```yaml
DragonBoss:
  Type: ENDER_DRAGON
  Skills:
    # 根据等级动态调整伤害
    - emaki_damage{damage=<caster.level> * 2.5} @PIR{r=8} ~onTimer:100
```

**配合血量修饰符 — 低血量狂暴：**
```yaml
Berserker:
  Type: PIGLIN_BRUTE
  Health: 300
  Skills:
    # 血量低于50%时每次攻击额外造成45点伤害
    - emaki_damage{damage=45;damage_type=physical} @target ~onAttack <50%
```

**范围伤害：**
```yaml
DragonBreath:
  Type: WITHER
  Skills:
    # 对8格内所有玩家造成35点法术伤害
    - emaki_damage{damage=35;damage_type=spell} @PIR{r=8} ~onTimer:80
```

**关闭暴击和防御，但允许闪避并触发 onDamaged：**
```yaml
SkillDummy:
  Type: SKELETON
  Skills:
    - emaki_damage{damage=18;damage_type=physical;allow_critical=false;calculate_target_defense=false;allow_target_dodge=true;trigger_mythic_on_damaged=true} @target ~onTimer:40
```

#### 工作原理

当此技能触发时：

1. 获取攻击者（施法者）和目标实体
2. 以指定的 `damage` 值作为基础伤害
3. 使用指定的 `damage_type` 类型调用 EmakiAttribute 的伤害引擎
4. 伤害引擎会自动：
   - 读取攻击者的攻击属性进行加成
   - 读取防御者的防御属性进行减免
   - 处理暴击判定
   - 处理闪避判定
   - 计算最终伤害并应用
5. 触发 `EmakiAttributeDamageEvent` 事件（可被其他插件监听）

**与原版 damage 技能的区别：**

| 对比项    | damage 技能       | emaki_damage                  |
| --------- | ----------------- | ----------------------------- |
| 属性加成  | ❌ 不考虑          | ✅ 自动计算                    |
| 防御减免  | ❌ 不考虑          | ✅ 自动计算                    |
| 暴击/闪避 | ❌ 不支持          | ✅ 完整支持                    |
| 事件系统  | EntityDamageEvent | EmakiAttributeDamageEvent     |
| 数值平衡  | 固定数值          | 受 attribute_balance.yml 影响 |

---

## 条件 (Conditions)

### emaki_attribute — 属性条件检查

检查目标实体的属性值或资源状态是否满足指定条件。

**条件标识符：**
```
emaki_attribute
emakiattribute_attribute  (别名)
attribute_value          (别名)
attribute_resource       (别名)
```

这四个名称功能完全相同。

#### 可用参数

| 参数        | 别名       | 类型   | 必填     | 默认值    | 说明                     |
| ----------- | ---------- | ------ | -------- | --------- | ------------------------ |
| `attribute` | `id`       | String | ⚠️ 二选一 | 无        | 要查询的属性ID           |
| `resource`  | -          | String | ⚠️ 二选一 | 无        | 要查询的资源ID           |
| `field`     | -          | String | ❌        | `current` | 查询的字段（仅资源有效） |
| `operator`  | `compare`  | String | ❌        | `>=`      | 比较运算符               |
| `value`     | `min`, `v` | Double | ❌        | `0`       | 比较的目标值             |
| `value_2`   | `max`      | Double | ❌        | 无        | 目标值2（区间比较）      |

**注意：** `attribute` 和 `resource` 必须二选一。

#### 使用位置

条件必须写在独立的节点下，不能直接写在技能行里（除非使用行内条件语法）：

```yaml
MyMob:
  Type: ZOMBIE
  # 检查施法者自身条件
  Conditions:
    - emaki_attribute{...}

  # 检查目标实体条件
  TargetConditions:
    - emaki_attribute{...}

  # 检查触发者条件
  TriggerConditions:
    - emaki_attribute{...}

  Skills:
    - skill{...}
```

#### 条件动作（Condition Actions）

每个条件后面可以跟一个"动作"，决定条件满足/不满足时的行为：

| 动作                    | 说明                          |
| ----------------------- | ----------------------------- |
| `true`                  | （默认）条件满足时执行技能    |
| `false`                 | 条件满足时不执行技能          |
| `power X`               | 条件满足时将技能 power 乘以 X |
| `cast SkillName`        | 条件满足时额外执行指定技能    |
| `castinstead SkillName` | 条件满足时替换为执行该技能    |
| `orElseCast SkillName`  | 条件不满足时执行该技能        |

**示例：**
```yaml
TargetConditions:
  - emaki_attribute{id=physical_defense;operator=>;value=30} false
  # 目标防御>30时，不执行后续技能
```

#### 使用示例

**属性检查 — 只对低防目标生效：**
```yaml
WeakTargetStrike:
  Type: SKELETON
  Skills:
    - emaki_damage{damage=20} @target ~onCombat
  TargetConditions:
    # 只有目标防御低于10才触发
    - emaki_attribute{id=physical_defense;operator=<;value=10}
```

**资源状态检查 — 濒死处决：**
```yaml
Executioner:
  Type: WITHER_SKELETON
  Skills:
    - emaki_damage{damage=999} @target ~onTimer:40
  TargetConditions:
    # 目标生命百分比低于10%
    - emaki_attribute{resource=health;field=percentage;operator=<;value=10}
```

**组合条件 — 多重判断：**
```yaml
HeavyHitter:
  Type: IRON_GOLEM
  Skills:
    - emaki_damage{damage=100} @target ~onAttack
  TargetConditions:
    # 目标暴击率高于25%
    - emaki_attribute{id=physical_crit_rate;operator=>;value=25}
    # 且生命值高于50%
    - emaki_attribute{resource=health;field=percentage;operator=>;value=50}
```

**法力值检查 — 技能消耗限制：**
```yaml
ManaDrainSkill:
  Cooldown: 5
  Skills:
    - message{m="<red>法力不足!</red>"} @trigger ~onInteract
    - emaki_damage{damage=50;damage_type=physical} @target ~onInteract
  Conditions:
    # 玩家法力不足20时不允许使用
    - emaki_attribute{resource=mana;field=current;operator=<;value=20} orElseCast NoManaMessage
```

**条件动作 — 根据防御力调整伤害倍率：**
```yaml
AdaptiveStriker:
  Type: SPIDER
  Skills:
    - emaki_damage{damage=15} @target ~onAttack
  TargetConditions:
    # 高防御目标 -> 降低伤害
    - emaki_attribute{id=physical_defense;operator=>;value=30} power 0.5
```

**区间判断 — 攻击力适中检测：**
```yaml
BalancedFighter:
  Type: VINDICATOR
  Skills:
    - message{m="<yellow>对手实力相当!</yellow>"} @target ~onCombat
  TargetConditions:
    # 物理攻击在15~30之间
    - emaki_attribute{id=physical_attack;value=15;value_2=30}
```

#### 可用的字段（field 参数）

仅在使用 `resource` 参数时有效：

| 字段名        | 说明           | 示例返回值         |
| ------------- | -------------- | ------------------ |
| `current`     | 当前值         | 当前生命值         |
| `default_max` | 默认最大值     | 基础血量上限       |
| `bonus_max`   | 加成最大值     | 装备等带来的额外量 |
| `current_max` | 当前实际最大值 | 总上限             |
| `percentage`  | 百分比         | 当前占比           |

---

## 完整配置示例

### Boss 配置 — 多阶段战斗

```yaml
DarkKnight:
  Type: PIGLIN_BRUTE
  Display: '&8暗黑骑士'
  Health: 800
  Damage: 15

  Skills:
    # === 普通攻击 ===
    - emaki_damage{damage=15} @target ~onAttack

    # === 重劈（CD约8秒）— 仅在自身健康时使用 ===
    - emaki_damage{damage=45;damage_type=physical} @target ~onTimer:160
      Conditions:
        - emaki_attribute{resource=health;field=percentage;operator=>;value=30}

    # === 绝命一击 — 自身濒死时使用 ===
    - emaki_damage{damage=120;damage_type=physical} @target ~onTimer:40 <15%

    # === 法力燃烧 — 对高法力玩家 ===
    - emaki_damage{damage=25;damage_type=spell} @PIR{r=6} ~onTimer:100
      TargetConditions:
        - emaki_attribute{resource=mana;field=default_max;operator=>;value=200}

    # === 处决低防目标 ===
    - emaki_damage{damage=80} @target ~onTimer:60
      TargetConditions:
        - emaki_attribute{id=physical_defense;operator=<;value=10}

  KillMessage: '&e%victim% 被 &8暗黑骑士 &e斩杀了!'
```

### 智能 AI — 根据目标属性选择行为

```yaml
SmartMob:
  Type: SKELETON
  Display: '&7智能骷髅'
  Health: 150

  Skills:
    # 高防御目标 → 穿透攻击
    - skill{skill=Pierce_Arrow} @target ~onCombat
      TargetConditions:
        - emaki_attribute{id=physical_defense;operator=>;value=30}

    # 低防御目标 → 直接普攻
    - emaki_damage{damage=10} @target ~onCombat
      TargetConditions:
        - emaki_attribute{id=physical_defense;operator=<;value=30}

    # 濒死目标 → 处决
    - emaki_damage{damage=999} @target ~onTimer:20
      TargetConditions:
        - emaki_attribute{resource=health;field=percentage;operator=<;value=10}

    # 成功击杀时的特效
    - sound{s=entity.ender_dragon.growl;p=1;v=0.7} @self ~onKill
    - particle{particle=CRIT;a=30;s=0.2;y=1} @self ~onKill
```

### 玩家自定义技能（配合 MMOCore 等）

```yaml
BerserkerRage:
  Name: '&c狂战士之怒'
  Cooldown: 30

  Conditions:
    # 需要50以上法力
    - emaki_attribute{resource=mana;field=current;operator=>;value=50}
    # 需要至少20物理攻击
    - emaki_attribute{id=physical_attack;operator=>;value=20}

  Skills:
    - emaki_damage{damage=<caster.var.attack> * 3;damage_type=physical} @TargetInCone{angle=90;range=5}
    - sound{s=entity.ender_dragon.growl;p=1;v=0.7} @self
    - particle{particle=CRIT;a=30;s=0.2;yOffset=1} @self

  ErrorMessage:
    - '&c法力不足或攻击力太低!'
```

### 品质阶段 Boss

```yaml
PhaseBoss:
  Type: WITHER
  Health: 1000
  Display: '&4阶段之王'

  Skills:
    # 第一阶段：正常战斗（HP > 70%）
    - emaki_damage{damage=20} @target ~onTimer:40
      Conditions:
        - emaki_attribute{resource=health;field=percentage;operator=>;value=70}

    # 第二阶段：狂暴（HP 30%~70%）— 高伤害
    - emaki_damage{damage=40;damage_type=physical} @target ~onTimer:40
      Conditions:
        - emaki_attribute{resource=health;field=percentage;value=30;value_2=70}

    # 第三阶段：绝命反击（HP < 30%）— 最高伤害 + 特效
    - emaki_damage{damage=80;damage_type=spell} @target ~onTimer:20
      Conditions:
        - emaki_attribute{resource=health;field=percentage;operator=<;value=30}
    - sound{s=entity.wither.spawn;p=2;v=0.5} @self ~onTimer:20 <30%
    - particle{particle=LAVA;a=20;hs=1;vs=1;s=0.1;y=2} @self ~onTimer:20 <30%
```

---

## 注意事项

1. **依赖加载顺序** - 确保 MythicMobs 在 EmakiAttribute 之后加载
2. **性能考虑** - 频繁使用属性条件会有一定开销，合理设置检测间隔
3. **数值平衡** - 通过 `emaki_damage` 的伤害会经过完整计算，先用小数值测试
4. **事件监听** - 所有通过此技能造成的伤害都会触发 `EmakiAttributeDamageEvent`
5. **错误处理** - 如果属性/资源不存在，条件默认返回 false

## 故障排查

**问题：** 技能不生效或报错

**检查步骤：**
1. 确认 MythicMobs 和 EmakiAttribute 都已成功启动
2. 输入 `/mm reload` 重载 MythicMobs
3. 控制台查看是否有 "registered mechanic/condition" 信息
4. 确认拼写正确（区分大小写）
5. 用 `/mm debug` 开启调试模式

**问题：** 伤害值为 0 或不符合预期

**可能原因：**
- 目标防御过高导致伤害被减到 0
- 闪避判定成功导致伤害归零
- `damage_type` 没有对应的属性定义
- 检查 `attribute_balance.yml` 中的缩放系数

**常见语法错误对照：**

| 错误写法                | 正确写法                                   | 说明                      |
| ----------------------- | ------------------------------------------ | ------------------------- |
| `~onLowHealth:0.5`      | `<50%` 或 `Conditions:` 节点               | 不存在 onLowHealth 触发器 |
| `@TargetsInRadius{r=8}` | `@PIR{r=8}` 或 `@EIR{r=8}`                 | 目标选择器名称错误        |
| `sendmessage{msg=""}`   | `message{m=""}`                            | 消息技能名称错误          |
| `effect:particles{...}` | `particle{...}` 或 `effect:particles{...}` | 两种写法都可以            |
| 条件写在 Skills 行内    | 独立的 Conditions 节点                     | MM 条件语法要求           |
