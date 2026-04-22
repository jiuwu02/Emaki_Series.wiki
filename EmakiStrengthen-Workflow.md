# Strengthen 工作流

本页按当前 GUI、命令入口和运行时服务，说明 Strengthen 的真实玩家流程与管理员流程。

## 当前玩家入口

打开强化界面的标准命令是：

```bash
/emakistrengthen open
```

别名：

```bash
/estrengthen open
/es open
```

## 当前 GUI 模板与槽位

默认模板 `strengthen_gui.yml` 当前是 `5` 行布局，关键槽位如下：

| 逻辑槽位 | 物理槽位 | 作用 |
| ---- | ---- | ---- |
| `target_item` | `13` | 目标装备 |
| `preview_display` | `15` | 强化预览 |
| `temper_display` | `22` | 锻印显示 |
| `material_input_1` | `19` | 材料槽 1 |
| `material_input_2` | `20` | 材料槽 2 |
| `material_input_3` | `29` | 材料槽 3 |
| `material_input_4` | `30` | 材料槽 4 |
| `confirm` | `40` | 确认按钮 |

### 当前布局示意

```mermaid
flowchart TD
    row1["0-8 顶部边框"]
    row2["9 | 13 目标装备 | 15 预览 | 17"]
    row3["19 材料1 | 20 材料2 | 22 锻印"]
    row4["29 材料3 | 30 材料4"]
    row5["40 确认按钮"]
```

## 当前玩家强化流程

```mermaid
sequenceDiagram
    participant P as 玩家
    participant G as Strengthen GUI
    participant R as Recipe Resolver
    participant A as Attempt Service
    participant C as Chance Calculator
    participant S as Snapshot Builder
    participant Core as CoreLib Assembly

    P->>G: /emakistrengthen open
    P->>G: 放入目标装备
    G->>R: 解析可用配方
    R-->>G: 返回匹配配方与当前状态
    G-->>P: 显示成功率、材料、锻印、预览
    P->>G: 放入本次强化材料
    P->>G: 点击确认
    G->>A: 发起强化尝试
    A->>C: 计算成功率 / 失败结果
    A->>S: 构建新的 strengthen 层
    S->>Core: 重建最终物品
    Core-->>P: 写回背包中的装备
```

## 当前玩家视角下的具体步骤

### 1. 放入目标装备

只有命中某条强化配方的物品，预览才会正常展开。

### 2. 查看预览

当前 `preview_display` 会围绕这些信息组织展示：

- 当前星级
- 目标星级
- 成功率
- 材料需求
- 经济需求
- 成功 / 失败后变化

### 3. 放入材料

当前 Strengthen 只识别这 4 个 GUI 材料槽中的实际内容，不会从玩家背包里自动补足。

### 4. 点击确认

确认后会进入真正结算：

- 材料校验
- 经济扣除
- 成功率判定
- 结果层构建

## 当前 GUI 中三类最关键的反馈位

### `preview_display`

用于告诉玩家：

- 这件装备是否可强化
- 当前会命中哪条配方
- 缺了什么材料
- 当前成功率是多少

### `temper_display`

用于展示：

- 当前锻印
- 锻印上限
- 失败后成功率提升的意义

### `confirm`

当前确认按钮不是单纯的“点一下试试”，而是结算入口。一旦可强化，它会触发真正的成本扣除与强化判定。

## 当前管理员流程

### 查看状态

```bash
/emakistrengthen inspect
/emakistrengthen inspect Steve
```

当前会输出：

- `eligible`
- `reason`
- `recipe`
- `source`
- `star`
- `crack`
- `first_reach`

### 刷新展示

```bash
/emakistrengthen refresh
/emakistrengthen refresh Steve
```

用于刷新玩家背包中的强化层展示。

### 直接设星

```bash
/emakistrengthen setstar 10 weapon_physical
```

用于管理员直接修改主手物品的强化状态。

### 清理状态

```bash
/emakistrengthen clearstate
/emakistrengthen clearcrack
```

分别用于：

- 移除强化层
- 清空锻印

## 当前玩家最常遇到的三类失败

### 1. 没命中配方

表现：

- 放入装备后预览无有效强化信息

优先检查：

- `match`
- 物品来源
- 槽位组
- Lore 过滤

### 2. 材料不足

表现：

- 预览直接提示缺失材料
- 即使你觉得某材料“应该是可选的”，当前也可能因为配方声明而被纳入校验

### 3. 强化失败

表现：

- 可能不掉星
- 也可能掉 1 星
- 锻印上升

具体取决于：

- 当前目标星级
- 是否触发保护
- 是否存在锻印加成材料

## 当前与旧流程最大的不同

### 1. 旧思路：Lore 驱动

旧资料容易把强化理解成：

- 算完星级
- 把名称和 Lore 改掉

### 2. 当前思路：状态驱动

当前更准确的理解是：

- 先决定强化状态
- 再生成强化层
- 再让装配器统一重建展示

## 当前推荐的排错顺序

1. [EmakiStrengthen-Recipes](./EmakiStrengthen-Recipes.md)
2. [EmakiStrengthen-Strengthening-System](./EmakiStrengthen-Strengthening-System.md)
3. [EmakiStrengthen-Commands-and-Permissions](./EmakiStrengthen-Commands-and-Permissions.md)
4. [EmakiCoreLib-Item-Assembly](./EmakiCoreLib-Item-Assembly.md)
