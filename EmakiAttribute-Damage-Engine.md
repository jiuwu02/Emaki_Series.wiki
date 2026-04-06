# EmakiAttribute 伤害引擎

伤害引擎负责计算战斗中的实际伤害数值。它从属性系统中读取攻击者和防御者的属性值，经过多阶段处理后得出最终伤害。

## 工作原理概览

伤害计算分为 5 个阶段：

1. **基础伤害** - 计算原始伤害 + 攻击属性加成
2. **防御减免** - 根据防御属性减少伤害
3. **暴击判定** - 检查是否触发暴击及倍率
4. **闪避判定** - 检查目标是否完全闪避
5. **最终处理** - 应用伤害、触发特效、处理吸血等

每个阶段都可以被外部插件通过事件系统干预或修改。

## 伤害类型

系统支持多种伤害类型，每种类型使用不同的属性进行计算。默认配置包含 3 种伤害类型：

| 伤害类型            | 攻击属性           | 防御属性           | 典型来源     |
| ------------------- | ------------------ | ------------------ | ------------ |
| 物理 (physical)     | physical_attack    | physical_defense   | 近战攻击     |
| 投射物 (projectile) | projectile_attack  | projectile_defense | 弓箭、三叉戟 |
| 法术 (spell)        | spell_attack       | spell_defense      | 魔法攻击     |

**配置位置：** `damage_types/` 目录下的 YAML 文件。

> 说明：MythicMobs 的 `emaki_damage` mechanic 仍可把技能命中交给 Emaki 伤害引擎，但当前默认配置不再内置独立的 `skill_*` 属性和 `skill` 伤害类型；如需这类体系，请自行定义对应属性与伤害类型。

## 各阶段详解

### 阶段一：基础伤害计算

这个阶段将攻击者的属性加成叠加到原始伤害上。

**参与计算的属性：**

- **物理/投射物/法术攻击**（FLAT 类型）- 直接增加固定数值
- **伤害加成**（PERCENT 类型）- 按原始伤害的百分比增加

例如：
- 原始伤害：10 点
- 物理攻击：+15（FLAT）
- 物理伤害加成：+50%（PERCENT）
- 结果：10 + 15 + (10 × 50%) = **30 点**

### 阶段二：防御减免

根据防御者的防御属性减少伤害。

**参与计算的属性：**

- **物理/投射物/法术防御**（FLAT 类型）- 直接减少固定数值

注意：实际的减免公式可能因 `attribute_balance.yml` 的配置而异，可以是线性减法或百分比衰减。

### 阶段三：暴击判定

检查本次攻击是否触发暴击。

**参与计算的属性：**

- **暴击率**（CHANCE 类型）- 触发概率（0-100%）
- **暴击伤害**（PERCENT 类型）- 触发时的额外倍率

流程：
1. 生成一个 0-100 的随机数
2. 如果随机数 < 暴击率 → 触发暴击
3. 暴击伤害 = 基础伤害 × (1 + 暴击伤害%)

示例：
- 基础伤害：30 点
- 暴击率：25%
- 暴击伤害：+80%
- 如果触发暴击：30 × (1 + 0.8) = **54 点**

### 阶段四：闪避判定

检查目标是否能完全躲避这次攻击。

**参与计算的属性：**

- **闪避率**（CHANCE 类型）- 完全躲避的概率

流程：
1. 生成一个 0-100 的随机数
2. 如果随机数 < 闪避率 → 闪避成功
3. 闪避成功时伤害归零，可能播放闪避特效

### 阶段五：最终应用

将最终伤害应用到目标，并处理后续效果：

- 设置实际伤害值
- 如果闪避成功则取消伤害事件
- 播放暴击粒子效果（如果触发）
- 处理吸血效果（如果攻击者有吸血属性）

**吸血属性说明：**
- 将造成伤害的一定比例转化为自身治疗量
- 例如：造成 54 点伤害，吸血 10% → 回复 5.4 点生命值

## 属性参与汇总表

以下是所有参与伤害计算的属性及其作用：

| 属性名                  | 类型    | 作用对象 | 效果              |
| ----------------------- | ------- | -------- | ----------------- |
| physical_attack         | FLAT    | 攻击者   | ↑ 物理伤害        |
| physical_damage_bonus   | PERCENT | 攻击者   | ↑ 物理伤害（%）   |
| physical_defense        | FLAT    | 防御者   | ↓ 物理伤害        |
| physical_crit_rate      | CHANCE  | 攻击者   | 触发物理暴击      |
| physical_crit_damage    | PERCENT | 攻击者   | ↑ 暴击伤害倍率    |
| projectile_attack       | FLAT    | 攻击者   | ↑ 投射物伤害      |
| projectile_damage_bonus | PERCENT | 攻击者   | ↑ 投射物伤害（%） |
| projectile_defense      | FLAT    | 防御者   | ↓ 投射物伤害      |
| projectile_crit_rate    | CHANCE  | 攻击者   | 触发投射物暴击    |
| projectile_crit_damage  | PERCENT | 攻击者   | ↑ 暴击伤害倍率    |
| spell_attack            | FLAT    | 攻击者   | ↑ 法术伤害        |
| spell_damage_bonus      | PERCENT | 攻击者   | ↑ 法术伤害（%）   |
| spell_defense           | FLAT    | 防御者   | ↓ 法术伤害        |
| spell_crit_rate         | CHANCE  | 攻击者   | 触发法术暴击      |
| spell_crit_damage       | PERCENT | 攻击者   | ↑ 暴击伤害倍率    |
| dodge_chance            | CHANCE  | 防御者   | 完全躲避攻击      |
| lifesteal               | PERCENT | 攻击者   | 转化为治疗        |

## 环境伤害映射

原版 Minecraft 的环境伤害（摔落、火焰、窒息等）可以被映射到 Emaki 的伤害类型中。

**配置位置：** `config.yml` 的 `allowed_damage_causes` 部分。

```yaml
allowed_damage_causes:
  - cause: FALL          # 摔落伤害
    damage_type: physical # 映射为物理伤害
    damage: 1            # 基础伤害值
  - cause: FIRE          # 火焰伤害
    damage_type: physical
    damage: 1
  - cause: LAVA          # 岩浆伤害
    damage_type: physical
    damage: 1
```

这样环境伤害也会经过完整的伤害计算流程，受到属性影响。

## 实际调整示例

### 提高暴击伤害上限

编辑对应属性的 `max_value`：

```yaml
# attributes/physical_crit_damage.yml
id: physical_crit_damage
display_name: "物理暴击伤害"
value_kind: PERCENT
default_value: 0.0
max_value: 500.0           # 允许最高500%暴击伤害
```

### 让闪避更常见但不超过50%

```yaml
# attributes/dodge_chance.yml
id: dodge_chance
display_name: "闪避率"
value_kind: CHANCE
default_value: 0.0
max_value: 50.0            # 硬性上限50%
```

### 新增一种伤害类型

在 `damage_types/` 目录新建文件，定义新的伤害类型和它使用的属性。

## 注意事项

1. **数值平衡很重要** - 过高的属性值会破坏游戏体验，建议先在小范围测试
2. **属性可叠加** - 多件装备的同名属性会累加（除非有特殊限制）
3. **负值属性** - 某些属性允许负值（如减益效果），需要在定义中设置 `allow_negative: true`
4. **热重载** - 修改配置后使用 `/emakiattribute reload` 即可生效，无需重启

## 与其他系统的关系

伤害引擎会读取以下数据源：

- **物品 Lore** - 装备上的属性值
- **默认组** - `profiles/global.yml` 中的基础值
- **外部集成** - MMOItems、MythicMobs 等插件提供的属性（如果已安装）
