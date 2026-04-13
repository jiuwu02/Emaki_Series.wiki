# Forge GUI 系统 v3.0.0

EmakiForge 的 GUI 系统基于 CoreLib 的 GUI 框架构建，提供**锻造界面**、**配方浏览**、**物品预览**等功能。它支持模板化、动态渲染、品质可视化等高级特性。

## 系统架构

```mermaid
graph TB
    subgraph GUI层["GUI 层"]
        MAIN["主界面<br/>ForgeMainGUI"]
        RECIPE["配方详情<br/>RecipeDetailGUI"]
        PREVIEW["结果预览<br/>ResultPreviewGUI"]
        CATALOG["配方图鉴<br/>CatalogGUI"]
    end
    
    subgraph 渲染引擎["渲染引擎"]
        SLOT["槽位渲染器"]
        ITEM["物品渲染器"]
        QUALITY["品质渲染器"]
        ANIM["动画系统"]
    end
    
    subgraph 数据源["数据源"]
        REGISTRY["配方注册表"]
        QUALITY_SYS["品质系统"]
        PLAYER_DATA["玩家数据"]
    end
    
    MAIN --> SLOT & ITEM & QUALITY & ANIM
    RECIPE --> SLOT & ITEM & ANIM
    PREVIEW --> ITEM & QUALITY & ANIM
    CATALOG --> SLOT & ITEM
    
    REGISTRY --> MAIN & RECIPE & CATALOG
    QUALITY_SYS --> PREVIEW & MAIN
    PLAYER_DATA --> ALL_GUIS
```

### 核心特性

- **模板化设计** - YAML 定义布局，支持继承和覆盖
- **动态内容** - 根据玩家数据、配方状态实时更新
- **品质可视化** - 边框、发光、动画等效果
- **交互反馈** - 悬停提示、点击动画、音效
- **响应式布局** - 支持不同尺寸的 GUI（3行/4行/5行/6行）
- **多语言支持** - 自动适配玩家语言设置

---

## 主锻造界面 (Forge Main)

### 布局结构

```
┌─────────────────────────────────────┐
│  0  1  2  3  4  5  6  7  8         │  ← 装饰栏
│  9 10 11 12 13 14 15 16 17         │  ← 信息栏
│ 18 19 20 21 22 23 24 25 26         │  ← 工作区
│ 27 28 29 30 31 32 33 34 35         │  ← 材料区
│ 36 37 38 39 40 41 42 43 44         │  ← 控制区
│ 45 46 47 48 49 50 51 52 53         │  ← 底部栏
└─────────────────────────────────────┘
```

### 配置示例

```yaml
# gui/forge_main.yml
id: forge_main
title: "<gradient:#FF6B6B:#FEC163>✦ 锻造台 ✦</gradient>"
size: 54                              # 6 行 x 9 列

# === 背景配置 ===
background:
  type: IMAGE                         # COLOR / IMAGE / PATTERN
  value: "textures/gui/forge_background.png"
  
  # 自定义颜色（如果使用纯色背景）
  color: "#1a1a2e"
  
  # 图案模式（如使用 PATTERN）
  pattern:
    type: CHECKERBOARD               # CHECKERBOARD / GRADIENT / DOTS
    primary: "#16213e"
    secondary: "#1a1a2e"

# === 槽位定义 ===
slots:
  # ===== 装饰边框 (0-8, 9, 17, 18, 26, 35, 44, 45-53) =====
  border:
    slots: [0,1,2,3,,5,6,7,8, 9,17, 18,26, 35,44, 45,46,47,48,49,50,51,52,53]
    item: "minecraft:GRAY_STAINED_GLASS_PANE"
    name: " "
    
    # 动态装饰（可选）
    animated: true
    animation_type: IDLE              # IDLE / WORKING / SUCCESS / FAIL
    frames:
      - material: "minecraft:GRAY_STAINED_GLASS_PANE"
      - material: "minecraft:LIGHT_GRAY_STAINED_GLASS_PANE"
        delay: 10                     # 每 10 tick 变换
      
  # ===== 信息显示区 =====
  info_title:
    slot: 4                           # 顶部中央
    type: INFO_TEXT
    content:
      text: "<gold><bold>装备锻造</bold></gold>"
      
  recipe_name:
    slot: 13                          # 中央上方
    type: DYNAMIC_TEXT
    source: selected_recipe.name       # 从选中的配方获取
    default: "<gray>选择配方...</gray>"
    
  # ===== 工作区 =====
  # 基础物品输入槽
  base_input:
    slot: 19
    type: INPUT_BASE                  # 特殊类型：基础物品输入
    
    # 空槽位显示
    empty_item:
      material: "minecraft:GLASS_PANE"
      name: "<yellow>放入基础装备</yellow>"
      lore:
        - "<gray>在此放置要锻造的装备</gray>"
        
    # 已放置物品时
    display_mode: SHOW_WITH_INFO       # 显示物品 + 额外信息
    overlay_text:
      - "<green>✓ 可用</green>"
      - ""
      - "<white>点击移除</white>"
      
    # 过滤器（可选）
    filter:
      accept_types:
        - SWORD
        - AXE
        - BOW
        
  # 材料槽位
  material_1:
    slot: 20
    type: INPUT_MATERIAL              # 材料输入类型
    required: true                    # 必须填写
    
    # 材料预览（从配方读取）
    preview_from_recipe: true          # 自动从选中配方获取材料需求
    
  material_2:
    slot: 21
    type: INPUT_MATERIAL
    required: true
    
  material_3:
    slot: 22
    type: INPUT_MATERIAL
    required: false                   # 可选材料
    
  # 结果预览槽
  result_preview:
    slot: 24
    type: OUTPUT_PREVIEW              # 结果预览类型
    
    # 未开始时显示
    idle_display:
      material: "minecraft:BARRIER"
      name: "<red>结果预览</red>"
      lore:
        - "<gray>选择配方并放入材料后</gray>"
        - "<gray>显示锻造结果</gray>"
        
    # 计算中动画
    calculating_animation:
      enabled: true
      items:
        - "minecraft:COAL"
        - "minecraft:CHARCOAL"
        - "minecraft:IRON_INGOT"
        - "minecraft:GOLD_INGOT"
        - "minecraft:DIAMOND"
      speed: 5                        # 每 5 tick 切换
      
  # ===== 控制按钮 =====
  select_recipe:
    slot: 16
    type: BUTTON                      # 按钮类型
    item: "minecraft:BOOK"
    name: "<aqua>选择配方</aqua>"
    lore:
      - "<gray>点击打开配方列表</gray>"
    action:
      click: OPEN_GUI                 # 打开其他 GUI
      target: catalog                 # 目标 GUI ID
      args: {}                        # 传递参数
      
  start_forge:
    slot: 40
    type: ACTION_BUTTON               # 动作按钮
    item: "minecraft:ANVIL"
    name: "<green><bold>开始锻造!</bold></green>"
    lore:
      - "<gray>确认后开始锻造过程</gray>"
    conditions:
      require_base: true             # 需要基础物品
      require_materials: true        # 需要所有必需材料
      require_recipe: true           # 需要选择配方
    action:
      click: FORGE_START             # 触发锻造
      sound: "block.anvil.use"        # 点击音效
      
    # 状态变化
    states:
      ready:                          # 就绪状态
        item: "minecraft:ANVIL"
        name: "<green><bold>开始锻造!</bold></green>"
        glow: true
        
      missing_input:                  # 缺少输入
        item: "minecraft:BARRIER"
        name: "<red>缺少材料</red>"
        glow: false
        
      working:                        # 锻造中
        item: "minecraft:LAVA_BUCKET"
        name: "<yellow>锻造中...</yellow>"
        glow: true
        animation: SPIN              # 旋转动画
        
  cancel:
    slot: 44
    type: CLOSE_BUTTON                # 关闭按钮
    item: "minecraft:BARRIER"
    name: "<red>取消</red>"
    lore:
      - "<gray>关闭锻造界面</gray>"
```

---

## 配方图鉴界面 (Catalog)

### 分页浏览系统

```yaml
# gui/catalog.yml
id: catalog
title: "<gold>配方图鉴</gold>"
size: 54

# 分类标签页
tabs:
  weapons:
    icon: "minecraft:DIAMOND_SWORD"
    name: "<red>武器</red>"
    slot: 10
    recipes_group: weapons            # 对应的配方组
    
  armor:
    icon: "minecraft:DIAMOND_CHESTPLATE"
    name: "<blue>防具</blue>"
    slot: 12
    recipes_group: armor
    
  accessories:
    icon: "minecraft:EMERALD"
    name: "<green>饰品</green>"
    slot: 14
    recipes_group: accessories
    
  misc:
    icon: "minecraft:CRAFTING_TABLE"
    name: "<gray>其他</gray>"
    slot: 16
    recipes_group: misc

# 配方列表区域
recipe_list:
  start_slot: 18                      # 起始槽位
  end_slot:44                         # 结束槽位
  columns: 7                          # 每行 7 个
  
  # 配方卡片样式
  card_style:
    size: 1x1                         # 单格卡片
    
    # 卡片内容
    show_icon: true                   # 显示配方图标
    show_name: true                   # 显示名称（在悬停时）
    show_requirements: true           # 显示简要需求
    
    # 可用性指示
    availability_indicator: true
    available_color: "<green>"        # 可用：绿色
    unavailable_color: "<red>"        # 不可用：红色
    locked_color: "<dark_gray>"       # 未解锁：灰色
    
    # 点击行为
    on_click: OPEN_RECIPE_DETAIL      # 打开详情
    
# 详情面板
detail_panel:
  area: [0, 8, 9, 17]                # 左侧区域（用于显示选中配方的详情）
  
  sections:
    - id: title
      slot: 4
      type: TEXT
      source: selected_recipe.name
      
    - id: description
      slots: [9,10,11,12,13,14,15,16]
      type: LORE
      source: selected_recipe.description
      
    - id: requirements
      slots: [27,28,29,30,31,32,33,34]
      type: MATERIAL_LIST
      source: selected_recipe.materials
      highlight_missing: true         # 高亮缺失材料
      
    - id: result_preview
      slot: 22
      type: ITEM_PREVIEW
      source: selected_recipe.result
      
    - id: craft_button
      slot: 40
      type: ACTION_BUTTON
      action: SELECT_AND_RETURN       # 选择此配方并返回主界面
```

---

## 结果预览界面 (Result Preview)

### 品质展示

```yaml
# gui/result_preview.yml
id: result_preview
title: "<gradient:#FFD700:#FFA500>锻造结果</gradient>"
size: 27                             # 3 行

# 背景特效
effects:
  success:
    particles:
      - type: TOTEM_OF_UNDYING
        count: 50
        spread: 2.0
        offset_y: 1.0
        
    sounds:
      - "entity.player.levelup"
      delay: 0
      
    screen_flash:
      color: "#FFFFFF"
      duration: 20                    # 1 秒
      
  legendary:
    particles:
      - type: END_ROD
        count: 100
        spread: 3.0
        color: "#FFD700"
        
    sounds:
      - "entity.ender_dragon.growl"
      
    fireworks: true                   # 发射烟花

# 结果物品展示
result_display:
  slot: 13                            # 中央位置
  size: LARGE                         # 大尺寸显示
  
  # 物品框架
  frame:
    type: QUALITY_FRAME               # 根据品质自动调整
    quality_source: result.quality     # 品质来源
    
    # 各品质的框架样式
    common:
      border_color: "#AAAAAA"
      thickness: 2
      glow: false
      
    rare:
      border_color: "#5555FF"
      thickness: 3
      glow: true
      glow_color: "#5555FF"
      
    epic:
      border_color: "#AA00AA"
      thickness: 3
      glow: true
      glow_color: "#AA00AA"
      animation: PULSE              # 脉冲
      
    legendary:
      border_color: "#FFD700"
      thickness: 4
      glow: true
      glow_color: "#FFD700"
      animation: RAINBOW            # 彩虹循环
      special_effects:
        - STARS                     # 星星粒子
        - SPARKLE                  # 闪烁

# 属性对比
attribute_comparison:
  area: [10, 11, 15, 16]            # 左右两侧
  
  layout: SIDE_BY_SIDE              # 并排对比
  left_label: "<gray>原属性:</gray>"
  right_label: "<green>新属性:</green>"
  
  # 高亮提升的属性
  highlight_improvements: true
  improvement_color: "<green>"
  improvement_format: "+%.1f"
  
  # 显示格式
  format: "%attr_name%: %value%"
  
# 操作按钮
actions:
  take_item:
    slot: 22
    item: "minecraft:EMERALD"
    name: "<green>领取物品</green>"
    action: TAKE_RESULT
    
  try_again:
    slot: 24
    item: "minecraft:ANVIL"
    name: "<yellow>再次锻造</yellow>"
    condition: has_materials          # 如果还有材料
    action: RETRY_FORGE
    
  close:
    slot: 26
    item: "minecraft:BARRIER"
    name: "<red>关闭</red>"
    action: CLOSE
```

---

## 动态渲染与动画

### 槽位动画系统

```yaml
animation_system:
  # 内置动画类型
  types:
    # 旋转动画（适合工作状态）
    spin:
      description: "物品图标旋转"
      config:
        speed: 10                     # 旋转速度（度/tick）
        axis: Y                       # 旋转轴
        
    # 脉冲动画（适合稀有物品）
    pulse:
      description: "缩放脉冲"
      config:
        min_scale: 0.8
        max_scale: 1.2
        period: 30                    # 周期（tick）
        
    # 彩虹循环（适合传说品质）
    rainbow:
      description: "颜色循环"
      config:
        speed: 5
        saturation: 1.0
        
    # 抖动动画（适合错误状态）
    shake:
      description: "左右抖动"
      config:
        amplitude: 2                  # 抖动幅度（像素）
        duration: 10                  # 持续时间（tick）
        
    # 浮动动画（适合悬浮物品）
    float:
      description: "上下浮动"
      config:
        amplitude: 3                  # 浮动幅度
        period: 40                    # 周期

# 应用动画到槽位
slot_animations:
  working_slot:
    slot: 40
    animation: spin
    trigger: STATE_WORKING            # 当状态为 WORKING 时触发
    
  legendary_result:
    slot: 13
    animation: rainbow
    trigger: QUALITY_LEGENDARY        # 当品质为传说时触发
```

### 条件渲染

```yaml
conditional_rendering:
  # 根据条件改变槽位外观
  rules:
    - id: material_sufficient
      condition: player_has_materials   # 玩家有足够材料
      apply_to: [start_button]
      changes:
        glow: true
        name: "<green>开始锻造!</green>"
        
    - id: material_missing
      condition: !player_has_materials
      apply_to: [start_button]
      changes:
        glow: false
        name: "<red>缺少材料</red>"
        item: "minecraft:BARRIER"
        
    - id: vip_bonus_available
      condition: player_vip_level >= 2
      apply_to: [result_preview]
      changes:
        bonus_indicator: true
        overlay_text:
          - "<gold>VIP 加成已激活</gold>"
```

---

## API 使用

### 创建自定义 GUI

```java
// 创建锻造 GUI
ForgeGuiBuilder builder = ForgeGui.builder()
    .id("custom_forge")
    .title(MiniMessage.miniMessage().deserialize(
        "<gradient:#FF6B6B:#FEC163>自定义锻造台</gradient>"
    ))
    .size(54)
    .setBackground(GuiBackground.image("textures/custom_bg.png"));

// 添加槽位
builder.slot(19, GuiSlot.builder()
    .type(SlotType.INPUT_BASE)
    .emptyItem(ItemStack.of(Material.GLASS_PANE)
        .name("<yellow>放入装备</yellow>")
        .build())
    .filter(ItemFilter.type(Sword.class))
    .build());

// 添加按钮
builder.slot(40, GuiSlot.builder()
    .type(SlotType.ACTION_BUTTON)
    .item(ItemStack.of(Material.ANVIL)
        .name("<green>开始锻造</green>")
        .glow(true)
        .build())
    .onClick((player, event) -> {
        // 处理点击事件
        ForgeManager.startForge(player);
    })
    .build());

// 注册 GUI
GuiManager manager = EmakiForgeApi.getGuiManager();
manager.registerGui(builder.build());
```

### 动态更新 GUI

```java
// 监听玩家数据变化，实时更新 GUI
@EventHandler
public void onInventoryClick(InventoryClickEvent event) {
    if (!(event.getWhoClicked() instanceof Player player)) return;
    if (!isForgeGui(event.getInventory())) return;
    
    // 更新材料充足状态
    updateMaterialStatus(player);
    
    // 更新按钮状态
    updateButtonState(player);
}

// 强制刷新特定槽位
public void refreshResultPreview(Player player, ItemStack result) {
    GuiInstance gui = getOpenGui(player);
    if (gui != null) {
        gui.updateSlot(13, slot -> {
            slot.setItem(result);
            slot.setQualityFrame(getQuality(result));
            slot.playAnimation("legendary");
        });
    }
}
```

### 自定义渲染器

```java
// 注册自定义品质渲染器
QualityRenderer renderer = new QualityRenderer() {
    @Override
    public Component renderQualityBorder(QualityTier tier, ItemStack item) {
        switch (tier) {
            case LEGENDARY:
                return MiniMessage.miniMessage().deserialize(
                    "<gradient:#FFD700:#FFA500>╔══════════╗</gradient>"
                );
            default:
                return Component.text("─────────");
        }
    }
    
    @Override
    public List<Particle> createQualityParticles(QualityTier tier, Location loc) {
        List<Particle> particles = new ArrayList<>();
        if (tier == QualityTier.LEGENDARY) {
            for (int i = 0; i < 50; i++) {
                particles.add(Particle.END_ROD.builder()
                    .location(loc.add(randomOffset(), 0.5, randomOffset()))
                    .color(Color.GOLD)
                    .build());
            }
        }
        return particles;
    }
};

EmakiForgeApi.getGuiManager().registerQualityRenderer(renderer);
```

---

## 性能优化建议

### 1. 缓存策略

```yaml
performance:
  caching:
    # GUI 实例缓存
    gui_instance_cache:
      enabled: true
      max_size: 100                  # 最多缓存 100 个实例
      ttl_seconds: 300               # 5 分钟过期
      
    # 物品渲染缓存
    item_render_cache:
      enabled: true
      max_size: 500
      invalidate_on_change: true     # 数据变化时自动失效
      
    # 文本解析缓存
    text_parse_cache:
      enabled: true
      max_size: 1000
```

### 2. 延迟加载

```yaml
lazy_loading:
  # 配方详情延迟加载
  recipe_details:
    load_on_demand: true             # 只在打开时加载
    preload_count: 10                # 预加载前后 10 个
    
  # 材料检查延迟
  material_check:
    debounce_ms: 200                # 200ms 防抖
    batch_updates: true             # 批量更新槽位
```

### 3. 减少重绘频率

```java
// 使用脏标记机制，只在必要时更新
public class ForgeGuiInstance extends GuiInstance {
    private boolean dirty = false;
    
    public void markDirty() {
        this.dirty = true;
    }
    
    @Override
    public void render() {
        if (!dirty) return;          // 无变化则跳过
        super.render();              // 执行实际渲染
        dirty = false;               // 重置标记
    }
}
```

---

## 相关文档

- [Forge 配方系统](./EmakiForge-Recipes.md)
- [Forge 品质系统](./EmakiForge-Quality-System.md)
- [CoreLib GUI 系统](./EmakiCoreLib-GUI-System.md)
