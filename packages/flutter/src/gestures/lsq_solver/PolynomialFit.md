---
title: PolynomialFit
slug: PolynomialFit-class
---

拟合到某个数据集的 n 次多项式。

## 构造函数

### new

```dart
PolynomialFit(int degree)
```

创建一个给定次数的多项式拟合。

n 次拟合共有 n + 1 个系数。

## 实例属性

### coefficients

该拟合的多项式系数。

对于每个 `i`，元素 `coefficients[i]` 是变量的第 `i` 次幂的系数。

### confidence

表示拟合质量的指标。

数值越大表示质量越高。取值范围为 0.0 到 1.0。

置信度（confidence）定义为拟合多项式的方差所捕获的数据集方差占比。在统计学教材中，这通常称为"R 方"（r-squared）。
