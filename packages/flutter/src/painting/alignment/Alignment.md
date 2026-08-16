---
title: Alignment
slug: Alignment-class
---

矩形内的一个点。

`Alignment(0.0, 0.0)` 表示矩形的中心。从 -1.0 到 +1.0 的距离，就是矩形从一侧到另一侧的距离。因此，水平（或垂直）方向上的 2.0 个单位相当于矩形的宽度（或高度）。

`Alignment(-1.0, -1.0)` 表示矩形的左上角。

`Alignment(1.0, 1.0)` 表示矩形的右下角。

`Alignment(0.0, 3.0)` 表示这样一个点：水平方向相对于矩形居中，垂直方向位于矩形底部下方、距离为矩形高度的位置。

`Alignment(0.0, -0.5)` 表示这样一个点：水平方向相对于矩形居中，垂直方向位于顶边与中心之间的中点。

对于高度为 h、宽度为 w 的矩形，`Alignment(x, y)` 描述的是该矩形坐标系中的点 (x * w/2 + w/2, y * h/2 + h/2)。

[Alignment] 使用视觉坐标系，这意味着 [x] 增大时，该点从左向右移动。要支持从右到左的 [TextDirection] 布局，可以考虑使用 [AlignmentDirectional]，其中水平值增大时该点移动的方向取决于 [TextDirection]。

多种组件在其配置中使用 [Alignment]，其中最主要的是：

- [Align] 根据 [Alignment] 定位其子组件。

另请参阅：

- [AlignmentDirectional]，其水平坐标方向取决于 [TextDirection]。
- [AlignmentGeometry]，一个抽象类型，不关心水平方向是否取决于 [TextDirection]。

## 构造函数

### new

```dart
const Alignment(double x, double y)
```

创建一个对齐方式。

## 静态属性

### bottomCenter

沿底边的中心点。

### bottomLeft

左下角。

### bottomRight

右下角。

### center

水平和垂直方向都居中的中心点。

### centerLeft

沿左边的中心点。

### centerRight

沿右边的中心点。

### topCenter

沿顶边的中心点。

### topLeft

左上角。

### topRight

右上角。

## 静态方法

### lerp

```dart
Alignment? lerp(Alignment? a, Alignment? b, double t)
```

在两个 [Alignment] 之间进行线性插值。

如果其中任意一个为 null，此函数会从 [Alignment.center] 开始插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### x

水平方向上的距离比例。

值为 -1.0 对应最左边缘，值为 1.0 对应最右边缘。取值不限于该范围：小于 -1.0 的值表示左边缘以左的位置，大于 1.0 的值表示右边缘以右的位置。

### y

垂直方向上的距离比例。

值为 -1.0 对应最顶部边缘，值为 1.0 对应最底部边缘。取值不限于该范围：小于 -1.0 的值表示顶部以上的位置，大于 1.0 的值表示底部以下的位置。

## 实例方法

### alongOffset

```dart
Offset alongOffset(Offset other)
```

返回沿给定偏移方向、按该比例计算出的偏移量。

### alongSize

```dart
Offset alongSize(Size other)
```

返回在给定尺寸范围内、按该比例计算出的偏移量。

### inscribe

```dart
Rect inscribe(Size size, Rect rect)
```

返回一个具有给定尺寸的矩形，该矩形按此对齐方式在给定矩形内对齐。

例如，使用 [Alignment.topLeft] 将一个 100×100 的尺寸内接于一个 200×200 的矩形中，得到的结果就是位于该 200×200 矩形左上角的 100×100 矩形。

### withinRect

```dart
Offset withinRect(Rect rect)
```

返回给定矩形内、按此比例计算出的点。

## 操作符

### %

```dart
Alignment operator %(double other)
```

override
按给定因子计算每个维度上的余数。

### *

```dart
Alignment operator *(double other)
```

override
按给定因子缩放 [Alignment] 的每个维度。

### +

```dart
Alignment operator +(Alignment other)
```

返回两个 [Alignment] 的和。

### -

```dart
Alignment operator -(Alignment other)
```

返回两个 [Alignment] 的差。

### -

```dart
Alignment operator -()
```

override
返回给定 [Alignment] 的负值。

### /

```dart
Alignment operator /(double other)
```

override
按给定因子对 [Alignment] 的每个维度做除法。

### ~/

```dart
Alignment operator ~/(double other)
```

override
按给定因子对 [Alignment] 的每个维度做整除。
