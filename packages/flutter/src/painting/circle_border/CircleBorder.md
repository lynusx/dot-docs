---
title: CircleBorder
slug: CircleBorder-class
---

一个在可用空间内嵌入圆形的边框。

通常与 [ShapeDecoration] 搭配使用，以绘制圆形。

[dimensions] 假设边框用于正方形空间。当应用于矩形空间时，此边框绘制在矩形的中心。

[eccentricity]（离心率）参数描述了圆形为适配其所属矩形而发生形变的程度。值为 0 表示不发生形变（圆形至少与矩形的两条边相切）；值为 1 表示完全形变（椭圆与矩形的所有边相切）。

另请参阅：

- [OvalBorder]，绘制一个与盒子所有边都相切的圆形。
- [BorderSide]，用于描述盒子的每条边。
- [Border]，与 [BoxDecoration] 搭配使用时，同样可以描述圆形。

## 构造函数

### new

```dart
const CircleBorder({BorderSide side, double eccentricity = 0.0})
```

创建一个圆形边框。

## 实例属性

### eccentricity

定义边框为适配矩形而发生形变的比例（0.0-1.0）。为 0.0 时，绘制一个至少与矩形两条边相切的圆形；为 1.0 时，绘制一个与矩形所有边都相切的椭圆。
