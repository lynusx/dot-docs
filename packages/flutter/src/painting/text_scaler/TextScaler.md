---
title: TextScaler
slug: TextScaler-class
---

用于描述如何缩放文本内容以提升可读性的类。

[scale] 函数根据应用开发者指定的原始未缩放字体大小，计算出缩放后的字体大小。

[==] 运算符定义了两个 [TextScaler] 之间的相等性，框架使用它来判断当文本组件的 [TextScaler] 发生变化时是否应该重建该组件。如果适用，可考虑重写 [==] 运算符以避免不必要的重建。

## 构造函数

### new

```dart
const TextScaler()
```

创建一个 TextScaler。

### linear

```dart
const TextScaler.linear(double textScaleFactor)
```

创建一个成比例的 [TextScaler]，通过将传入的字体大小乘以给定的 `textScaleFactor` 来进行缩放。

## 静态属性

### noScaling

一个不缩放输入字体大小的 [TextScaler]。

这等价于 `TextScaler.linear(1.0)`，其 [TextScaler.scale] 实现始终原样返回输入的字体大小。

## 实例属性

### textScaleFactor

无 setter
每个逻辑像素对应的估计字体像素数。此属性仅出于向后兼容的目的而存在，将在 Flutter 未来版本中移除。

此属性的值仅为估计值，可能无法反映此 [TextScaler] 所代表的确切文本缩放策略，尤其是在此 [TextScaler] 不是线性的情况下。建议改用 [TextScaler.scale]。

## 实例方法

### clamp

```dart
TextScaler clamp({
  double minScaleFactor = 0,
  double maxScaleFactor = double.infinity,
})
```

返回一个新的 [TextScaler]，将缩放后的字体大小限制在 `[minScaleFactor * fontSize, maxScaleFactor * fontSize]` 范围内。

### scale

```dart
double scale(double fontSize)
```

根据给定的未缩放 `fontSize`（以逻辑像素为单位），计算缩放后的字体大小（以逻辑像素为单位）。

输入的 `fontSize` 必须是有限且非负的。

对于相同的 `fontSize` 输入，此方法返回的值相同。较大的输入 `fontSize` 所产生的输出通常也较大，但在个别情况下二者可能产生相同的输出。例如，某些平台使用单精度浮点数表示字体大小，由于截断，两个不同的未缩放字体大小可能被缩放为相同的值。
