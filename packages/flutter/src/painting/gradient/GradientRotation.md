---
title: GradientRotation
slug: GradientRotation-class
---

一个围绕渐变边界框中心点旋转渐变的 [GradientTransform]。

{@tool snippet}

以下示例会将一个 sweep 渐变顺时针旋转四分之一圈：

```dart
const SweepGradient gradient = SweepGradient(
  colors: <Color>[Color(0xFFFFFFFF), Color(0xFF009900)],
  transform: GradientRotation(math.pi/4),
);
```

{@end-tool}

## 构造函数

### new

```dart
const GradientRotation(double radians)
```

为指定的角度构造一个 [GradientRotation]。

该角度以弧度表示，方向为顺时针。

## 实例属性

### radians

旋转角度，以弧度表示，方向为顺时针。
</content>
