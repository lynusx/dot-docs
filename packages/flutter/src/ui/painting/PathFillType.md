---
title: PathFillType
slug: PathFillType-enum
---

决定如何计算 [Path]（路径）内部区域的缠绕规则（winding rule）。

此枚举由 [Path.fillType] 属性使用。

## 枚举值

### nonZero

内部区域由带符号边缘穿越次数的非零之和来定义。

对于给定的一个点，如果从该点画一条延伸到无穷远的直线，它顺时针穿越该点周围线条的次数与逆时针穿越的次数不同，则认为该点位于路径内部。

参阅：<https://en.wikipedia.org/wiki/Nonzero-rule>

### evenOdd

内部区域由奇数次边缘穿越来定义。

对于给定的一个点，如果从该点画一条延伸到无穷远的直线穿越了奇数条线，则认为该点位于路径内部。

参阅：<https://en.wikipedia.org/wiki/Even-odd_rule>
