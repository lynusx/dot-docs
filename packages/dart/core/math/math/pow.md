---
title: pow
slug: pow-function
---

```dart
num pow(num x, num exponent)
```

返回 [x] 的 [exponent] 次幂。

如果 [x] 是 [int] 且 [exponent] 是非负 [int]，则结果为 [int]；否则先将两个参数都转换为 double，结果为 [double]。

对于整数，幂运算的结果始终等于 `x` 的 `exponent` 次幂的数学结果，仅受可用内存限制。

对于 double，`pow(x, y)` 按以下方式处理边界情况：

- 如果 `y` 为零（0.0 或 -0.0），结果始终为 1.0。
- 如果 `x` 为 1.0，结果始终为 1.0。
- 除此之外，如果 `x` 或 `y` 为 NaN，则结果为 NaN。
- 如果 `x` 为负数（但不是 -0.0）且 `y` 为有限非整数，结果为 NaN。
- 如果 `x` 为 Infinity 且 `y` 为负数，结果为 0.0。
- 如果 `x` 为 Infinity 且 `y` 为正数，结果为 Infinity。
- 如果 `x` 为 0.0 且 `y` 为负数，结果为 Infinity。
- 如果 `x` 为 0.0 且 `y` 为正数，结果为 0.0。
- 如果 `x` 为 -Infinity 或 -0.0 且 `y` 为奇数整数，结果为 `-pow(-x ,y)`。
- 如果 `x` 为 -Infinity 或 -0.0 且 `y` 不是奇数整数，结果与 `pow(-x , y)` 相同。
- 如果 `y` 为 Infinity 且 `x` 的绝对值小于 1，结果为 0.0。
- 如果 `y` 为 Infinity 且 `x` 为 -1，结果为 1.0。
- 如果 `y` 为 Infinity 且 `x` 的绝对值大于 1，结果为 Infinity。
- 如果 `y` 为 -Infinity，结果为 `1/pow(x, Infinity)`。

这与 IEEE 标准 754-2008 中定义的 `pow` 函数一致。

请注意，结果可能会发生溢出。如果整数以 64 位数字表示，整数结果可能会被截断，而 double 结果可能会溢出为正或负的 [double.infinity]。
