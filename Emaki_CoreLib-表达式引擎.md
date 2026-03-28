# Emaki CoreLib - 表达式引擎

## 概述

表达式引擎（ExpressionEngine）提供了强大的数学表达式计算能力，支持变量替换、自定义函数和多种随机分布。该模块为插件提供灵活的数值计算和配置能力，让服主能够通过配置文件实现复杂的数值逻辑。

***

## 快速上手

### 基础表达式

在配置中使用数学表达式：

```yaml
damage: "{base_damage} * (1 + {level} / 100)"
```

### 随机值配置

使用随机分布生成动态数值：

```yaml
damage:
  type: "uniform"
  min: 10
  max: 20
```

***

## 支持的运算符

| 运算符 | 说明   | 示例     | 结果 |
| ------ | ------ | -------- | ---- |
| `+`    | 加法   | `2 + 3`  | 5    |
| `-`    | 减法   | `5 - 2`  | 3    |
| `*`    | 乘法   | `3 * 4`  | 12   |
| `/`    | 除法   | `10 / 2` | 5    |
| `%`    | 取模   | `10 % 3` | 1    |
| `^`    | 幂运算 | `2 ^ 3`  | 8    |

***

## 内置函数

### 数学函数

| 函数        | 说明     | 示例         | 结果 |
| ----------- | -------- | ------------ | ---- |
| `ceil(x)`   | 向上取整 | `ceil(3.2)`  | 4    |
| `floor(x)`  | 向下取整 | `floor(3.8)` | 3    |
| `round(x)`  | 四舍五入 | `round(3.5)` | 4    |
| `abs(x)`    | 绝对值   | `abs(-5)`    | 5    |
| `sqrt(x)`   | 平方根   | `sqrt(16)`   | 4    |
| `pow(a, b)` | 幂运算   | `pow(2, 3)`  | 8    |

### 比较函数

| 函数        | 说明   | 示例        | 结果 |
| ----------- | ------ | ----------- | ---- |
| `min(a, b)` | 最小值 | `min(3, 5)` | 3    |
| `max(a, b)` | 最大值 | `max(3, 5)` | 5    |

### 对数函数

| 函数       | 说明           | 示例         | 结果 |
| ---------- | -------------- | ------------ | ---- |
| `log10(x)` | 以10为底的对数 | `log10(100)` | 2    |

### 三角函数

| 函数     | 说明 | 示例     | 结果 |
| -------- | ---- | -------- | ---- |
| `sin(x)` | 正弦 | `sin(0)` | 0    |
| `cos(x)` | 余弦 | `cos(0)` | 1    |
| `tan(x)` | 正切 | `tan(0)` | 0    |

***

## 变量系统

### 变量格式

变量使用花括号包裹：`{variable_name}`

### 配置示例

```yaml
damage_formula: "{base_damage} * (1 + {player_level} / 100) * {multiplier}"
```

### 变量替换规则

| 规则       | 说明                     |
| ---------- | ------------------------ |
| 区分大小写 | `{Level}` ≠ `{level}`    |
| 未定义变量 | 替换为 0                 |
| 支持嵌套   | 可在表达式中使用多个变量 |

***

## 随机分布系统

### 1. 常量类型 (constant)

固定值，不产生随机性。

```yaml
value:
  type: "constant"
  value: 100

# 简写形式
value: 100
```

### 2. 均匀分布 (uniform)

在指定范围内均匀随机取值。

```yaml
value:
  type: "uniform"
  min: 10
  max: 20

# 简写形式
value: "10 ~ 20"
```

| 参数  | 类型   | 必填 | 说明             |
| ----- | ------ | ---- | ---------------- |
| `min` | Double | 是   | 最小值（包含）   |
| `max` | Double | 是   | 最大值（不包含） |

### 3. 高斯分布 (gaussian)

正态分布，以均值为中心产生随机值。

```yaml
value:
  type: "gaussian"
  mean: 100
  std_dev: 15
  min: 50
  max: 150
  max_attempts: 128
```

| 参数           | 类型    | 必填 | 默认值      | 说明                     |
| -------------- | ------- | ---- | ----------- | ------------------------ |
| `mean`         | Double  | 否   | (min+max)/2 | 均值                     |
| `std_dev`      | Double  | 否   | (max-min)/6 | 标准差                   |
| `min`          | Double  | 否   | null        | 最小值限制               |
| `max`          | Double  | 否   | null        | 最大值限制               |
| `max_attempts` | Integer | 否   | 128         | 超出范围时的最大重试次数 |

**分布特性：**
- 约 68% 的值在 [mean - std_dev, mean + std_dev] 范围内
- 约 95% 的值在 [mean - 2*std_dev, mean + 2*std_dev] 范围内

### 4. 偏态正态分布 (skew_normal)

支持偏斜的正态分布，可以产生不对称的分布曲线。

```yaml
value:
  type: "skew_normal"
  mean: 100
  std_dev: 15
  skewness: 0.5
  min: 50
  max: 150
```

| 参数       | 类型   | 必填 | 说明                    |
| ---------- | ------ | ---- | ----------------------- |
| `mean`     | Double | 否   | 均值                    |
| `std_dev`  | Double | 否   | 标准差                  |
| `skewness` | Double | 是   | 偏度（-0.995 到 0.995） |
| `min`      | Double | 否   | 最小值限制              |
| `max`      | Double | 否   | 最大值限制              |

**偏度说明：**
- `skewness > 0`：右偏（正偏），分布向右延伸
- `skewness < 0`：左偏（负偏），分布向左延伸
- `skewness = 0`：对称分布，等同于普通高斯分布

### 5. 三角分布 (triangle)

以 mode 为中心，deviation 为半宽的三角分布。

```yaml
value:
  type: "triangle"
  mode: 100
  deviation: 20
```

| 参数        | 类型   | 必填 | 说明     |
| ----------- | ------ | ---- | -------- |
| `mode`      | Double | 是   | 中心值   |
| `deviation` | Double | 是   | 偏差范围 |

**分布范围：** [mode - deviation, mode + deviation]

**特性：** mode 处概率最高，向两侧线性递减

### 6. 表达式类型 (expression)

直接计算数学表达式。

```yaml
value:
  type: "expression"
  expression: "{base} * 1.5 + 10"
```

| 参数         | 类型   | 必填 | 说明       |
| ------------ | ------ | ---- | ---------- |
| `expression` | String | 是   | 数学表达式 |

***

## 嵌套配置

随机配置支持嵌套，实现复杂的随机逻辑：

```yaml
complex_value:
  type: "uniform"
  min:
    type: "gaussian"
    mean: 10
    std_dev: 2
  max:
    type: "constant"
    value: 50
```

上述配置会先随机生成 min 值，再在 [min, 50] 范围内均匀随机。

***

## 完整配置示例

### 武器伤害配置

```yaml
weapon:
  base_damage:
    type: "constant"
    value: 50
  
  random_bonus:
    type: "uniform"
    min: 5
    max: 15
  
  critical_multiplier:
    type: "gaussian"
    mean: 1.5
    std_dev: 0.2
    min: 1.0
    max: 2.5
  
  quality_factor:
    type: "skew_normal"
    mean: 1.0
    std_dev: 0.15
    skewness: 0.3
    min: 0.8
    max: 1.5
```

### 装备属性生成

```yaml
equipment_attributes:
  strength:
    type: "gaussian"
    mean: 50
    std_dev: 10
    min: 20
    max: 80
  
  agility:
    type: "skew_normal"
    mean: 40
    std_dev: 8
    skewness: -0.3
    min: 15
    max: 60
  
  luck:
    type: "uniform"
    min: 1
    max: 100
```

### 等级缩放公式

```yaml
level_scaling:
  damage_formula: "{base_damage} * (1 + 0.1 * {level}) * pow(1.05, {level})"
  
  health_formula: "{base_health} * (1 + {level} * 0.05)"
  
  exp_formula: "{base_exp} * pow(1.2, {level})"
```

### 锻造品质配置

```yaml
forge_quality:
  common:
    weight: 50
    multiplier:
      type: "uniform"
      min: 0.8
      max: 1.0
  
  uncommon:
    weight: 30
    multiplier:
      type: "gaussian"
      mean: 1.1
      std_dev: 0.05
      min: 1.0
      max: 1.2
  
  rare:
    weight: 15
    multiplier:
      type: "gaussian"
      mean: 1.3
      std_dev: 0.1
      min: 1.2
      max: 1.5
  
  legendary:
    weight: 5
    multiplier:
      type: "skew_normal"
      mean: 1.8
      std_dev: 0.2
      skewness: 0.5
      min: 1.5
      max: 2.5
```

### 技能伤害配置

```yaml
skills:
  fireball:
    base_damage: 100
    damage_formula: "{base} * (1 + {intelligence} / 100) * {quality}"
    quality:
      type: "gaussian"
      mean: 1.0
      std_dev: 0.15
      min: 0.7
      max: 1.5
  
  lightning_strike:
    base_damage: 150
    damage_formula: "{base} * pow(1.1, {level}) * {multiplier}"
    multiplier:
      type: "skew_normal"
      mean: 1.2
      std_dev: 0.2
      skewness: -0.3
      min: 0.8
      max: 2.0
```

### 掉落物配置

```yaml
drops:
  gold:
    type: "uniform"
    min: 10
    max: 50
  
  experience:
    type: "gaussian"
    mean: 100
    std_dev: 20
    min: 50
    max: 200
  
  rare_item_chance:
    type: "triangle"
    mode: 0.05
    deviation: 0.03
```

***

## 故障排查

### 表达式计算返回0

**可能原因：**
1. 表达式语法错误
2. 变量未定义
3. 除以零

**解决方案：**
1. 检查表达式语法是否正确
2. 确认所有变量都已传入
3. 避免除以零的情况

### 随机值超出预期范围

**可能原因：**
1. 高斯分布未设置min/max
2. 嵌套配置逻辑错误

**解决方案：**
1. 为高斯分布设置min和max参数
2. 检查嵌套配置的逻辑

### 偏态分布效果不明显

**可能原因：**
1. skewness值过小
2. 标准差设置不当

**解决方案：**
1. 增大skewness的绝对值
2. 调整std_dev参数

***

## 相关链接

- [条件评估器](Emaki_CoreLib-条件评估器)
- [动作系统](Emaki_CoreLib-动作系统)
- [API接口文档](Emaki_CoreLib-API接口文档)
