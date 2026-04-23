# CoreLib 物品源系统

本页只按当前 `EmakiCoreLib 3.2.0` 的源码说明 **Item Source** 的现行口径，不再保留旧版冒号前缀、旧管理器 API 或历史兼容说法。

## 当前设计的核心结论

1. CoreLib 当前统一用 `ItemSource` 表示“某个来源的某个物品”。
2. 运行时主要依赖两部分：
   - `ItemSourceUtil` / `ItemSourceRegistry` 负责解析 shorthand
   - `ItemSourceService` / `ItemSourceResolver` 负责识别现有物品与创建物品
3. 当前原版物品 **不再接受** `minecraft:diamond_sword` 这种冒号写法作为 item source shorthand。
4. 当前更推荐的写法是连字符 shorthand，或对原版直接写裸 ID。

## 当前支持的 shorthand 前缀

| 来源 | 当前 shorthand |
| ---- | ---- |
| 原版 | `minecraft-`、`mc-`、`v-`、或裸 ID |
| MMOItems | `mmoitems-`、`mi-` |
| ItemsAdder | `itemsadder-`、`ia-` |
| NeigeItems | `neigeitems-`、`ni-` |
| Nexo | `nexo-`、`no-` |
| CraftEngine | `craftengine-`、`ce-` |

## 当前推荐写法

### 原版物品

```yaml
diamond_sword
minecraft-diamond_sword
mc-diamond_sword
v-diamond_sword
```

### 第三方物品

```yaml
mi-weapon_flame_sword
mmoitems-weapon_flame_sword
ia-custom_magic_wand
itemsadder-custom_magic_wand
ni-rare_gem
neigeitems-rare_gem
no-epic_bow
nexo-epic_bow
ce-forge_ingot
craftengine-forge_ingot
```

## 当前不再推荐的旧写法

以下写法不应再作为当前 Wiki 示例：

```yaml
minecraft:diamond_sword
mi:weapon_flame_sword
ia:custom_magic_wand
nexo:epic_bow
ni:rare_gem
craftengine:forge_ingot
```

尤其是原版物品，当前 `normalizeVanillaIdentifier(...)` 会直接拒绝任何包含 `:` 的 vanilla 标识。

## 配置里怎么写

### 直接写 shorthand 字符串

```yaml
item_source: "diamond_sword"

match:
  item_sources:
    - "mi-weapon_flame_sword"
    - "ia-custom_magic_wand"
```

### 写结构化对象

当前 `ItemSourceUtil.parse(...)` 也支持结构化对象：

```yaml
item_source:
  type: "mi"
  identifier: "weapon_flame_sword"
```

或：

```yaml
item_source:
  type: "minecraft"
  identifier: "diamond_sword"
```

### 嵌套 `item` / `source`

如果某个配置块本身是对象，也可以把 source 写在 `item` 或 `source` 字段里：

```yaml
result:
  output_item: "diamond_sword"

materials:
  - item: "blaze_rod"
    amount: 3
```

## 当前解析规则

### 原版物品

当前原版标识会经过以下归一化：

1. 去空白
2. 转小写
3. 把空格替换为 `_`
4. 去掉 `minecraft-` / `mc-` / `v-`
5. 若仍包含 `:`，直接判为无效

因此下面这些是有效输入：

```yaml
diamond
diamond_sword
minecraft-diamond_sword
mc-diamond_sword
```

而下面这些不应继续写进配置或 Wiki：

```yaml
minecraft:diamond
minecraft:diamond_sword
```

### 第三方物品

第三方来源当前通过 `ItemSourceRegistry` 的内置前缀解析器识别。只要前缀合法，CoreLib 会把后半段按自定义 identifier 归一化处理。

## 当前 API 主路径

### 1. 从 shorthand 解析 `ItemSource`

```java
ItemSource source = ItemSourceUtil.parse("diamond_sword");
ItemSource mmo = ItemSourceUtil.parse("mi-weapon_flame_sword");
```

### 2. 通过 `ItemSourceService` 创建物品

```java
ItemSource source = ItemSourceUtil.parse("diamond_sword");
ItemStack item = coreLib.itemSourceService().createItem(source, 1);
```

### 3. 识别现有物品来源

```java
ItemSource identified = coreLib.itemSourceService().identifyItem(itemStack);
String shorthand = ItemSourceUtil.toShorthand(identified);
```

### 4. 判断来源是否可用

```java
ItemSource source = ItemSourceUtil.parse("ce-forge_ingot");
boolean available = coreLib.itemSourceService().isAvailable(source);
```

### 5. 获取来源显示名

```java
ItemSource source = ItemSourceUtil.parse("diamond_sword");
String display = coreLib.itemSourceService().displayName(source);
```

## 当前扩展方式

### 注册 shorthand 解析器

如果你只是想让 CoreLib 额外识别一种 shorthand，可以注册自定义 parser：

```java
ItemSourceUtil.registerParser(shorthand -> {
    if (shorthand == null || !shorthand.startsWith("myplugin-")) {
        return null;
    }
    return new ItemSource(ItemSourceType.NEXO, shorthand.substring("myplugin-".length()));
});
```

### 注册 `ItemSourceResolver`

如果你要让 CoreLib 真正识别或创建一种来源物品，应注册 `ItemSourceResolver`：

```java
public final class MyResolver implements ItemSourceResolver {

    @Override
    public String id() {
        return "my_resolver";
    }

    @Override
    public int priority() {
        return 100;
    }

    @Override
    public boolean supports(ItemSource source) {
        return source != null && source.getType() == ItemSourceType.NEXO;
    }

    @Override
    public ItemSource identify(ItemStack itemStack) {
        return null;
    }

    @Override
    public ItemStack create(ItemSource source, int amount) {
        return null;
    }
}

coreLib.itemSourceService().registerResolver(new MyResolver());
```

## 当前使用建议

1. 原版物品优先写裸 ID，例如 `diamond_sword`、`blaze_rod`、`nether_star`。
2. 只有在需要强调来源时，再写 `minecraft-diamond_sword` 这种完整 shorthand。
3. 不要继续把冒号格式写进物品源示例、过滤器示例或动作参数示例。
4. 如果某个页面里的字段其实是世界键、声音键、命名空间资源键，不要把它和 item source 混为一谈。

## 相关页面

- [EmakiCoreLib](./EmakiCoreLib.md)
- [EmakiCoreLib-Installation](./EmakiCoreLib-Installation.md)
- [EmakiCoreLib-Action-System](./EmakiCoreLib-Action-System.md)
