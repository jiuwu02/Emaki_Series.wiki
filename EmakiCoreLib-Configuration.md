# 配置说明

本文档详细介绍 EmakiCoreLib 的所有配置项及其用法。

## 配置文件位置

```
plugins/EmakiCoreLib/
├── config.yml          # 主配置文件
└── lang/
    └── zh_CN.yml       # 中文语言文件
```

## 主配置文件 (config.yml)

### 完整配置示例

```yaml
# Emaki CoreLib 默认配置
config_version: "1.3.0"

text:
  default_prefix: "<gray>[<gold>Emaki CoreLib</gold>]</gray>"

item_source:
  allow_custom_registry: true

gui:
  default_sound:
    sound: "ui.button.click"
    volume: 1.0
    pitch: 1.0

action:
  debug: false
  templates:
    # forge_success_common:
    #   - 'send_message text="<green>成功获得 %forge_result_item_name%</green>"'
    #   - '@delay=10t play_sound sound=minecraft:entity.experience_orb.pickup volume=0.8 pitch=1.2'
```

### 配置项详解

#### config_version

| 属性   | 值                             |
| ------ | ------------------------------ |
| 类型   | String                         |
| 默认值 | "1.3.0"                        |
| 说明   | 配置文件版本标识，用于配置迁移 |

此值由插件内部使用，**请勿手动修改**。插件会根据此值自动迁移旧版本配置。

---

#### text.default_prefix

| 属性   | 值                                          |
| ------ | ------------------------------------------- |
| 类型   | String                                      |
| 默认值 | `<gray>[<gold>Emaki CoreLib</gold>]</gray>` |
| 说明   | 插件消息的默认前缀                          |

支持 MiniMessage 富文本格式。此前缀会自动添加到插件发送的大部分消息前。

**示例**：
```yaml
text:
  default_prefix: "<dark_aqua>[<aqua>Emaki</aqua>]</dark_aqua>"
```

---

#### item_source.allow_custom_registry

| 属性   | 值                                 |
| ------ | ---------------------------------- |
| 类型   | Boolean                            |
| 默认值 | true                               |
| 说明   | 是否允许其他插件注册自定义物品来源 |

设为 `true` 时，其他插件可以通过API注册自定义的物品来源解析器。如果您的服务器不需要此功能，可以设为 `false` 以略微提升性能。

---

#### gui.default_sound

| 属性 | 值                        |
| ---- | ------------------------- |
| 类型 | Section                   |
| 说明 | GUI界面的默认点击音效配置 |

**子配置项**：

| 配置项   | 类型   | 默认值            | 说明            |
| -------- | ------ | ----------------- | --------------- |
| `sound`  | String | "ui.button.click" | 音效名称        |
| `volume` | Float  | 1.0               | 音量（0.0-1.0） |
| `pitch`  | Float  | 1.0               | 音调（0.5-2.0） |

**音效名称参考**：
- `ui.button.click` - UI点击音效
- `block.anvil.use` - 铁砧使用音效
- `entity.experience_orb.pickup` - 经验球拾取音效
- `entity.player.levelup` - 玩家升级音效

**示例**：
```yaml
gui:
  default_sound:
    sound: "block.anvil.use"
    volume: 0.8
    pitch: 1.2
```

---

#### action.debug

| 属性   | 值                       |
| ------ | ------------------------ |
| 类型   | Boolean                  |
| 默认值 | false                    |
| 说明   | 是否启用动作系统调试模式 |

启用后，所有动作的执行过程会输出到控制台，用于排查配置问题。

**调试输出示例**：
```
[EmakiCoreLib] Action executed: send_message
[EmakiCoreLib]   Parameters: text=<green>操作成功!</green>
[EmakiCoreLib]   Result: SUCCESS
[EmakiCoreLib]   Duration: 2ms
```

---

#### action.templates

| 属性 | 值           |
| ---- | ------------ |
| 类型 | Section      |
| 说明 | 动作模板定义 |

动作模板允许您定义可复用的动作序列，通过 `use_template` 动作调用。

**模板定义格式**：
```yaml
action:
  templates:
    template_name:
      - 'action_1'
      - 'action_2'
```

**使用示例**：
```yaml
action:
  templates:
    forge_success:
      - 'send_message text="<green>锻造成功!</green>"'
      - 'play_sound sound=minecraft:entity.player.levelup volume=1 pitch=1'
      - 'give_money amount=100'
```

调用模板：
```yaml
action:
  - 'use_template name=forge_success'
```

## 语言文件 (lang/zh_CN.yml)

语言文件定义了插件使用的所有消息文本。您可以根据需要修改这些文本。

### 文件结构

```yaml
# 语言文件版本
version: "1.0"

# 消息定义
messages:
  prefix: "<gray>[<gold>EmakiCoreLib</gold>]</gray>"
  reload_success: "<green>配置重载成功!</green>"
  reload_failed: "<red>配置重载失败: {error}</red>"
  no_permission: "<red>你没有权限执行此操作!</red>"
  player_only: "<red>此命令只能由玩家执行!</red>"
```

### 占位符

消息中可以使用以下占位符：

| 占位符     | 说明     |
| ---------- | -------- |
| `{player}` | 玩家名称 |
| `{error}`  | 错误信息 |
| `{amount}` | 数量     |
| `{item}`   | 物品名称 |

## 配置重载

使用以下命令重载配置：

```
/emakicorelib reload
```

**注意**：部分配置需要重启服务器才能生效。

## 配置最佳实践

### 1. 使用动作模板

将常用的动作序列定义为模板，提高配置可维护性：

```yaml
action:
  templates:
    notify_admin:
      - 'send_message text="<red>[管理员通知] %player_name% 执行了敏感操作</red>"'
    success_feedback:
      - 'play_sound sound=minecraft:entity.experience_orb.pickup volume=0.5 pitch=1.0'
      - 'send_message text="<green>操作成功!</green>"'
```

### 2. 合理设置音效

音效可以提升用户体验，但过多的音效会造成干扰：

```yaml
gui:
  default_sound:
    sound: "ui.button.click"
    volume: 0.5    # 适中的音量
    pitch: 1.0     # 正常音调
```

### 3. 生产环境关闭调试

调试模式会产生大量日志输出，建议在生产环境关闭：

```yaml
action:
  debug: false
```

## 下一步

- [动作系统](EmakiCoreLib-Action-System) - 深入了解动作系统
- [GUI系统](EmakiCoreLib-GUI-System) - 学习界面开发
- [API参考](EmakiCoreLib-API-Reference) - 开发者集成指南
