# EmakiCoreLib FAQ

本页整理的是 CoreLib 这层最常见、也最容易被误解的问题。CoreLib 不是“一个看不见的公共包”这么简单，它实际上决定了这套仓库里 GUI、动作、物品来源、装配、展示与回退的底层行为。

## CoreLib 适合单独给玩家安装吗

不适合。

CoreLib 的定位是基础设施层，不是给玩家直接交互的玩法模块。它当前更像：

- GUI 引擎
- Action 执行器
- 物品源识别层
- 分层装配与可回滚展示层
- 经济 / 占位符 / 外部来源集成层

如果你只安装 CoreLib 而不安装任何业务模块，服务器端当然可以启动，但玩家侧几乎不会感知到它的存在。

## 为什么 CoreLib 没有给玩家使用的主命令

因为它当前主要以“被其他模块调用”的方式工作，而不是自己承担玩家玩法入口。你真正接触到 CoreLib 的地方，通常是在：

- Forge 的锻造 GUI
- Strengthen 的强化 GUI
- Gem 的镶嵌 / 开孔 / 升级 GUI
- 各模块动作文本与条件解析
- 物品装配后的名称 / Lore / PDC 状态

## 为什么现在文档总是在强调物品装配

因为当前仓库最关键的一次设计转向，就是把“物品最终长什么样”从各模块分散处理，逐步收敛到了 CoreLib 的统一装配流程。

理解这个点后，很多问题都会变清楚：

- 为什么多模块能同时叠在同一件装备上
- 为什么某一层可以被单独移除
- 为什么名称与 Lore 的排序能保持稳定
- 为什么现在建议用结构化展示而不是继续堆文本操作

详细说明见 [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)。

## 物品源、层快照、最终物品，这三者分别是什么

可以这样理解：

- 物品源：回答“基础物品从哪里来”
- 层快照：回答“某个模块给物品附加了什么状态与展示贡献”
- 最终物品：回答“装配完成后玩家实际拿到什么”

也就是说，物品源不是装配结果，装配结果也不是单一模块的原始定义。CoreLib 的价值就在于把这些角色明确拆开。

## `structured_presentation` 到底解决了什么问题

它解决的是“展示信息如何可排序、可组合、可回退”。

如果你继续只操作最终名称和 Lore 文本，就会遇到这些典型问题：

- 多模块改同一行名称时互相覆盖
- Lore 插入顺序越来越混乱
- 想回滚某一层时不知道该删哪一段
- 旧版手写文案和新版自动生成文案混在一起

`structured_presentation` 把名称贡献、Lore 分区、顺序信息和基础命名策略都结构化存储，最后再统一渲染，因此更适合当前仓库的多模块叠加场景。

## 旧展示字段还支持吗

不支持。当前工作区已经移除旧展示编译链，新的层展示配置应当直接使用 `structured_presentation`。

如果只是定义独立道具外观，例如 `socket_openers` 这类不参与 layer snapshot 的物品，请使用 `display_name` / `lore` 直接字段。

## 为什么现在不推荐继续走“最终文本逆向删除”

因为这条路在复杂装备成长链里会越来越不可靠。

当前更稳的回退方式是：

1. 移除目标层
2. 重新装配物品
3. 让剩余层重新渲染最终结果

而不是从已经拼好的最终文本里硬猜哪些字符属于哪一层。

## `preview`、`rebuild`、`removeLayer` 分别适合什么时候

当前可以这样理解：

- `preview`：你想先看装配结果，但不一定立刻落盘
- `rebuild`：你已经决定按当前层数据重建最终物品
- `removeLayer` / `removeLayers`：你要从某件物品上明确移除某个模块层，再重建结果

这也是为什么很多“清除某层状态”的业务命令本质上都要回到 CoreLib 的装配服务。

## CoreLib 的异步能力是不是意味着我可以在异步线程随便操作 Bukkit 物品

不是。

CoreLib 提供异步预览、任务调度或监控能力，并不等于 Bukkit 线程安全约束消失。你仍然要区分：

- 哪些是纯数据计算
- 哪些需要回到主线程操作玩家、背包、Inventory 或世界对象

详细建议见 [EmakiCoreLib-Async-and-Monitoring](./EmakiCoreLib-Async-and-Monitoring.md)。

## 为什么文档不会把所有 YAML 字段都无差别列出来

因为当前文档的原则是“只写源码里真正有依据、真正稳定生效的内容”。

如果某个字段当前主线没稳定读入，文档就不应该把它包装成正式能力。

这也是为什么你会感觉新版 Wiki 比旧版更“克制”，但实际上更可靠。

## 上层模块最常依赖 CoreLib 的哪些能力

当前最常见的是：

- Action 系统
- GUI 系统
- Item Source 识别
- Item Assembly 装配
- 结构化展示与层回退
- 经济 / 占位符 / 外部来源集成

## 当我怀疑问题在 CoreLib 时，第一时间该看什么

建议按顺序排查：

1. [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
2. [EmakiCoreLib-Item-Sources](./EmakiCoreLib-Item-Sources.md)
3. [EmakiCoreLib-GUI-System](./EmakiCoreLib-GUI-System.md)
4. [EmakiCoreLib-Action-System](./EmakiCoreLib-Action-System.md)

如果你是从业务模块遇到问题再回来的，最好同时把对应模块的流程页一起看，这样更容易分清“问题是出在上层业务判断”还是“问题已经掉进底层装配 / 来源识别阶段”。
