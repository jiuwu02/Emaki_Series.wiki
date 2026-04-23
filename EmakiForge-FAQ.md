# EmakiForge FAQ

本页整理 Forge 当前最常见的使用和配置问题。重点不是复述"Forge 能做什么"，而是说明为什么你的配方、图纸、容量或界面在当前版本下会表现成这样。

## 为什么 `/emakiforge` 不能直接开锻造 GUI

因为当前命令路由已经明确区分子命令。对玩家来说，最常用入口是：

- `/emakiforge forge`
- `/emakiforge book`

对管理员来说，还会用到：

- `/emakiforge reload`
- `/emakiforge editor`

所以如果你只输入根命令，很可能会得到帮助页或未知命令反馈，而不是直接打开 GUI。

## 为什么某个配方"看起来没问题"却始终做不出来

当前建议按这个顺序排查：

1. 先确认该配方是否真的依赖运行期目标输入；如果依赖，再检查目标物品是否命中配方
2. 图纸要求是否满足
3. 必需材料是否都在正确槽位中提供
4. 可选材料是否真的只是附加贡献，而不是你误以为的"任意替代"
5. 条件、权限和外部占位符是否通过
6. 容量是否超限

很多"做不出来"的问题，不是 YAML 写错一行，而是你对当前配方模型的输入路径理解有偏差。

## Forge 到底什么时候需要玩家放入目标装备

当前版本的配方里，`target_item` 节点本身就已经不再受支持，包含它的配方会被加载器直接拒绝。

在现行 DSL 下，只有当：

- `result.output_item`

为空时，Forge 才会进入目标输入校验分支。

因此“有无底材”不该再按旧字段逻辑理解，而应直接看 `result.output_item` 是否提供了配置化输出基底。

同时要注意：当前默认 `forge_gui.yml` 没有单独声明 `target_item` 逻辑槽位，所以不要再把 `25` 号位当成 Wiki 里的固定事实。

## 为什么某些可选材料放进去后没有我想象中的效果

因为"可选材料"在当前 Forge 里更接近"附加贡献入口"，而不是"主流程的任意替代品"。

也就是说：

- 不放可选材料，通常不会阻止主流程成立
- 但放进去以后，它带来的品质、属性、Lore、命名或扩容贡献，必须由当前效果模型实际支持

如果你的材料配置没有真正命中支持的效果类型，放进去当然也不会产生你想要的结果。

## 当前 Forge 材料效果真正支持哪些方向

按当前实现，材料效果主要围绕这些类型：

- `stat_contribution`
- `ea_attribute`
- `structured_presentation`
- `quality_modify`
- `name_modify`
- `lore_action`

所以你在设计材料时，应该先决定它属于哪一种贡献，再选择对应字段，而不是试图用一份材料配置包办所有事情。

## 为什么某个外部物品源突然失效

优先检查四件事：

1. 对应外部插件是否真的启动成功
2. CoreLib 是否仍然识别该来源适配器
3. 你的 `item_source` 前缀是否写对
4. 重载后该定义是否被校验淘汰

Forge 自身并不独立维护一整套外部物品源生态，它依赖 CoreLib 的统一来源识别层。

## 为什么我做完锻造后，名称或 Lore 和预期的显示规则不一样

因为当前版本更推荐把品质、材料展示和结果展示写入结构化展示，再交给 CoreLib 渲染。

这会带来两个变化：

1. 显示顺序更稳定
2. 后续回滚更容易

## 为什么品质保底和预期的描述不一样

当前全局品质配置里，保底使用的是：

- `enabled`
- `threshold`
- `minimum`

也就是说，它是明确的"连续多少次后保证不低于某品质"的模型。请直接看当前 `config.yml -> quality -> guarantee`。

## 我应该先看哪几页来定位 Forge 问题

如果你是配置问题，优先看：

1. [EmakiForge-Recipes](./EmakiForge-Recipes.md)
2. [EmakiForge-Materials-and-Blueprints](./EmakiForge-Materials-and-Blueprints.md)
3. [EmakiForge-Quality-System](./EmakiForge-Quality-System.md)

如果你是界面问题，优先看：

4. [EmakiForge-GUI-Templates](./EmakiForge-GUI-Templates.md)

如果你是玩家流程问题，优先看：

5. [EmakiForge-Workflow](./EmakiForge-Workflow.md)
