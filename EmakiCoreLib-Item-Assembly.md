# CoreLib Item Assembly

物品装配系统（Item Assembly）负责把基础物品、属性贡献、名称修改和 Lore 修改合并成最终成品。对服主、策划和其他插件作者来说，最重要的是理解三件事：

- 物品从哪个 `baseSource` 起步
- 不同命名空间层按什么顺序叠加
- `name_modifications` 和 `lore_actions` 到底支持哪些操作

***

## 快速跳转

- [EmakiCoreLib Item Sources](./EmakiCoreLib-Item-Sources.md)
- [EmakiForge Materials and Blueprints](./EmakiForge-Materials-and-Blueprints.md)
- [EmakiCoreLib API](./EmakiCoreLib-API.md)

***

## 你真正需要关心的输入

一次装配通常包含以下输入：

| 输入项             | 作用                                        | 常见来源                           |
| ------------------ | ------------------------------------------- | ---------------------------------- |
| `baseSource`       | 决定最终物品的基础材质、基础名称和基础 Meta | 目标物品、配方结果、基础模板       |
| `amount`           | 结果数量                                    | 配方或调用方                       |
| `existingItem`     | 重建已有物品时使用                          | 刷新、重算、回写场景               |
| `layerSnapshots`   | 各模块产出的层数据                          | 属性、锻造、强化、附魔、自定义模块 |
| `feedbackPlayerId` | 用于反馈编译问题或提示                      | GUI、命令或后台刷新                |

如果你只是写配置，可以把它理解为：

1. 先选一个基础物品。
2. 再让不同模块分别贡献属性和展示。
3. 最后按顺序拼成一件真正发给玩家的物品。

***

## 命名空间层怎么叠加

每个模块都可以产出一个自己的层，例如：

- `attribute`
- `forge`
- `strengthen`
- `enchant`
- `custom`

这些层会按 `order` 从小到大依次应用。顺序直接影响最终展示效果：

- 更早的层先提供基础属性与基础展示
- 更后的层可以继续追加、插入或覆盖
- 名称和 Lore 的最终表现，取决于所有层的叠加顺序

一个常见顺序如下：

| 命名空间     | 推荐顺序 | 用途             |
| ------------ | -------- | ---------------- |
| `base`       | `0`      | 基础物品         |
| `attribute`  | `10`     | 属性基础值       |
| `forge`      | `20`     | 锻造结果与品质   |
| `strengthen` | `30`     | 强化星级与里程碑 |
| `enchant`    | `40`     | 附魔或额外后处理 |

如果两个层都改名字或 Lore，不是谁“覆盖全部”，而是按顺序继续往下做操作。

***

## Presentation 条目怎么理解

装配里的展示修改最终都会落到 `presentation` 条目。实际配置里最常见的两个入口是：

- `name_modifications`
- `lore_actions`

你可以把它们理解为：

- `name_modifications`：改物品名
- `lore_actions`：改 Lore 列表

下面的内容是给使用者最重要的部分，也是这页补全后的完整参考。

***

## 名称与 Lore 操作

### Name 操作

`name_modifications` 支持以下动作：

| 写法             | 需要的字段                      | 效果                       |
| ---------------- | ------------------------------- | -------------------------- |
| `append_suffix`  | `value`                         | 在当前名称末尾追加文本     |
| `prepend_prefix` | `value`                         | 在当前名称开头插入文本     |
| `replace`        | `value`                         | 直接替换整条名称           |
| `regex_replace`  | `regex_pattern` + `replacement` | 用正则替换名称中的部分文本 |

这里只接受规范操作名和规范字段，不再支持旧别名。

示例：

```yaml
name_modifications:
  - action: "prepend_prefix"
    value: "<gold>[无瑕]</gold> "
  - action: "append_suffix"
    value: " <gray>[锻造]</gray>"
```

正则替换示例：

```yaml
name_modifications:
  - action: "regex_replace"
    regex_pattern: "\\[旧前缀\\]"
    replacement: "<red>[新前缀]</red>"
```

### Lore 操作

`lore_actions` 分成两类：

- 固定位置操作
- 搜索插入操作

#### 1. 固定位置操作

| 写法            | 需要的字段                         | 行为                                                |
| --------------- | ---------------------------------- | --------------------------------------------------- |
| `append`        | `content_lines`                    | 在 Lore 末尾追加                                    |
| `prepend`       | `content_lines`                    | 在 Lore 开头插入                                    |
| `insert_below`  | `target_pattern` + `content_lines` | 在首个包含目标文本的行后面插入；没找到则追加到末尾  |
| `insert_above`  | `target_pattern` + `content_lines` | 在首个包含目标文本的行前面插入；没找到则追加到末尾  |
| `replace_line`  | `target_pattern` + `content_lines` | 替换首个命中的 Lore 行；只取 `content_lines` 第一行 |
| `delete_line`   | `target_pattern`                   | 删除所有包含目标文本的 Lore 行                      |
| `regex_replace` | `regex_pattern` + `replacement`    | 对所有 Lore 行做正则替换                            |

这里同样只接受规范操作名和规范字段。

示例：

```yaml
lore_actions:
  - action: "append"
    content_lines:
      - "<gray>由锻造获得</gray>"
  - action: "insert_below"
    target_pattern: "锻造属性:"
    content_lines:
      - "<red>火焰伤害: +10</red>"
  - action: "delete_line"
    target_pattern: "旧说明"
```

#### 2. 搜索插入操作

当你需要更精确地控制“插到哪一行附近”时，用这组动作：

| 写法                        | 匹配方式     | 插入位置         |
| --------------------------- | ------------ | ---------------- |
| `search_insert_below`       | 包含匹配     | 在命中行下方插入 |
| `search_insert_above`       | 包含匹配     | 在命中行上方插入 |
| `exact_search_insert_below` | 完全相等匹配 | 在命中行下方插入 |
| `exact_search_insert_above` | 完全相等匹配 | 在命中行上方插入 |
| `regex_search_insert_below` | 正则匹配     | 在命中行下方插入 |
| `regex_search_insert_above` | 正则匹配     | 在命中行上方插入 |

这组动作还支持指定“第几个命中”：

- `search_insert_below[1]`：第一个命中
- `search_insert_below[2]`：第二个命中
- `regex_search_insert_above[3]`：第三个命中

相关字段如下：

| 字段                  | 默认值  | 说明                         |
| --------------------- | ------- | ---------------------------- |
| `search_pattern`      | 无      | 要查找的目标文本或正则       |
| `content_lines`       | 无      | 要插入的内容行列表           |
| `case_insensitive`    | `false` | 是否忽略大小写               |
| `style_inheritance`   | `true`  | 插入内容是否继承锚点行的样式 |
| `on_not_found_policy` | `skip`  | 未找到目标时的处理策略       |

`on_not_found_policy` 支持三种策略：

| 值              | 行为                 |
| --------------- | -------------------- |
| `skip`          | 不插入，也不报错     |
| `error`         | 记为一次配置错误反馈 |
| `append_to_end` | 直接追加到 Lore 末尾 |

示例：

```yaml
lore_actions:
  - action: "exact_search_insert_below"
    search_pattern: "<gray>基础属性</gray>"
    content_lines:
      - "<white>攻击力: +12</white>"
    on_not_found_policy: "append_to_end"
```

正则与第 n 个命中示例：

```yaml
lore_actions:
  - action: "regex_search_insert_above[2]"
    search_pattern: ".*属性.*"
    case_insensitive: true
    content_lines:
      - "<gold>稀有词条</gold>"
```

#### 3. 按 Lore 行号插入

如果你不想依赖搜索锚点，也可以直接按行号插入：

| 写法                  | 计数方向   | 插入位置 |
| --------------------- | ---------- | -------- |
| `top_line_insert[N]`    | 从上往下   | 插到第 `N` 行前面 |
| `bottom_line_insert[N]` | 从下往上   | 插到倒数第 `N` 行前面 |

- `top_line_insert[1]`：等价于插到最前面
- `top_line_insert[999]`：超出长度时会追加到末尾
- `bottom_line_insert[1]`：插到最后一行前面
- `bottom_line_insert[999]`：超出长度时会插到最前面

示例：

```yaml
lore_actions:
  - action: "top_line_insert[2]"
    content_lines:
      - "<yellow>这行会插到第二行前面</yellow>"
  - action: "bottom_line_insert[1]"
    content_lines:
      - "<gray>这行会插到最后一行前面</gray>"
```

### 占位符与属性行

Lore 内容里支持写 `{stat_id}` 占位符。装配时会按聚合后的最终属性值替换：

```yaml
lore_actions:
  - action: "append"
    content_lines:
      - "<red>火焰伤害: +{fire_damage}</red>"
      - "<yellow>暴击率: +{critical_chance}</yellow>"
```

这适合：

- 材料贡献属性后同步显示
- 品质倍率结算后再回填最终数值
- 多个层共同影响同一属性时，展示最终合计值

***

## 常见配置组合

### 品质前缀 + 材料后缀

```yaml
name_modifications:
  - action: "prepend_prefix"
    value: "<gold>[无瑕]</gold> "
  - action: "append_suffix"
    value: " <red>[烈焰]</red>"
```

### 在“锻造属性”下面插入多条属性

```yaml
lore_actions:
  - action: "search_insert_below"
    search_pattern: "锻造属性:"
    content_lines:
      - "<red>火焰伤害: +{fire_damage}</red>"
      - "<yellow>暴击率: +{critical_chance}%</yellow>"
```

### 替换旧说明并清理旧行

```yaml
lore_actions:
  - action: "replace_line"
    target_pattern: "旧品质说明"
    content_lines:
      - "<gold>新的品质说明</gold>"
  - action: "delete_line"
    target_pattern: "过时说明"
```

***

## 使用建议

- 需要简单前后缀时，优先用 `prepend_prefix` 和 `append_suffix`。
- 需要把内容插到固定说明块附近时，优先用搜索插入组。
- 需要兼容多种 Lore 样式时，用 `exact_search_*` 或 `regex_search_*`，不要依赖脆弱的固定行号。
- 会被多个模块共同改写的名称，尽量约定顺序，不要在后层直接整条 `replace`。
- 玩家看得见的页面尽量只保留配置语义；实现细节请放到 [EmakiCoreLib API](./EmakiCoreLib-API.md)。

***

## 相关页面

- [EmakiCoreLib Action System](./EmakiCoreLib-Action-System.md)
- [EmakiForge Workflow](./EmakiForge-Workflow.md)
- [EmakiCoreLib API](./EmakiCoreLib-API.md)
