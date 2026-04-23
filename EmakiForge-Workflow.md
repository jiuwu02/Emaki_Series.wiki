# EmakiForge 工作流

本页按当前实现说明 Forge 的玩家操作流程、系统内部检查顺序和常见失败点。重点是“真实流程”，不是概念性的功能介绍。

## 当前玩家入口

玩家打开锻造台的正确命令是：

```bash
/emakiforge forge
```

图鉴入口是：

```bash
/emakiforge book
```

## 当前锻造台流程总览

```mermaid
flowchart TD
    open["玩家打开锻造台"] --> input["放入图纸 / 材料"]
    input --> match["匹配可用配方"]
    match --> validate["验证权限 / 条件 / 材料 / 容量"]
    validate --> pre["执行 pre 动作"]
    pre --> quality["计算品质结果"]
    quality --> build["构建 Forge 层并交给 CoreLib 装配"]
    build --> result["执行 result.action"]
    result --> finalize["成功收尾 / 失败反馈"]
```

## 第一步：玩家输入

默认锻造台模板中，玩家会操作这些槽位：

| 槽位 | 类型 | 当前用途 |
| ---- | ---- | ---- |
| `10`、`19` | 图纸 | 放入图纸需求 |
| `20`、`11`、`29` | 必需材料 | 配方固定材料 |
| `13`、`14`、`22`、`23`、`31`、`32` | 可选材料 | 增加属性、展示、品质或容量 |
| `34` | 确认 | 提交锻造 |

## 第二步：配方匹配

当前 Forge 会先根据 GUI 输入和配方条件寻找可用配方。

### 这里最容易误解的一点

如果配方已经通过：

- `result.output_item`

确定了输出基础来源，那么运行时就不依赖目标输入。

只有当 `Recipe.requiresTargetInput()` 为 `true` 时，`ForgeService` 才会进入目标输入校验分支。

需要额外分清的一点是：这是**配方层面的判定**，不等于“当前默认 `forge_gui.yml` 一定暴露了一个独立 `target_item` 槽位”。默认模板本身没有单独声明 `target_item` 逻辑槽位，所以 Wiki 不应再把 `25` 号位写成模板事实。

## 第三步：校验

当前系统会在真正开始锻造前做几类校验：

### 1. 权限校验

如果配方配置了 `permission`，当前玩家必须满足。

### 2. 条件表达式校验

按 `condition_type`、`condition_required_count` 和 `conditions` 进行判断。

### 3. 图纸校验

检查图纸输入槽是否满足 `blueprint_requirements`。

### 4. 材料校验

检查：

- 必需材料是否足够
- 可选材料数量是否超过 `optional_material_limit`
- 当前 GUI 中放入的材料是否能匹配配方定义

### 5. 容量校验

计算：

- 基础容量
- 可选材料总容量
- 扩容材料加成

如果超限，当前模板会把确认按钮替换为 `confirm_blocked`。

## 第四步：`pre` 动作

当前 `action.pre` 适合放：

- ActionBar 提示
- 开始锻造音效
- 预热表现

默认示例中就是：

```yaml
action:
  pre:
    - 'sendactionbar text="<gray>烈焰之力正在熔铸...</gray>"'
```

### 当前建议

不要把真正的“结果逻辑”塞进 `pre`。`pre` 更适合表现，不适合承担结果生成或状态修改的核心职责。

## 第五步：品质计算

品质计算当前会综合：

- 全局品质池
- 配方 `custom_pool`
- 材料 `quality_modify`
- 保底计数

### 当前保底行为

如果某条配方启用了保底，并且玩家对该配方的连续低品质计数达到阈值，系统会保证本次结果至少达到 `minimum`。

详细见 [EmakiForge-Quality-System](./EmakiForge-Quality-System.md)。

## 第六步：构建结果层

当前 Forge 不是自己最终写字符串，而是构造锻造层数据，然后交给 CoreLib 重建物品。

### 当前参与结果层的数据来源

| 来源 | 贡献什么 |
| ---- | ---- |
| `result.output_item` | 基础物品来源 |
| `materials.stat_contribution` | 统计数值 |
| `materials.structured_presentation` | 材料展示 |
| `quality.item_meta.structured_presentation` | 品质前缀与品质展示 |
| `result.meta_actions.structured_presentation` | 结果基础名与摘要 |

## 第七步：动作执行

### `result.action`

当前更适合放：

- "你获得了什么"
- 成品出现音效
- 局部成功提示

此阶段可使用 Forge 专属占位符（如 `%forge_quality%`、`%forge_result_item_name%` 等），完整列表见 [EmakiForge-Placeholders](./EmakiForge-Placeholders.md)。

### `action.success`

如果你需要额外的成功阶段行为，也可以放这里。

### `action.failure`

适合处理：

- 前置动作失败
- 条件失败后的反馈
- 无法应用结果时的提示

默认示例就有：

```yaml
action:
  failure:
    - '@if="%forge_error_key% == forge.error.action_failed" sendmessage text="<red>锻造前置操作失败: %forge_failure_reason%</red>"'
```

## 当前玩家能感知到的几个关键节点

### 图纸不足

- GUI 无法正常进入成功流程
- 应优先检查 `blueprint_requirements`

### 运行时目标输入无效

- 只会在进入 `requiresTargetInput()` 分支时成为阻塞点
- 不要把它误判成“所有配方都必须放目标装备”
- 也不要把它直接等同于“默认模板里一定有一个 25 号目标槽”

### 可选材料超容量

- 当前模板会直接把确认按钮改成屏障
- 不是配方丢失，也不是按钮坏了

### 品质命中

- 直接影响数值倍率
- 直接影响品质前缀
- 可能触发广播动作

## 当前默认锻造台不是“结果预览台”

当前默认 `forge_gui.yml` 的玩家界面主要围绕图纸、材料、容量与确认按钮组织。源码和模板都没有把 `25` 号位声明成稳定的 `target_item` 占位槽，因此不应再按旧 Wiki 把它理解为固定底材位或结果预览位。

## 当前策划建议

1. 把必需材料和可选材料的职责分清楚。
2. 让 `pre` 专注表现，让结果展示交给结果层和品质层。
3. 让结构化展示承担稳定前缀和 Lore，而不是让多个系统都去改最终名称。

## 相关页面

- [EmakiForge-Recipes](./EmakiForge-Recipes.md)
- [EmakiForge-GUI-Templates](./EmakiForge-GUI-Templates.md)
- [EmakiForge-Quality-System](./EmakiForge-Quality-System.md)
- [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
