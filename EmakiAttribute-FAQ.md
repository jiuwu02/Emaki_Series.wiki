# EmakiAttribute FAQ

本页整理 EmakiAttribute 当前最常见的排障问题。重点围绕属性快照、伤害类型、环境伤害、占位符和外部生态接入，而不是只给一个“重载试试”的泛化答案。

## 为什么 `/emakiattribute reload` 看起来不是瞬间完成

因为当前版本已经把重载做成了更偏异步的流程。命令返回，只代表“重载请求已接受”，不代表所有属性注册表、平衡配置、伤害类型和实体同步都已经在同一个 tick 内彻底完成。

实际排障时，你应该区分：

1. 命令是否执行成功
2. 资源文件是否重新加载
3. 快照或实体侧同步是否完成

如果你在重载刚发出去时立刻做战斗验证，很容易误判结果。

## 为什么 `%emakiattribute_*%` 返回 `0`

最常见原因不是一个，而是一组：

1. `PlaceholderAPI` 没有安装或没有正常启动
2. 你引用的属性 ID 根本不存在
3. 当前玩家快照还没更新到你预期的状态
4. 当前上下文里该属性的有效值确实就是 0

排查时不要只盯着占位符本身，而要同时回去检查：

- 属性定义是否存在
- 装备是否真的被快照采集
- 该属性是否参与当前场景的计算

## 为什么 Lore 上有属性，但战斗里感觉没生效

这类问题最容易把“展示”和“战斗结算”混为一谈。当前至少要分开看三层：

1. Lore 是否显示了属性
2. PDC 或属性快照里是否真的存在该属性
3. 当前伤害类型是否消费了该属性

也就是说，Lore 上看见一条属性，不等于它一定进入了当前战斗路径；反过来，某个属性参与结算，也不一定会按你想象的格式直接显示在 Lore 上。

## 为什么某个伤害类型没有生效

优先按这个顺序查：

1. 对应 `damage_types/*.yml` 是否真的加载成功
2. 当前事件是否属于该伤害类型允许接管的场景
3. `default_damage_type` 或相关回退逻辑是否把它导向了别处
4. 该伤害类型需要的属性、资源或条件是否齐全

不要只因为“文件在目录里”就默认它已经进入当前运行时。

## 为什么环境伤害没有进入 Emaki 体系

环境伤害这块最容易被忽略的，是“允许接管的伤害原因”与“硬锁定行为”的组合。

排查时重点核对：

1. 当前环境伤害原因是否在允许列表中
2. 你的环境伤害映射是否真的指向目标伤害类型
3. `hard_lock_damage` 一类的行为是否把该路径提前截断

如果你的目标是“让特定环境伤害完全纳入 Emaki 伤害体系”，就不能只改显示层或平衡层，而要把伤害入口一起对上。

## 为什么装了 MMOItems 还是没有把属性带进来

优先确认：

1. `MMOItems` 已正常启动
2. 对应属性定义中填写了正确的映射字段
3. 当前装备确实在快照采集范围内
4. 该物品的来源与槽位没有被别的规则过滤掉

这类问题经常不是 Attribute 算错了，而是装备根本没有以你想象的方式进入属性快照。

## 为什么 MythicMobs、条件或外部技能联动没按预期工作

这类问题一般要从三个层面拆开：

1. 外部插件是否真的已经加载
2. Attribute 的桥接适配是否已启用
3. 你写的条件、技能或参数是否符合当前文档中的真实格式

建议同时对照：

- [EmakiAttribute-Integrations](./EmakiAttribute-Integrations.md)
- [EmakiAttribute-MythicMobs-Skills](./EmakiAttribute-MythicMobs-Skills.md)
- [EmakiAttribute-Conditions](./EmakiAttribute-Conditions.md)

## 为什么我改了属性定义文件，却感觉角色面板没马上变化

因为你看到的“角色面板”可能来源于不同层：

- 属性定义注册表
- 当前装备快照
- 当前展示格式
- PlaceholderAPI 实时读取结果

如果你只改了属性定义，但没有重新让相关对象进入最新快照或重新触发显示路径，就会出现“文件改了，但看起来像没变”的情况。

## 为什么某些数值看起来重复或被叠加了两次

常见原因包括：

1. 同一属性同时来自基础装备和额外层
2. Lore 展示与真实快照叠加后被你当成重复
3. 外部来源和 Emaki 内部来源同时写入了相似属性
4. 你把某个成长层当成“覆盖”，但当前实现其实是“叠加”

这类问题要回到“来源”和“快照”去看，而不是只盯最终显示。

## 为什么某个属性明明定义了，但在特定场景下没参与伤害

因为 EmakiAttribute 不只是“有这个属性就一定生效”，还要看：

1. 当前伤害路径是否读取它
2. 当前目标类型或阶段是否允许它参与
3. 是否被条件、资源或免疫逻辑短路

例如同样是“攻击相关属性”，在物理、投射物、法术三条路径里参与方式就可能不同。

## 我应该先看哪几页来排查 Attribute

如果你怀疑是定义问题，先看：

1. [EmakiAttribute-Attribute-System](./EmakiAttribute-Attribute-System.md)
2. [EmakiAttribute-Resources](./EmakiAttribute-Resources.md)

如果你怀疑是战斗问题，先看：

3. [EmakiAttribute-Damage-Engine](./EmakiAttribute-Damage-Engine.md)

如果你怀疑是外部生态接入问题，先看：

4. [EmakiAttribute-Integrations](./EmakiAttribute-Integrations.md)
5. [EmakiAttribute-MythicMobs-Skills](./EmakiAttribute-MythicMobs-Skills.md)

如果你怀疑是变量或文案问题，先看：

6. [EmakiAttribute-Placeholders](./EmakiAttribute-Placeholders.md)
7. [EmakiAttribute-Conditions](./EmakiAttribute-Conditions.md)
