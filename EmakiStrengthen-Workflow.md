# Strengthen 工作流 (Workflow) v3.0.0

本文档详细说明 EmakiStrengthen 的**用户工作流**，包括从打开强化界面到完成强化的完整流程、GUI 交互方式、命令使用以及常见场景的处理。

## 完整工作流概览

```mermaid
flowchart TD
    START(["开始"]) --> OPEN["打开强化界面"]
    
    OPEN --> |"方式1: NPC"| NPC["右键点击<br/>强化 NPC"]
    OPEN --> |"方式2: 命令"| CMD["执行命令<br/>/emakistrengthen"]
    Open --> |"方式3: 物品"| ITEM["手持物品<br/>使用快捷键"]
    
    NPC & CMD & ITEM --> GUI["<b>打开 GUI</b>"]
    
    GUI --> PLACE["放入装备"]
    PLACE --> CHECK{检查适用规则}
    
    CHECK --> |"无规则"| NO_RULE["<red>提示无法强化</red>"]
    CHECK --> |"有规则"| SHOW_INFO["显示强化信息"]
    
    SHOW_INFO --> CONFIRM{"确认强化?"}
    
    CONFIRM --> |"取消"| CANCEL(["结束"])
    CONFIRM --> |"确认"| VALIDATE["验证条件"]
    
    VALIDATE --> |"不满足"| MISSING["<yellow>提示缺失项</yellow>"]
    VALIDATE --> |"满足"| EXECUTE["执行强化"]
    
    EXECUTE --> ROLL{"随机判定"}
    
    ROLL --> |"成功 ✓"| SUCCESS["应用属性提升<br/>等级 +1"]
    ROLL --> |"失败 ✗"| FAIL["执行失败惩罚"]
    
    SUCCESS --> RESULT_GUI["显示结果"]
    FAIL --> RESULT_GUI
    
    RESULT_GUI --> TAKE["领取结果"]
    TAKE --> END(["结束"])
    
    style START fill:#2d5a27,color:#fff
    style END fill:#2d5a27,color:#fff
    style CANCEL fill:#555,color:#fff
    style NO_RULE fill:#5a2d2d,color:#fff
    style MISSING fill:#5a3d2d,color:#fff
```

---

## 方式一：通过 GUI 强化

### 1. 打开强化界面

#### 方法 A：NPC 交互（推荐）

```yaml
# 配置强化 NPC
npc:
  id: strengthen_npc
  name: "<gradient:#FF6B6B:#FEC163>✦ 铁匠 ✦</gradient>"
  skin: "blacksmith"
  
  location:
    world: "world"
    x: 100
    y: 64
    z: -200
    yaw: 0
    pitch: 0
  
  interaction:
    right_click: OPEN_STRENGTHEN_GUI   # 右键打开强化界面
    left_click: SHOW_INFO              # 左键显示帮助信息
    
  # 对话选项（可选）
  dialogue:
    - "<gray>想要强化装备吗？把你的武器或防具交给我吧!</gray>"
    - "<gray>我可以帮你提升它的属性...</gray>"
```

#### 方法 B：命令行

```bash
# 基础命令：打开自己的强化界面
/emakistrengthen

# 或使用别名
/es
/strengthen
/forge upgrade

# 指定物品槽位（可选）
/emakistrengthen hand          # 强化主手物品
/emakistrengthen offhand       # 强化副手物品
/emakistrengthen helmet        # 强化头盔（穿戴中）
```

#### 方法 C：快捷键绑定

```yaml
# config.yml
hotkey:
  enabled: true
  key: "K"                      # 按 K 键打开强化界面
  require_item_in_hand: true    # 必须手持物品
  
  # 或者使用自定义按键组合
  custom_binding:
    key: "F"
    modifiers: [SHIFT]         # Shift + F
```

### 2. 强化 GUI 界面

#### 布局结构

```
┌─────────────────────────────────────┐
│  ╔═════════════════════════════╗   │
│  ║     ✦ 装备强化台 ✦        ║   │  ← 标题栏
│  ╚═════════════════════════════╝   │
│                                     │
│  ┌─┐                               │
│  │⚠│  放入要强化的装备            │  ← 装备输入槽 (19)
│  └─┘                               │
│                                     │
│  ┌──┐ ┌──┐ ┌──┐                   │
│  │铁│ │青 │ │钻│                    │  ← 材料槽 (20-22)
│  │ x4│ │ x3│ │ x1│                   │
│  └──┘ └──┘ └──┘                   │
│                                     │
│      ══════════                     │
│     费用: $12,500                  │  ← 信息显示区
│     成功率: 45.0%                  │
│     属性提升: ATK +13              │
│      ══════════                     │
│                                     │
│           ┌──────┐                 │
│           │ 开始! │                │  ← 确认按钮 (40)
│           └──────┘                 │
│                                     │
│  ┌──────┐                    ┌───┐ │
│  │ 预览  │                    │ ✕ │ │  ← 功能按钮 (16, 44)
│  └──────┘                    └───┘ │
└─────────────────────────────────────┘
```

#### GUI 配置示例

```yaml
# gui/strengthen_main.yml
id: strengthen_main
title: "<gradient:#FF6B6B:#FEC163>✦ 装备强化 ✦</gradient>"
size: 27                              # 3 行

background:
  type: IMAGE
  value: "textures/gui/strengthen_bg.png"

slots:
  # ===== 装备输入槽 =====
  equipment_slot:
    slot: 11                          # 中央位置
    type: INPUT_EQUIPMENT             # 特殊类型
    
    empty_display:
      material: "minecraft:GLASS_PANE"
      name: "<yellow>[ 放入装备 ]</yellow>"
      lore:
        - "<gray>在此放置要强化的装备</gray>"
        - ""
        - "<white>支持:</white>"
        - "<white>- 武器</white>"
        - "<white>- 防具</white>"
        - "<white>- 饰品</white>"
        
    item_placed:
      show_level: true               # 显示当前等级
      show_next_rate: true           # 显示下一级成功率
      show_growth_preview: true      # 显示属性预览
      
  # ===== 材料显示槽（只读）=====
  material_preview:
    start_slot: 19
    auto_populate: true              # 自动根据配方填充
    
    missing_style:                   # 缺失材料的样式
      material: "minecraft:GRAY_DYE"
      glow: false
      overlay: "<red>✗ 缺失</red>"
      
    sufficient_style:                # 材料充足的样式
      glow: true
      overlay: "<green>✓</green>"
      
  # ===== 信息面板 =====
  info_panel:
    slots: [3, 4, 5, 12, 14]
    type: INFO_TEXT
    content:
      title: "<gold><bold>强化信息</bold></gold>"
      dynamic_fields:
        - field: current_level
          format: "<gray>当前等级: <gold>%level%</gold></gray>"
          
        - field: success_rate
          format: "<gray>成功率: <yellow>%.1f%%</yellow></gray>"
          color_by_value:            # 根据值改变颜色
            high: [80, "<green>"]     # ≥80% 绿色
            medium: [50, "<yellow>"]  # ≥50% 黄色
            low: [0, "<red>"]         # <50% 红色
            
        - field: cost
          format: "<gray>费用: <aqua>$%,d</aqua></gray>"
          
        - field: attribute_growth
          format: "<green>下级提升: %growth%</green>"
          
        - field: pity_status
          format: "<gold>保底: %pity_info%</gold>"
          condition: has_pity_active   # 只在保底激活时显示

  # ===== 操作按钮 =====
  preview_btn:
    slot: 15
    type: BUTTON
    item: "minecraft:BOOK"
    name: "<aqua>预览详情</aqua>"
    lore:
      - "<gray>查看完整强化预览</gray>"
    action:
      click: OPEN_PREVIEW_GUI
      
  confirm_btn:
    slot: 22                          # 底部中央
    type: ACTION_BUTTON
    states:
      ready:
        item: "minecraft:ANVIL"
        name: "<green><bold>确认强化</bold></green>"
        glow: true
        
      missing_materials:
        item: "minecraft:BARRIER"
        name: "<red>材料不足</red>"
        glow: false
        lore:
          - "<red>缺少以下材料:</red>"
          - "%missing_list%"
          
      max_level:
        item: "minecraft:BARRIER"
        name: "<yellow>已达上限</yellow>"
        
      on_cooldown:
        item: "minecraft:CLOCK"
        name: "<gray>冷却中</gray>"
        lore:
          - "<gray>剩余: %cooldown%s</gray>"
          
    action:
      click: STRENGTHEN_CONFIRM
      sound: "block.anvil.use"
      
  cancel_btn:
    slot: 26
    type: CLOSE_BUTTON
    item: "minecraft:BARRIER"
    name: "<red>关闭</red>"
```

### 3. 强化过程动画

当玩家确认强化后，GUI 会播放**强化动画**：

```yaml
animation_sequence:
  # 阶段1：准备（0.5秒）
  - duration: 10                       # 10 ticks = 0.5秒
    actions:
      - change_slot_item: confirm_btn
        to: "minecraft:LAVA_BUCKET"
      - play_sound: "block.lava.pop"
        volume: 0.5
      
  # 阶段2：锻造中（1-2秒）
  - duration: 30                       # 可变
    actions:
      - animate_slot: equipment_slot
        animation: SHAKE              # 抖动效果
      - cycle_items: [material_slots]
        items:                        # 循环切换图标
          - "minecraft:COAL"
          - "minecraft:CHARCOAL"
          - "minecraft:IRON_INGOT"
          - "minecraft:GOLD_INGOT"
          - "minecraft:DIAMOND"
        speed: 3                       # 每 3 ticks 切换
      - play_sound_loop: "block.anvil.use"
        interval: 10                   # 每 0.5 秒一次
        
  # 阶段3：揭晓（0.5秒）
  - duration: 10
    actions:
      - stop_all_animations
      - determine_result              # 执行随机判定
      
  # 阶段4A：成功特效（1秒）
  - condition: success
    duration: 20
    actions:
      - change_confirm_button_to: SUCCESS_STATE
      - play_sound: "entity.player.levelup"
        pitch: 1.5
      - spawn_particles:
          type: TOTEM_OF_UNDYING
          count: 40
          spread: 2.0
      - flash_screen: "#FFFFFF"
        duration: 5
      - show_result_item: result_preview_slot
        with_quality_frame: true
        
  # 阶段4B：失败特效（1秒）
  - condition: !success
    duration: 20
    actions:
      - change_confirm_button_to: FAIL_STATE
      - play_sound: "entity.villager.no"
        pitch: 0.8
      - spawn_particles:
          type: SMOKE
          count: 20
          spread: 1.5
      - shake_screen: true
        intensity: MEDIUM
      
  # 阶段4C：降级特效（额外）
  - condition: downgraded
    duration: 15
    actions:
      - play_sound: "item.shield.break"
      - show_downgrade_animation
      - update_level_display: new_level
```

---

## 方式二：命令行强化

### 基础命令

```bash
# === 打开界面 ===
/emakistrengthen                    # 打开强化 GUI
/emakistrengthen open               # 同上

# === 快速强化（跳过 GUI）===
/emakistrengthen quick              # 快速强化主手物品
/emakistrengthen quick hand         # 同上
/emakistrengthen quick helmet       # 快速强化头盔

# === 指定目标 ===
/emakistrengthen target <player>    # 为其他玩家打开（需要权限）

# === 管理员命令 ===
/emakistrengthen setlevel <level>   # 设置物品等级（管理员）
/emakistrengthen reset              # 重置物品等级为 0
/emakistrengthen max                # 直接强化到最高等级
/emakistrengthen simulate <n>       # 模拟 N 次强化（测试用）
```

### 高级命令参数

```bash
# 强制强化（忽略所有限制和费用）
/emakistrengthen force

# 使用特定配方（如果有多个适用规则）
/emakistrengthen rule <rule_id>

# 显示详细调试信息
/emakistrengthen debug
/emakistrengthen verbose

# 统计信息
/emakistrengthen stats              # 个人统计
/emakistrengthen stats global       # 全服统计
/emakistrengthen stats top 10       # 排行榜前 10
```

### Tab 补全

系统支持完整的 Tab 补全：

```bash
/emakistrengthen <Tab>              # 补全子命令
  → open, quick, setlevel, reset, stats...
  
/emakistrengthen quick <Tab>        # 补全装备槽位
  → hand, offhand, helmet, chestplate, leggings, boots
  
/emakistrengthen rule <Tab>        # 补全可用的规则 ID
  → weapon_strengthen_rule, armor_strengthen_rule...
```

---

## 常见使用场景

### 场景 1：新手首次强化

```mermaid
sequenceDiagram
    participant P as 玩家
    participant G as GUI
    participant S as 系统
    
    P->>G: 右键点击铁匠 NPC
    G->>P: 打开强化界面
    P->>G: 将木剑放入装备槽
    G->>S: 查询适用的强化规则
    S-->>G: 返回: 无匹配规则（木剑被排除）
    G-->>P: 提示: 此装备无法被强化
    
    Note over P: 换成铁剑
    
    P->>G: 将铁剑放入装备槽
    G->>S: 查询适用的强化规则
    S-->>G: 返回: weapon_strengthen_rule
    G-->>P: 显示: 
        - 当前等级: +0
        - 成功率: 100%
        - 费用: $500
        - 材料: 铁 x2
    
    P->>G: 点击"确认强化"
    G->>S: 验证材料、货币
    S->>S: 执行强化（100%成功）
    S-->>G: 返回: 成功，+1
    G->>P: 播放成功动画
    S-->>P: 物品更新为: [+1] 铁剑
```

**操作步骤：**

1. **获取基础装备** - 新手村任务或商店购买
2. **找到铁匠 NPC** - 通常在主城或新手区
3. **打开强化界面** - 右键 NPC 或使用命令
4. **放入装备** - 从背包拖入装备槽
5. **查看信息** - 确认成功率、费用、材料
6. **确认强化** - 点击确认按钮
7. **领取结果** - 强化后的装备自动返回或手动领取

### 场景 2：高等级强化（有风险）

```yaml
# 当强化到 +10 以上时：
#
# 注意事项：
# 1. 成功率显著下降（25% 以下）
# 2. 失败可能降级
# 3. 材料需求大幅增加
# 4. 费用高昂
#
# 建议策略：
# - 在保底触发时再尝试
# - 准备多套备用装备
# - 使用保护道具（如果支持）
```

**操作建议：**

```bash
# 1. 先检查保底状态
/emakistrengthen debug
# 输出:
# 连续失败次数: 3
# 保底状态: 已触发 (+10% 成功率加成)

# 2. 预览多次模拟
/emakistrengthen simulate 100
# 输出:
# 模拟 100 次:
# 成功: 28 次 (28%)
# 失败不降级: 42 次 (42%)
# 失败降级: 30 次 (30%)
# 预期等级变化: +0.02 级/次

# 3. 确认后执行
/emakistrengthen quick
```

### 场景 3：批量强化（多件装备）

对于需要强化多件装备的情况：

```java
// API 示例：批量强化
public void batchStrengthen(Player player, List<ItemStack> items) {
    StrengthenApi api = EmakiStrengthenApi.getInstance();
    
    int successCount = 0;
    int failCount = 0;
    
    for (ItemStack item : items) {
        // 检查是否可以强化
        if (!api.isStrengthenable(item)) {
            player.sendMessage("<gray>跳过: " + item.getName() + " (不可强化)</gray>");
            continue;
        }
        
        // 执行强化
        StrengthenResult result = api.strengthen(player, item);
        
        if (result.isSuccess()) {
            successCount++;
            player.sendMessage("<green>✓ " + item.getName() + " → +" + result.getNewLevel() + "</green>");
        } else {
            failCount++;
            player.sendMessage("<red>✗ " + item.getName() + ": " + result.getFailReason() + "</red>");
        }
        
        // 短暂延迟（避免过快）
        try { Thread.sleep(500); } catch (InterruptedException e) {}
    }
    
    // 汇总报告
    player.sendMessage(String.format(
        "<gold><bold>=== 批量强化完成 ===</bold></gold>\n" +
        "<green>成功: %d 件</green>\n" +
        "<red>失败: %d 件</red>",
        successCount, failCount
    ));
}
```

---

## 错误处理与提示

### 常见错误及解决方案

| 错误信息 | 原因 | 解决方案 |
| ------- | ---- | ------- |
| `此物品无法被强化` | 物品不在任何规则的适用范围内 | 检查物品类型是否支持 |
| `已达最高强化等级` | 物品已达配置的最大等级 | 无法继续强化 |
| `材料不足` | 背包中缺少所需材料 | 收集足够的材料后再试 |
| `货币不足` | 游戏币或点券不足 | 赚取更多货币 |
| `冷却中` | 距离上次强化时间太短 | 等待冷却结束 |
| `没有权限` | 缺少必要的权限节点 | 联系管理员授权 |
| `此区域禁止强化` | 当前在世界黑名单中 | 移动到允许的世界 |

### 自定义错误消息

```yaml
messages:
  errors:
    not_strengthenable:
      text: "<red>❌ %item_name% 无法被强化</red>"
      sound: "entity.villager.no"
      
    max_level_reached:
      text: "<yellow>⚠ %item_name% 已经是最高等级 (+%max%)</yellow>"
      sound: "note.pling"
      
    insufficient_materials:
      text: "<red>❌ 材料不足!</red>"
      detail_format: "<gray>缺少: %material_name% x%d</gray>"
      sound: "item.shield.break"
      
    insufficient_currency:
      text: "<red>❌ 货币不足!</red>"
      detail_format: "<gray>需要: $%,d | 当前: $%,d</gray>"
      sound: "entity.villager.no"
      
    on_cooldown:
      text: "<gray>⏳ 冷却中 (%ds)</gray>"
      sound: "click"
      
    no_permission:
      text: "<red>❌ 你没有权限执行此操作</red>"
      sound: "entity.endermen.teleport"
      
    world_restricted:
      text: "<red>❌ 此世界禁止强化</red>"
      sound: "entity.villager.no"

  successes:
    normal:
      text: "<green><bold>✅ 强化成功!</bold></green>"
      detail: "<white>%item_name% → <gold>+%new_level%</gold></white>"
      sound: "entity.player.levelup"
      
    milestone:
      text: "<gold><bold>🎉 达到里程碑等级 +%level%!</bold></gold>"
      broadcast: true
      fireworks: true
      
    pity_triggered:
      text: "<gradient:#FFD700:#FFA500><bold>✨ 保底已触发!</bold></gradient>"
      sound: "ui.toast.challenge_complete"
```

---

## 性能优化与最佳实践

### 对于服务器管理员

```yaml
# 1. 合理设置最大等级
strengthen:
  max_level: 20                      # 不要设太高，否则计算量大
  
# 2. 启用缓存
performance:
  cache_rules: true                 # 缓存规则查询结果
  cache_player_data: true           # 缓存玩家数据
  
# 3. 异步处理非关键操作
async:
  calculate_success_rate: true       # 异步计算成功率
  log_statistics: true              # 异步记录统计
  save_player_data: true            # 异步保存数据
  
# 4. 限制同时强化人数
limits:
  concurrent_strengthen_per_player: 1  # 单人同时只能 1 个
  global_queue_size: 10             # 全局队列最大 10 个
```

### 对于开发者

```java
// 最佳实践示例
@EventHandler(priority = EventPriority.HIGH)
public void onStrengthen(EmakiStrengthenCompleteEvent event) {
    // 1. 使用异步处理耗时操作
    Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {
        // 记录到数据库
        database.logStrengthen(event);
        
        // 更新统计缓存
        statisticsCache.invalidate(event.getPlayer().getUniqueId());
    });
    
    // 2. 条件性广播（避免刷屏）
    if (event.getNewLevel() >= 15 && event.isSuccess()) {
        // 只广播高等级成功
        Bukkit.broadcast(buildSuccessMessage(event));
    }
    
    // 3. 批量更新（减少数据库写入）
    if (shouldFlushStats()) {
        flushStatistics();
    }
}
```

---

## 相关文档

- [Strengthen 强化系统](./EmakiStrengthen-Strengthening-System.md)
- [Strengthen 配方](./EmakiStrengthen-Recipes.md)
- [CoreLib GUI 系统](./EmakiCoreLib-GUI-System.md)
