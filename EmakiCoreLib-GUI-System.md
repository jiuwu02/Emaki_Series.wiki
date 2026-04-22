# CoreLib GUI 系统 (GUI System) v3.2.0

GUI 系统是 EmakiCoreLib v3.2.0 提供的**可配置自定义背包界面框架**。允许通过 YAML 定义 Minecraft GUI，包括槽位布局、物品渲染、点击处理和声音反馈。

## 系统架构

```mermaid
graph TB
    subgraph 定义层["模板定义"]
        YAML["YAML 模板文件<br/>gui/*.yml"]
        PARSER["GUI 解析器"]
    end

    subgraph 渲染层["渲染引擎"]
        SYNC["同步渲染器<br/>(SYNC)"]
        ASYNC["异步渲染器<br/>(ASYNC)"]
        CACHE["渲染缓存"]
    end

    subgraph 交互层["交互系统"]
        CLICK["点击处理器"]
        SOUND["音效系统"]
        ACTION["动作触发"]
    end

    subgraph 会话层["会话管理"]
        SESSION["GuiSession"]
        STATE["状态管理"]
        LIFECYCLE["生命周期钩子"]
    end

    YAML --> PARSER
    PARSER --> SYNC & ASYNC
    SYNC & ASYNC --> CACHE
    CACHE --> SESSION
    SESSION --> CLICK
    CLICK --> SOUND & ACTION
    ACTION --> LIFECYCLE
```

### 核心特性

- **声明式定义** - 纯 YAML 配置，无需编写 GUI 代码
- **虚拟物品系统** - 支持动态文本、条件显示、占位符替换
- **多种槽位类型** - 输入槽、输出槽、装饰槽、功能按钮等
- **点击事件处理** - 支持左键/右键/中键/丢弃等操作
- **同步/异步渲染** - 性能优化选项
- **会话管理** - 完整的打开/关闭/刷新生命周期
- **Adventure API** - v3.1.0 全面支持 MiniMessage 富文本

---

## GUI 模板结构

### 顶层字段

```yaml
# GUI 模板标识
id: my_gui                    # 唯一 ID
title: "<gold>我的界面</gold>" # 标题（支持 MiniMessage）
size: 27                      # 界面大小（必须是 9 的倍数：9/18/27/36/45/54）

# 渲染模式
render_mode: SYNC             # SYNC（同步）或 ASYNC（异步）

# 默认音效配置
default_sound:
  sound: "ui.button.click"   # 点击音效
  volume: 1.0                 # 音量
  pitch: 1.0                  # 音调

# 文字配置
text:
  prefix: "<gray>[</gray><gold>GUI</gold><gray>]</gray>"  # 消息前缀

# 槽位配置
slots: { ... }

# 虚拟物品定义
virtual_items: { ... }
```

### slots 槽位配置

槽位是 GUI 的核心组成部分，定义了每个格子的行为和外观：

```yaml
slots:
  # 格式：位置: 类型或引用
  "0-8":                     # 顶行边框
    type: DECORATION         # 装饰槽位
    item: "minecraft:gray_stained_glass_pane"
    name: "<gray> </gray>"
    
  "10-12":                   # 输入区域
    type: INPUT              # 输入槽位
    accept_filter:           # 接受过滤器（可选）
      - "minecraft:*"        # 接受所有原版物品
      
  "13":                      # 功能按钮
    type: BUTTON             # 按钮类型
    action: confirm          # 动作标识
    item: "minecraft:emerald"
    name: "<green>确认</green>"
    lore:
      - "<gray>点击确认操作</gray>"
      
  "14":                      # 输出槽
    type: OUTPUT             # 输出槽位
    read_only: true          # 只读（不可取出）
    
  "15-16":                   # 信息展示
    type: INFO               # 信息展示槽
    item: "minecraft:book"
    name: "<yellow>说明</yellow>"
    lore_dynamic:            # 动态 Lore（支持占位符）
      - "<white>当前状态: %status%</white>"
      - "<white>剩余次数: %count%</white>"
```

### virtual_items 虚拟物品

虚拟物品是不会真正存在于背包中的"显示用"物品：

```yaml
virtual_items:
  border_item:                # 虚拟物品 ID
    material: "minecraft:gray_stained_glass_pane"
    display_name: "<dark_gray>█</dark_gray>"
    lore: []
    custom_model_data: null
    
  confirm_button:
    material: "minecraft:LIME_STAINED_GLASS_PANE"
    display_name: "<green><b>✓ 确认</b></green>"
    lore:
      - "<gray>点击以确认操作</gray>"
      - ""
      - "<yellow>左键: 确认</yellow>"
      - "<red>右键: 取消</red>"
    custom_model_data: null
    enchant_glow: false       # 是否附魔发光
    flags: [HIDE_ATTRIBUTES, HIDE_ENCHANTS]  # 物品标志
    
  cancel_button:
    material: "minecraft:RED_STAINED_GLASS_PANE"
    display_name: "<red><b>✗ 取消</b></red>"
    lore:
      - "<gray>点击以取消操作</gray>"
    custom_model_data: null
```

#### 虚拟物品字段说明

| 字段                | 类型    | 必填 | 说明                               |
| ------------------- | ------- | ---- | ---------------------------------- |
| `material`          | String  | ✅    | 物品材质（支持 `minecraft:` 前缀） |
| `display_name`      | String  | ❌    | 显示名称（MiniMessage 格式）       |
| `lore`              | List    | ❌    | Lore 列表                          |
| `custom_model_data` | Integer | ❌    | 自定义模型数据                     |
| `enchant_glow`      | Boolean | ❌    | 是否显示附魔光效                   |
| `flags`             | List    | ❌    | 物品标志（HIDE_ATTRIBUTES 等）     |

#### 点击音效配置

可以为不同类型的点击配置不同的音效：

```yaml
slots:
  "13":
    type: BUTTON
    sound:
      left_click:            # 左键点击
        sound: "ui.button.click"
        volume: 1.0
        pitch: 1.2
      right_click:           # 右键点击
        sound: "entity.villager.no"
        volume: 1.0
        pitch: 0.8
```

---

## 槽位解析规则

### 位置语法

支持多种方式指定槽位位置：

```yaml
# 单个槽位
"13": { ... }

# 连续范围（使用连字符）
"0-8": { ... }     # 第 0 到第 8 个槽位

# 不连续范围（使用逗号）
"10,12,14,16": { ... }

# 混合使用
"0-3,5,7-8": { ... }

# 特殊位置别名
"corners": { ... }   # 四角（0,2,6,8 在 3x3 中）
"edges": { ... }     # 边缘（不含四角）
"border": { ... }    # 所有边缘
"center": { ... }    # 中心点
```

### 填充规则

当多个规则匹配同一槽位时：

1. **具体位置 > 范围 > 别名**
2. **后定义的覆盖先定义的**
3. **INPUT/OUTPUT 类型优先于 DECORATION**

---

## 槽位类型与点击事件

### GuiClickType 枚举

支持的点击类型：

| 枚举值             | 说明       | 触发场景     |
| ------------------ | ---------- | ------------ |
| `LEFT_CLICK`       | 左键单击   | 鼠标左键     |
| `RIGHT_CLICK`      | 右键单击   | 鼠标右键     |
| `SHIFT_LEFT`       | Shift+左键 | 快速移动     |
| `SHIFT_RIGHT`      | Shift+右键 | 快速移动全部 |
| `MIDDLE_CLICK`     | 中键点击   | 选取物品     |
| `DROP_KEY`         | 按 Q 丢弃  | 丢弃键       |
| `SWAP_WITH_HOTBAR` | 数字键交换 | 与快捷栏交换 |
| `DOUBLE_CLICK`     | 双击       | 快速整理     |

### 槽位类型 (type)

| 类型         | 用途      | 可放入 | 可取出 | 点击事件   |
| ------------ | --------- | ------ | ------ | ---------- |
| `DECORATION` | 装饰/边框 | ❌      | ❌      | 仅音效     |
| `INPUT`      | 输入槽    | ✅      | ✅      | 自定义     |
| `OUTPUT`     | 输出结果  | ❌      | ✅*     | 自定义     |
| `BUTTON`     | 功能按钮  | ❌      | ❌      | 自定义     |
| `INFO`       | 信息展示  | ❌      | ❌      | 仅音效     |
| `PAGE_PREV`  | 上一页    | ❌      | ❌      | 内置翻页   |
| `PAGE_NEXT`  | 下一页    | ❌      | ❌      | 内置翻页   |
| `CLOSE`      | 关闭按钮  | ❌      | ❌      | 关闭界面   |
| `DYNAMIC`    | 动态槽位  | ✅      | ✅      | 高度自定义 |

> *注：OUTPUT 默认可取出，可通过 `read_only: true` 设为只读。

---

## 单槽位配置说明

完整的单槽位配置示例：

```yaml
"13":
  # === 基础属性 ===
  type: BUTTON                          # 槽位类型
  
  # === 物品外观（静态）===
  item: "minecraft:emerald"             # 物品材质
  name: "<green>确认按钮</green>"       # 显示名称
  lore:                                 # Lore 列表
    - "<gray>点击确认锻造</gray>"
    - ""
    - "<yellow>需要材料:</yellow>"
    - "<white>- 钻石 x5</white>"
    - "<white>- 金锭 x10</white>"
  amount: 1                             # 数量
  custom_model_data: 1001               # 自定义模型
  enchant_glow: true                    # 附魔光效
  flags:                                # 物品标志
    - HIDE_ATTRIBUTES
    - HIDE_ENCHANTS
    - HIDE_PLACED_ON
    - HIDE_DESTROYS
    - HIDE_UNBREAKABLE
  
  # === 物品外观（动态）===
  name_dynamic: "<green>%button_text%</green>"  # 动态名称
  lore_dynamic:                                    # 动态 Lore
    - "<white>价格: %price% 金币</white>"
    - "<gray>库存: %stock%</gray>"
  
  # === 交互行为 ===
  action: confirm                       # 动作标识（传递给处理器）
  left_action: confirm_left             # 左键专用动作
  right_action: cancel                  # 右键专用动作
  
  # === 音效配置 ===
  sound:
    left_click:
      sound: "ui.button.click"
      volume: 1.0
      pitch: 1.2
    right_click:
      sound: "entity.villager.no"
      volume: 1.0
      pitch: 0.8
  
  # === 条件显示 ===
  condition: "%player_level% >= 10"     # 显示条件（不满足则隐藏/替换）
  fallback_item: "minecraft:BARRIER"    # 条件不满足时的替代物品
  fallback_name: "<red>锁定</red>"      # 替代名称
  
  # === 过滤器（仅 INPUT）===
  accept_filter:
    - "minecraft:diamond_*"             # 通配符匹配
    - "mmoi:weapon_*"                   # MMOItems 物品源
  deny_filter:
    - "minecraft:air"                   # 拒绝空气
```

---

## 会话生命周期

### GuiSession 核心状态

```java
public class GuiSession {
    private UUID playerId;              // 玩家 ID
    private String guiId;               // GUI 模板 ID
    private Inventory inventory;        // Bukkit Inventory 对象
    private Map<Integer, Object> state; // 会话状态数据
    private long openTime;              // 打开时间戳
    private boolean active;             // 是否活跃
}
```

### GuiSessionHandler 接口

自定义 GUI 行为需要实现此接口：

```java
public interface GuiSessionHandler {
    /**
     * GUI 打开时调用
     */
    void onOpen(GuiSession session);
    
    /**
     * GUI 关闭时调用
     */
    void onClose(GuiSession session);
    
    /**
     * 槽位点击时调用
     */
    void onClick(GuiSession session, int slot, GuiClickType clickType);
    
    /**
     * 内容变化时调用（输入/输出槽位物品变更）
     */
    void onContentChange(GuiSession session);
    
    /**
     * 定时刷新（可选实现）
     */
    default void onTick(GuiSession session) {}
}
```

### 生命周期流程

```mermaid
sequenceDiagram
    participant Player as 玩家
    participant API as GUI API
    participant Handler as SessionHandler
    participant Inv as Inventory
    
    Player->>API: 打开 GUI
    API->>API: 创建 GuiSession
    API->>Handler: onOpen(session)
    Handler->>Inv: 初始渲染
    Inv-->>Player: 显示 GUI
    
    loop 每次点击
        Player->>Inv: 点击槽位
        Inv->>API: 点击事件
        API->>Handler: onClick(session, slot, click)
        Handler->>Handler: 处理逻辑
        Handler->>Inv: 更新界面（如需要）
    end
    
    Player->>Inv: 关闭 GUI
    Inv->>API: 关闭事件
    API->>Handler: onClose(session)
    API->>API: 清理会话数据
```

---

## 渲染管线

### 同步渲染 (SYNC)

默认模式，在主线程中立即渲染。

**优点：**
- ✅ 可以安全访问 Bukkit API
- ✅ 数据一致性有保障
- ✅ 实现简单

**缺点：**
- ⚠️ 可能造成主线程卡顿（复杂 GUI 时）

**适用场景：**
- 简单 GUI（< 30 槽位）
- 需要实时访问玩家数据的界面
- 低频使用的界面

### 异步渲染 (ASYNC)

在独立线程中预渲染，完成后应用到主线程。

**优点：**
- ✅ 不阻塞主线程
- ✅ 复杂 GUI 流畅度高
- ✅ 支持缓存机制

**缺点：**
- ⚠️ 不能在渲染过程中访问 Bukkit API
- ⚠️ 实现复杂度较高
- ⚠️ 可能存在短暂的数据不一致

**适用场景：**
- 复杂 GUI（> 30 槽位或有大量动态内容）
- 高频使用的界面
- 需要高性能的场景

**启用方法：**
```yaml
render_mode: ASYNC

# 异步配置（可选）
async_config:
  cache_enabled: true           # 启用渲染缓存
  cache_ttl_seconds: 30         # 缓存有效期（秒）
  max_cache_size: 100           # 最大缓存数量
  preload: true                 # 预加载常用页面
```

---

## 实际模板示例

### 锻造 GUI (forge_gui.yml)

```yaml
id: forge_gui
title: "<gold>⚒ 锻造台</gold>"
size: 54
render_mode: SYNC

default_sound:
  sound: "ui.button.click"
  volume: 1.0
  pitch: 1.0

virtual_items:
  border:
    material: "minecraft:gray_stained_glass_pane"
    display_name: "<dark_gray>█</dark_gray>"
  input_bg:
    material: "minecraft:white_stained_glass_pane"
    display_name: "<gray>放入基础装备</gray>"
  output_bg:
    material: "minecraft:green_stained_glass_pane"
    display_name: "<gray>锻造结果</gray>"
  confirm_btn:
    material: "minecraft:LIME_STAINED_GLASS_PANE"
    display_name: "<green><b>✓ 开始锻造</b></green>"
    lore:
      - "<gray>检查材料后开始锻造</gray>"
  preview_btn:
    material: "minecraft:BOOK"
    display_name: "<yellow>📋 预览</yellow>"
    lore:
      - "<gray>查看锻造详情</gray>"

slots:
  # 顶行边框
  "0-8":
    type: DECORATION
    item_ref: border
    
  # 底行边框
  "45-53":
    type: DECORATION
    item_ref: border
    
  # 侧边边框
  "9,17,18,26,36,44":
    type: DECORATION
    item_ref: border
    
  # 输入槽：基础装备
  "19":
    type: INPUT
    item_ref: input_bg
    accept_filter:
      - "minecraft:*"
      - "mmoi:*"
      - "ia:*"
      
  # 材料输入槽 1-4
  "20-23":
    type: INPUT
    item_ref: input_bg
    accept_filter:
      - "minecraft:*"
      
  # 预览信息区
  "24-25":
    type: INFO
    item: "minecraft:PAPER"
    name_dynamic: "%preview_name%"
    lore_dynamic:
      - "<gray>品质: <aqua>%quality_name%</aqua></gray>"
      - "<gray>成功率: <green>%success_rate%</green>%</gray>"
      - ""
      - "<yellow>属性加成:</yellow>"
      - "%attribute_preview%"
      
  # 输出槽
  "25":
    type: OUTPUT
    read_only: true
    item_ref: output_bg
    
  # 功能按钮
  "30":
    type: BUTTON
    item_ref: preview_btn
    action: preview
    
  "31":
    type: BUTTON
    item_ref: confirm_btn
    action: forge_start
    condition: "%can_forge% == true"
    fallback_item: "minecraft:RED_STAINED_GLASS_PANE"
    fallback_name: "<red>材料不足</red>"
    
  "40":
    type: BUTTON
    item: "minecraft:ARROW"
    name: "<gray>← 返回</gray>"
    action: back
    
  # 图鉴按钮
  "41":
    type: BUTTON
    item: "minecraft:KNOWLEDGE_BOOK"
    name: "<aqua>📖 图鉴</aqua>"
    action: recipe_book
```

### 配方图鉴 GUI（当前默认 `recipe_book.yml`）

```yaml
id: "recipe_book"
title: "<dark_gray>配方图鉴</dark_gray>"
rows: 6

slots:
  recipe_list:
    slots: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44]
    type: "recipe_list"
    item: "BOOK"
    display_name: "<gray>暂无配方</gray>"
    lore:
      - "<gray>这一页没有更多配方了"

  footer_fill:
    slots: [46, 47, 48, 50, 51, 52]
    item: "GRAY_STAINED_GLASS_PANE"
    display_name: "<gray>"
    hidden_components: ["tooltip"]

  prev_page:
    slots: [45]
    type: "prev_page"
    item: "ARROW"
    display_name: "<gray>上一页</gray>"
    lore:
      - "<gray>当前页码: <yellow>{page}/{pages}</yellow>"

  close:
    slots: [49]
    type: "close"
    item: "BARRIER"
    display_name: "<red>关闭</red>"
    lore:
      - "<gray>关闭配方图鉴</gray>"

  next_page:
    slots: [53]
    type: "next_page"
    item: "ARROW"
    display_name: "<gray>下一页</gray>"
    lore:
      - "<gray>当前页码: <yellow>{page}/{pages}</yellow>"

virtual_items:
  recipe_entry:
    display_name: "{recipe_name}"
    lore:
      - "{unlock_state}"
      - "<gray>配方ID: {recipe_id}</gray>"
      - "{crafted_state}"
      - "{click_hint}"

texts:
  recipe_entry:
    unlocked: "<green>可用</green>"
    locked: "<red>未解锁</red>"
    crafted: "<green>已完成过锻造</green>"
    uncrafted: "<gray>尚未完成锻造</gray>"
    click_hint: "<yellow>点击打开锻造界面</yellow>"
```

---

## API 使用方式

### 基本用法（同步）

```java
// 打开一个简单的 GUI
GuiManager guiManager = EmakiCoreLib.getApi().getGuiManager();

// 打开 GUI（使用默认处理器）
guiManager.open(player, "my_gui");

// 打开 GUI 并传入初始状态
Map<String, Object> initialState = new HashMap<>();
initialState.put("targetPlayer", target.getName());
initialState.put("amount", 100);

guiManager.open(player, "my_gui", initialState);

// 使用自定义处理器
guiManager.open(player, "my_gui", initialState, new MyCustomHandler());
```

### 异步用法

```java
// 异步打开（适合复杂 GUI）
CompletableFuture<GuiSession> future = guiManager.openAsync(
    player,
    "complex_gui",
    initialState
);

future.thenAccept(session -> {
    // GUI 已成功打开
    System.out.println("GUI opened for " + player.getName());
}).exceptionally(ex -> {
    // 打开失败
    ex.printStackTrace();
    return null;
});
```

### 动态替换

在运行时修改 GUI 内容：

```java
GuiSession session = guiManager.getSession(player);

if (session != null) {
    // 替换某个槽位的物品
    session.setItem(13, customItemStack);
    
    // 更新动态文本
    session.updateDynamicText(24, Map.of(
        "player_name", player.getName(),
        "balance", economy.getBalance(player)
    ));
    
    // 强制刷新整个界面
    session.refresh();
}
```

---

## 最佳实践

### 槽位规划建议

**1. 使用标准布局：**

```
标准 54 格布局：
┌─────────────────────────────────┐
│ 0  1  2  3  4  5  6  7  8 │ ← 标题栏/边框
│ 9 10 11 12 13 14 15 16 17 │ ← 内容区上
│18 19 20 21 22 23 24 25 26 │ ← 主内容区
│27 28 29 30 31 32 33 34 35 │ ← 主内容区下
│36 37 38 39 40 41 42 43 44 │ ← 内容区底
│45 46 47 48 49 50 51 52 53 │ ← 底部栏/导航
└─────────────────────────────────┘
```

**2. 功能分区明确：**

- **顶部**：标题、返回按钮
- **中间**：主要内容（输入/输出/信息）
- **底部**：确认/取消/分页导航
- **四周**：装饰边框

### 性能优化

**1. 减少动态内容：**

```yaml
# 好的做法：静态内容 + 少量关键动态字段
"13":
  name: "<green>确认</green>"           # 静态
  lore_dynamic:                           # 只有数值是动态的
    - "<white>费用: %cost%</white>"       # 这一行动态即可

# 不好的做法：所有内容都动态
"13":
  name_dynamic: "%button_name%"           # 名称也动态
  lore_dynamic:                           # 全部 Lore 都动态
    - "%line_1%"
    - "%line_2%"
    - ...
```

**2. 使用异步渲染 + 缓存：**

```yaml
# 对于复杂的图鉴类 GUI
render_mode: ASYNC
async_config:
  cache_enabled: true
  cache_ttl_seconds: 120    # 缓存 2 分钟
```

**3. 批量更新而非逐个刷新：**

```java
// 好的做法：收集所有变更后一次性刷新
session.batchUpdate(updates -> {
    updates.setItem(19, item1);
    updates.setItem(20, item2);
    updates.updateDynamicText(24, data);
});

// 不好的做法：每次变更都刷新
session.setItem(19, item1);  // 自动触发刷新
session.setItem(20, item2);  // 又触发一次刷新
```

### 安全注意事项

**1. 验证输入物品：**

```java
@Override
public void onClick(GuiSession session, int slot, GuiClickType clickType) {
    if (slot == 19) {  // 输入槽
        ItemStack item = session.getInventory().getItem(slot);
        if (item == null || item.getType() == Material.AIR) {
            return;  // 忽略空物品
        }
        
        // 验证物品是否合法
        if (!isValidInput(item)) {
            player.sendMessage("<red>无效的输入物品!</red>");
            return;
        }
    }
}
```

**2. 防止重复点击：**

```java
private final Set<UUID> cooldownPlayers = new HashSet<>();

@Override
public void onClick(GuiSession session, int slot, GuiClickType clickType) {
    UUID playerId = session.getPlayerId();
    
    if (cooldownPlayers.contains(playerId)) {
        return;  // 冷却中，忽略点击
    }
    
    cooldownPlayers.add(playerId);
    Bukkit.getScheduler().runTaskLater(plugin, () -> {
        cooldownPlayers.remove(playerId);
    }, 10L);  // 0.5 秒冷却
    
    // 处理点击...
}
```

**3. 及时清理资源：**

```java
@Override
public void onClose(GuiSession session) {
    // 清理临时数据
    session.getState().clear();
    
    // 取消定时任务
    cancelTasks(session.getPlayerId());
    
    // 保存必要的状态（如果需要）
    saveStateIfNeeded(session);
}
```

---

## 相关文档

- [动作系统](./EmakiCoreLib-Action-System.md)
- [物品源](./EmakiCoreLib-Item-Sources.md)
- [Forge GUI 模板](./EmakiForge-GUI-Templates.md)
- [Strengthen 工作流](./EmakiStrengthen-Workflow.md)
