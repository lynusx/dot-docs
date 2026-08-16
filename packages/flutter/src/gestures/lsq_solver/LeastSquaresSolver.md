---
title: LeastSquaresSolver
slug: LeastSquaresSolver-class
---

使用最小二乘算法为一组数据拟合多项式。

## 构造函数

### new

```dart
LeastSquaresSolver(List<double> x, List<double> y, List<double> w)
```

创建一个最小二乘求解器。

## 实例属性

### w

每个数据点使用的权重。

### x

每个数据点的 x 坐标。

### y

每个数据点的 y 坐标。

## 实例方法

### solve

```dart
PolynomialFit? solve(int degree)
```

为数据点拟合一个给定次数的多项式。

当数据不足以拟合出曲线时，返回 null。
