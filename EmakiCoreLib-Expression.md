# EmakiCoreLib 表达式引擎

表达式引擎是 CoreLib 提供的数值计算基础设施，被锻造品质倍率、强化成功率、材料消耗等场景广泛使用。

> **源码位置**：[ExpressionEngine.java](file:///f:\Bliss Tapestry\Bliss Tapestry\Project\EmakiCoreLib\src\main\java\emaki\jiuwu\craft\corelib\expression\ExpressionEngine.java)

---

## 目录

- [基础求值](#基础求值)
- [变量替换](#变量替换)
- [随机配置求值](#随机配置求值)
- [分布类型](#分布类型)
- [内置函数](#内置函数)
- [安全限制](#安全限制)

---

## 基础求值

`ExpressionEngine.evaluate()` 接受字符串表达式，返回 `double` 结果。底层使用 **exp4j** 库进行数学表达式解析。

```java
double result = ExpressionEngine.evaluate("3 + 4 * 2");
// result = 11.0
```

### 支持的运算符

| 运算符 | 说明   | 示例          |
| ------ | ------ | ------------- |
| `+`    | 加法   | `3 + 4`       |
| `-`    | 减法   | `10 - 3`      |
| `*`    | 乘法   | `4 * 5`       |
| `/`    | 除法   | `10 / 3`      |
| `%`    | 取模   | `10 % 3`      |
| `^`    | 幂运算 | `2 ^ 8`       |
| `()`   | 分组   | `(2 + 3) * 4` |

## 变量替换

表达式中的 `{变量名}` 占位符会被替换为实际值：

```yaml
cost_formula: "{base_cost} * {star}"
```

替换规则：
- 使用正则 `\{(\w+)\}` 匹配所有 `{...}` 占位符
- 从传入的 `Map<String, ?> variables` 中查找对应值
- 找到则替换，找不到保留原文本
- 值会通过 `Texts.toStringSafe()` 转为字符串

```java
Map<String, Object> vars = Map.of("base_cost", 320, "star", 5);
String expr = ExpressionEngine.replaceVariables("{base_cost} * {star}");
// expr = "320 * 5"
double result = ExpressionEngine.evaluate(expr);
// result = 1600.0
```

## 随机配置求值

`evaluateRandomConfig()` 是表达式引擎最核心的高层 API。它接受一个 YAML 配置对象（可以是数字、字符串或 Map），根据配置结构决定如何生成随机值。

### 输入类型判定

| 输入类型 | 处理方式                                                                          |
| -------- | --------------------------------------------------------------------------------- |
| `null`   | 返回 `0.0`                                                                        |
| `Number` | 直接返回其 `doubleValue()`                                                        |
| `String` | 尝试解析：范围格式 `min~max` → 均匀分布；纯数字 → 直接返回；其他 → 作为表达式求值 |
| `Map`    | 根据 `type` 字段选择分布类型                                                      |

### 分布类型

#### constant / const / fixed — 固定值

```yaml
type: constant
value: 100
```

始终返回 `value` 的值。

#### uniform — 均匀分布

在 `[min, max]` 区间内均匀随机取值。

```yaml
type: uniform
min: 50
max: 150
```

#### gaussian / normal — 正态分布（高斯）

以 `mean` 为中心、`std_dev` 为标准差的正态分布，结果裁剪到 `[min, max]` 范围内。

```yaml
type: gaussian
mean: 100          # 均值（默认 = (min+max)/2）
std_dev: 15        # 标准差（默认 = (max-min)/6）
min: 0             # 下界
max: 200           # 上界
max_attempts: 128  # 最大重试次数（超出范围时重新采样）
```

> 若未指定 `mean`，默认取 `(min + max) / 2`
> 若未指定 `std_dev`，默认取 `abs(max - min) / 6`（即约 99.7% 的值落在范围内）

#### skew_normal — 偏态正态分布

在正态分布基础上引入偏度参数 `skewness`，使分布向一侧倾斜。

```yaml
type: skew_normal
mean: 100
std_dev: 20
skewness: -1.0     # 负值=左偏（尾部在右），正值=右偏（尾部在左）
min: 0
max: 200
max_attempts: 128
```

#### triangle — 三角形分布

以 `mode` 为峰值、`deviation` 为半宽度的三角形概率密度分布。

```yaml
type: triangle
mode: 100          # 峰值位置（最可能出现的位置）
deviation: 30      # 半宽度（分布范围约为 mode ± deviation）
```

#### expression — 表达式求值

将 `expression` 字段作为数学表达式直接求值。

```yaml
type: expression
expression: "{base} * {multiplier} ^ {level}"
```

### 简写形式

当输入为 Map 但未指定 `type` 时，系统按以下优先级推断：

1. 存在 `value` 字段 → 按 value 求值
2. 同时存在 `min` 和 `max` → 均匀分布
3. 存在 `expression` → 表达式求值
4. 其他情况 → 尝试整体转为数字

### 范围字符串快捷写法

当输入为 String 且包含 `~` 时，自动识别为均匀分布范围：

```yaml
damage: "10 ~ 25"    # 等价于 uniform(min=10, max=25)
```

## 内置函数

表达式引擎注册了以下自定义函数（不区分大小写）：

| 函数       | 参数数 | 说明             | 示例                  |
| ---------- | ------ | ---------------- | --------------------- |
| `ceil(x)`  | 1      | 向上取整         | `ceil(3.7)` → `4.0`   |
| `floor(x)` | 1      | 向下取整         | `floor(3.7)` → `3.0`  |
| `round(x)` | 1      | 四舍五入         | `round(3.7)` → `4.0`  |
| `log10(x)` | 1      | 以 10 为底的对数 | `log10(100)` → `2.0`  |
| `min(a,b)` | 2      | 取较小值         | `min(3, 7)` → `3.0`   |
| `max(a,b)` | 2      | 取较大值         | `max(3, 7)` → `7.0`   |
| `pow(a,b)` | 2      | 幂运算           | `pow(2, 8)` → `256.0` |

## 安全限制

| 限制项              | 约束                 |
| ------------------- | -------------------- |
| 表达式最大长度      | 256 字符             |
| 最大嵌套深度        | 10 层                |
| 危险字符检测        | 禁止 `` ` `` `$` `\` |
| NaN / Infinity 处理 | 返回 `0.0`           |
| 解析异常处理        | 返回 `0.0`           |

危险字符正则：[`$\\]

如果表达式中包含上述字符，整个求值结果为 `0.0`，不会抛出异常。

## 实际使用示例

### 锻造品质倍率计算

```yaml
quality:
  multiplier:
    type: gaussian
    mean: 1.05
    std_dev: 0.06
    min: 0.95
    max: 1.20
```

### 强化费用公式

```yaml
economy:
  cost_formula: "{base_cost} * {star}"
```

其中 `{base_cost}` 和 `{star}` 在运行时由上下文注入。

### 材料数量波动

```yaml
materials:
  - item: "iron_ingot"
    amount: "3 ~ 5"
```

每次锻造需要 3 到 5 个铁锭之间的随机数量。

## 配合阅读

- [动作系统](./EmakiCoreLib-Action-System.md) — 动作中的条件表达式和行内变量
- [品质系统](./EmakiForge-Quality-System.md) — 品质倍率的随机分布配置
- [强化系统](./EmakiStrengthen-Strengthening-System.md) — 成功率公式的表达式用法
