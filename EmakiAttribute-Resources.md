# Attribute 资源包 (Resources) v3.0.0

资源包是 EmakiAttribute v3.0.0 提供的**可选客户端资源增强包**，用于改善 GUI 界面显示、自定义物品模型、品质边框材质等视觉效果。

## 概述

资源包为 Emaki 插件套件提供以下视觉增强：

- **自定义 GUI 背景** - 锻造台、强化台等界面的专属背景
- **品质边框材质** - 不同品质等级的物品边框纹理
- **属性图标** - 属性系统使用的图标素材
- **音效文件** - 自定义锻造、强化成功的音效
- **字体文件** - 支持特殊字符和符号的字体
- **语言文件** - 多语言支持（可选）

---

## 安装方式

### 方法一：自动下载（推荐）

```yaml
# config.yml
resources:
  auto_download: true
  version: "3.0.0"
  
# 首次启动时自动下载到服务器
# 路径：plugins/EmakiCoreLib/resources/
```

### 方法二：手动安装

1. 从 [Releases](https://github.com/emakimc/Emaki/releases) 页面下载最新资源包
2. 解压到 `plugins/EmakiCoreLib/resources/` 目录
3. 重启服务器或在游戏中执行：
   ```bash
   /emakicorelib reload resources
   ```

### 方法三：服务端资源包（推荐生产环境）

对于公开服务器，建议将资源包托管并配置自动分发：

```yaml
resources:
  # 服务端资源包 URL
  url: "https://example.com/resources/emaki-v3.0.0.zip"
  
  # 资源包 SHA1 哈希（用于验证完整性）
  sha1: "a1b2c3d4e5f6..."
  
  # 是否强制使用（玩家不使用则踢出）
  required: false
  
  # 提示消息
  prompt_message: "<gold>【Emaki】</gold><gray>检测到资源包更新，是否下载？</gray>"
```

---

## 资源包结构

```
resources/
├── pack.mcmeta                  # 资源包元信息
├── pack.png                     # 资源包图标
├── assets/
│   └── minecraft/
│       ├── textures/
│       │   ├── gui/            # GUI 纹理
│       │   │   ├── forge_background.png
│       │   │   ├── strengthen_background.png
│       │   │   └── recipe_book_background.png
│       │   │
│       │   ├── quality/        # 品质边框
│       │   │   ├── common.png
│       │   │   ├── uncommon.png
│       │   │   ├── rare.png
│       │   │   ├── epic.png
│       │   │   └── legendary.png
│       │   │
│       │   └── attributes/     # 属性图标
│       │       ├── str.png
│       │       ├── dex.png
│       │       ├── int.png
│       │       └── ...
│       │
│       ├── sounds/             # 音效文件
│       │   ├── forge_success.ogg
│       │   ├── forge_fail.ogg
│       │   ├── strengthen_success.ogg
│       │   └── quality_up.ogg
│       │
│       └── font/               # 字体文件
│           ├── emaki_icons.json
│           └── emaki_icons.png
│
└── lang/                       # 语言文件（可选）
    ├── zh_cn.json              # 简体中文
    ├── en_us.json              # 英语
    └── ja_jp.json              # 日语
```

---

## 配置详解

### pack.mcmeta 示例

```json
{
  "pack": {
    "pack_format": 22,
    "description": "Emaki Plugin Suite Resources v3.0.0"
  }
}
```

> 注意：`pack_format` 需要与服务器版本对应：
> - 1.20.2+: 18
> - 1.20.4+: 22
> - 1.21+: 34

### 品质边框配置

```yaml
quality:
  # 是否启用品质边框
  enabled: true
  
  # 边框渲染模式
  render_mode: OVERLAY          # OVERLAY / UNDERLAY / REPLACE
  
  # 各品质配置
  tiers:
    common:
      enabled: true
      texture: "quality/common.png"
      color: "<white>"
      glow: false
      thickness: 1
      
    uncommon:
      enabled: true
      texture: "quality/uncommon.png"
      color: "<green>"
      glow: false
      thickness: 1
      
    rare:
      enabled: true
      texture: "quality/rare.png"
      color: "<aqua>"
      glow: true
      thickness: 2
      glow_color: "#55FFFF"
      
    epic:
      enabled: true
      texture: "quality/epic.png"
      color: "<light_purple>"
      glow: true
      thickness: 2
      glow_color: "#AA00FF"
      
    legendary:
      enabled: true
      texture: "quality/legendary.png"
      color: "<gold>"
      glow: true
      thickness: 3
      glow_color: "#FFAA00"
      animation: PULSE         # NONE / PULSE / RAINBOW
```

### GUI 背景配置

```yaml
gui:
  backgrounds:
    forge_gui:
      enabled: true
      texture: "gui/forge_background.png"
      opacity: 0.8             # 透明度 (0.0 - 1.0)
      
    strengthen_gui:
      enabled: true
      texture: "gui/strengthen_background.png"
      opacity: 0.85
      
    recipe_book_gui:
      enabled: true
      texture: "gui/recipe_book_background.png"
      opacity: 0.9
      
  # 默认背景（未指定时使用）
  default:
    texture: "gui/default_background.png"
    opacity: 0.75
```

### 音效配置

```yaml
sounds:
  # 是否启用自定义音效
  enabled: true
  
  # 音量倍率（全局）
  global_volume: 1.0
  
  # 各场景音效
  events:
    forge_start:
      sound: "emaki:forge.start"
      volume: 0.8
      pitch: 1.0
      
    forge_success:
      sound: "emaki:forge.success"
      volume: 1.0
      pitch: 1.2
      
    forge_fail:
      sound: "emaki:forge.fail"
      volume: 0.6
      pitch: 0.8
      
    strengthen_success:
      sound: "emaki:strengthen.success"
      volume: 1.0
      pitch: 1.3
      
    strengthen_fail:
      sound: "emaki:strengthen.fail"
      volume: 0.5
      pitch: 0.7
      
    quality_upgrade:
      sound: "emaki:quality.upgrade"
      volume: 1.0
      pitch: 1.5
      
    legendary_forge:
      sound: "emaki:forge.legendary"
      volume: 1.2
      pitch: 0.9
```

---

## 自定义资源

### 替换默认纹理

你可以替换资源包中的任何文件来自定义外观：

1. 在 `plugins/EmakiCoreLib/resources/custom/` 创建相同路径的文件
2. 重载资源：`/emakicorelib reload resources`
3. 自定义文件会覆盖默认文件

示例目录结构：

```
custom/
├── textures/
│   ├── quality/
│   │   └── legendary.png      # 自定义传说品质边框
│   └── gui/
│       └── forge_background.png  # 自定义锻造界面背景
└── sounds/
    └── forge_success.ogg       # 自定义成功音效
```

### 创建新品质等级

如果你添加了自定义品质等级：

```yaml
# 1. 在品质配置中添加新等级
quality:
  tiers:
    mythic:
      enabled: true
      texture: "quality/mythic.png"  # 你需要提供此纹理
      color: "<red>"
      glow: true
      thickness: 4
      glow_color: "#FF0000"
      animation: RAINBOW

# 2. 将纹理放入 resources/custom/textures/quality/mythic.png
# 3. 重载资源
```

---

## 性能影响

### 资源包大小

| 组件 | 大小 | 说明 |
| ---- | ---- | ---- |
| GUI 背景 | ~500 KB | 3 个界面背景 |
| 品质边框 | ~200 KB | 5 个品质等级 |
| 属性图标 | ~300 KB | 15+ 个图标 |
| 音效文件 | ~1 MB | 6 个音效 |
| 字体文件 | ~100 KB | 图标字体 |
| **总计** | **~2.1 MB** | 完整资源包 |

### 优化建议

1. **按需启用** - 只启用你需要的组件
2. **压缩纹理** - 使用优化的 PNG 格式
3. **延迟加载** - 音效和稀有品质纹理延迟加载
4. **缓存策略** - 客户端会缓存资源包，首次加载后无额外开销

```yaml
resources:
  optimization:
    # 只启用需要的组件
    gui_backgrounds: true
    quality_borders: true
    attribute_icons: false      # 如果不需要可以关闭
    custom_sounds: true
    
    # 纹理压缩
    compress_textures: true
    compression_level: MEDIUM   # LOW / MEDIUM / HIGH
```

---

## 故障排查

### 常见问题

**1. 资源包未生效**

```bash
# 排查步骤：
# 1. 确认资源包已正确放置
/emakicorelib resources status

# 2. 检查客户端是否接受资源包
#    Esc → Options → Resource Packs → 查看状态

# 3. 手动重载
/emakicorelib reload resources
```

**2. 纹理显示异常**

```yaml
# 可能原因：
# 1. PNG 格式错误（必须为 RGBA 32位）
# 2. 尺寸不符合要求（必须是 2 的幂次方）
# 3. 文件路径错误

# 解决方案：
# 1. 使用工具检查 PNG 格式
# 2. 确保尺寸为 16x16, 32x32, 64x64 等
# 3. 检查文件名和路径的大小写
```

**3. 音效无法播放**

```yaml
# 可能原因：
# 1. 音频格式不支持（仅支持 OGG Vorbis）
# 2. 采样率不正确（推荐 44100 Hz）
# 3. 客户端音效设置问题

# 解决方案：
# 1. 转换为 OGG 格式
# 2. 设置正确的采样率
# 3. 让玩家检查 Minecraft 音效设置
```

### 调试命令

```bash
# 查看资源包状态
/emakicorelib resources status

# 测试特定资源
/emakicorelib resources test <resource_path>

# 清除客户端缓存（强制重新下载）
/emakicorelib resources clear-cache

# 导出当前资源包
/emakicorelib resources export <output_file>
```

---

## 相关文档

- [属性系统](./EmakiAttribute-Attribute-System.md)
- [伤害引擎](./EmakiAttribute-Damage-Engine.md)
- [Forge 品质系统](./EmakiForge-Quality-System.md)
