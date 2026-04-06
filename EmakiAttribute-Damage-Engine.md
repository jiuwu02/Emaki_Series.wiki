# EmakiAttribute 伤害引擎

伤害引擎（Damage Engine）是 EmakiAttribute 的战斗计算子系统，负责将属性值转化为实际的伤害数值。它采用**多阶段流水线**架构，支持伤害修正、闪避判定、暴击处理、吸血回复等完整的战斗逻辑。

---

## 目录

- [EmakiAttribute 伤害引擎](#emakiattribute-伤害引擎)
  - [目录](#目录)
  - [核心组件](#核心组件)
    - [DamageContext — 伤害上下文](#damagecontext--伤害上下文)
    - [DamageStage — 伤害阶段](#damagestage--伤害阶段)
  - [伤害计算流程](#伤害计算流程)
    - [阶段一：基础伤害计算](#阶段一基础伤害计算)
    - [阶段二：防御减免](#阶段二防御减免)
    - [阶段三：暴击判定](#阶段三暴击判定)
    - [阶段四：闪避判定](#阶段四闪避判定)
    - [阶段五：最终伤害应用与后续效果](#阶段五最终伤害应用与后续效果)
  - [属性参与方式](#属性参与方式)

---

## 核心组件

### DamageContext — 伤害上下文

``DamageContext`` 是单次伤害计算的完整上下文容器：


| 字段               | 说明                                                       |
| ------------------ | ---------------------------------------------------------- |
| `damager`          | 发起攻击的实体（玩家或怪物）                               |
| `target`           | 承受伤害的实体                                             |
| `baseDamage`       | Bukkit 原始事件的初始伤害值                                |
| `calculatedDamage` | 经过所有阶段计算后的最终伤害值                             |
| `damageType`       | 伤害分类标识（如 `"physical"`, `"spell"`, `"projectile"`） |
| `attackerStats`    | 攻击者当前生效的所有属性值（从 AttributeSnapshot 提取）    |
| `defenderStats`    | 受害者当前生效的所有属性值                                 |
| `isCrit`           | 本次攻击是否触发了暴击                                     |
| `isDodged`         | 本次攻击是否被闪避                                         |
| `critMultiplier`   | 暴击时的额外倍率                                           |

### DamageStage — 伤害阶段

``DamageStage`` 定义了伤害计算的各个阶段枚举：

| 阶段     | 枚举值               | 说明                                     | 可修改？ |
| -------- | -------------------- | ---------------------------------------- | -------- |
| 基础计算 | `BASE_CALCULATION`   | 从属性中提取基础攻击力，叠加到原始伤害上 | ✅        |
| 防御减免 | `DEFENSE_MITIGATION` | 应用物理/法术防御减少伤害                | ✅        |
| 暴击判定 | `CRIT_CHECK`         | 检查暴击率并施加暴击倍率                 | ✅        |
| 闪避判定 | `DODGE_CHECK`        | 检查闪避率，可能将伤害归零               | ✅        |
| 最终应用 | `FINAL_APPLICATION`  | 写入最终伤害值、触发特效和后续效果       | ✅        |

每个阶段都可以通过注册自定义的 `DamageModifier` 来插入额外的伤害修正逻辑。

---

## 伤害计算流程

### 阶段一：基础伤害计算

**输入：** Bukkit 原始事件伤害 (`event.getDamage()`)  
**输出：** 加上了属性加成的基础伤害

```
rawDamage = event.baseDamage
          + attackerStats["physical_attack"]         // 物理攻击 flat 加成
          + attackerStats["physical_damage_bonus"]   // 物理伤害百分比加成
          * rawDamage
```

**参与的属性：**

| 属性                      | value_kind | 作用                       |
| ------------------------- | ---------- | -------------------------- |
| `physical_attack`         | FLAT       | 直接加到原始伤害上         |
| `physical_damage_bonus`   | PERCENT    | 以原始伤害为基数按比例增加 |
| `spell_attack`            | FLAT       | 法术伤害的基础值           |
| `spell_damage_bonus`      | PERCENT    | 法术伤害的百分比加成       |
| `projectile_attack`       | FLAT       | 投射物伤害的基础值         |
| `projectile_damage_bonus` | PERCENT    | 投射物伤害的百分比加成     |

### 阶段二：防御减免

**输入：** 阶段一的原始伤害  
**输出：** 减去防御值后的伤害

```
mitigatedDamage = rawDamage
                - defenderStats["physical_defense"]     // 物理防御 flat 减免
                - rawDamage * defensePercentReduction    // 百分比减免
```

> **注意：** 实际的防御公式可能因配置而异（线性减法 vs 乘法衰减），具体取决于 `attribute_balance.yml` 中的平衡参数。

**参与的属性：**

| 属性                 | 作用                     |
| -------------------- | ------------------------ |
| `physical_defense`   | 减少 physical 类型伤害   |
| `projectile_defense` | 减少 projectile 类型伤害 |
| `spell_defense`      | 减少 spell 类型伤害      |

### 阶段三：暴击判定

**输入：** 防御减免后的伤害  
**输出：** 可能乘以暴击倍率的伤害

```
roll = random(0.0, 100.0)
if (roll < attackerStats["physical_crit_rate"]) {
    isCrit = true;
    critMultiplier = 1.0 + attackerStats["physical_crit_damage"];
    damage *= critMultiplier;
}
```

**参与的属性：**

| 属性                   | value_kind | 作用                     |
| ---------------------- | ---------- | ------------------------ |
| `physical_crit_rate`   | CHANCE     | 触发暴击的概率 (%)       |
| `physical_crit_damage` | PERCENT    | 暴击时额外增加的伤害倍率 |
| `skill_crit_rate`      | CHANCE     | 技能类暴击概率           |
| `skill_crit_damage`    | PERCENT    | 技能类暴击倍率           |

### 阶段四：闪避判定

**输入：** 暴击处理后的伤害  
**输出：** 可能归零的伤害（完全闪避）

```
roll = random(0.0, 100.0)
if (roll < defenderStats["dodge_chance"]) {
    isDodged = true;
    damage = 0;                          // 完全闪避，无伤害
    // 可选：播放闪避粒子效果
}
```

**参与的属性：**

| 属性           | value_kind | 作用                   |
| -------------- | ---------- | ---------------------- |
| `dodge_chance` | CHANCE     | 完全躲避本次攻击的概率 |

### 阶段五：最终伤害应用与后续效果

**输入：** 经过前四个阶段的最终伤害值  
**输出：** 写入 Bukkit 事件 + 触发后续效果

```
1. event.setFinalDamage(finalDamage);    // 设置最终伤害

2. 如果 isDodged:
   └─ event.setCancelled(true);           // 取消伤害事件

3. 如果 isCrit:
   └─ 播放暴击粒子效果 (spawnparticle)

4. 处理吸血效果:
   if (finalDamage > 0 && attackerStats["lifesteal"] > 0):
       healAmount = finalDamage * lifesteal / 100.0
       damager.heal(healAmount);          // 回复攻击者生命值
```

**参与的属性：**

| 属性        | 作用                                 |
| ----------- | ------------------------------------ |
| `lifesteal` | 将造成伤害的一定比例转化为自身治疗量 |

---

## 属性参与方式

以下是伤害引擎中各属性的完整参与矩阵：

| 属性                    | 阶段 | 计算角色 | 效果方向     |
| ----------------------- | ---- | -------- | ------------ |
| `physical_attack`       | 1    | 攻击者   | ↑ 伤害       |
| `physical_damage_bonus` | 1    | 攻击者   | ↑ 伤害（%）  |
| `physical_defense`      | 2    | 受害者   | ↓ 伤害       |
| `physical_crit_rate`    | 3    | 攻击者   | 触发暴击     |
| `physical_crit_damage`  | 3    | 攻击者   | ↑ 暴击伤害   |
| `dodge_chance`          | 4    | 受害者   | 可能归零伤害 |
| `lifesteal`             | 5    | 攻击者   | 转化为治疗   |
| `spell_attack`          | 1    | 攻击者   | ↑ 法术伤害   |
| `spell_defense`         | 2    | 受害者   | ↓ 法术伤害   |
| `spell_crit_rate`       | 3    | 攻击者   | 法术暴击     |
| `spell_crit_damage`     | 3    | 攻击者   | 法术暴击伤害 |
| `projectile_attack`     | 1    | 攻击者   | ↑ 投射物伤害 |
| `projectile_defense`    | 2    | 受害者   | ↓ 投射物伤害 |



