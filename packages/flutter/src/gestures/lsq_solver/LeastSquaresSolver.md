---
title: LeastSquaresSolver
slug: LeastSquaresSolver-class
---

Uses the least-squares algorithm to fit a polynomial to a set of data.

## 构造函数

### new

```dart
LeastSquaresSolver(List<double> x, List<double> y, List<double> w)
```

Creates a least-squares solver.

## 实例属性

### w
The weight to use for each data point.

### x
The x-coordinates of each data point.

### y
The y-coordinates of each data point.

## 实例方法

### solve

```dart
PolynomialFit? solve(int degree)
```

Fits a polynomial of the given degree to the data points.

When there is not enough data to fit a curve null is returned.

