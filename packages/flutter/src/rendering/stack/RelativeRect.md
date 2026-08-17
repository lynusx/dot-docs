---
title: RelativeRect
slug: RelativeRect-class
---

一个不可变的二维轴对齐浮点矩形，其坐标相对于另一个矩形（称为容器）的边缘给出。由于该矩形的尺寸相对于容器计算，此类没有宽度和高度成员。要确定该矩形的宽度或高度，需使用 [toRect()] 将其转换为 [Rect]（传入容器自身的 Rect），然后检查该对象。

## 构造函数

### fromDirectional

```dart
RelativeRect.fromDirectional({
  required TextDirection textDirection,
  required double start,
  required double top,
  required double end,
  required double bottom,
})
```

使用 `start` 和 `end` 而非 `left` 和 `right` 来指定水平位置，从而创建 RelativeRect。

如果 `textDirection` 为 [TextDirection.rtl]，则 `start` 参数用于 [right] 属性，`end` 参数用于 [left] 属性。反之，如果 `textDirection` 为 [TextDirection.ltr]，则 `start` 参数用于 [left] 属性，`end` 参数用于 [right] 属性。

### fromLTRB

```dart
const RelativeRect.fromLTRB(
  double left,
  double top,
  double right,
  double bottom,
)
```

使用给定的值创建 RelativeRect。

### fromRect

```dart
RelativeRect.fromRect(Rect rect, Rect container)
```

通过两个 Rect 创建 RelativeRect。第二个 Rect 提供容器，第一个 Rect 提供要转换为 RelativeRect 的矩形（两者处于同一坐标空间中）。输出结果将处于容器的坐标空间中。

例如，如果矩形的左上角位于 0,0，容器的左上角位于 100,100，那么输出结果的左上角将位于 -100,-100。

如果第一个矩形实际上已经处于容器的坐标空间中，则应改用 [RelativeRect.fromSize]，并将容器的尺寸作为第二个参数传入。

### fromSize

```dart
RelativeRect.fromSize(Rect rect, Size container)
```

通过一个 Rect 和一个 Size 创建 RelativeRect。作为第一个参数的 Rect 和作为输出的 RelativeRect，都处于由 Size 描述的矩形的坐标空间中，其中 0,0 位于左上角。

## 静态属性

### fill

一个覆盖整个容器的矩形。

## 静态方法

### lerp

```dart
RelativeRect? lerp(RelativeRect? a, RelativeRect? b, double t)
```

在两个 RelativeRect 之间进行线性插值。

如果其中任一矩形为 null，此函数会从 [RelativeRect.fill] 开始插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### bottom

从容器底边到此矩形底边的距离。

如果此矩形的底边位于容器之外，该值可能为正数。

### hasInsets

无 setter
返回是否有任意一个值大于零。

这对应于某一边（[left]、[top]、[right] 或 [bottom]）朝中心方向具有一定的正向内缩。

### left

从容器左边到此矩形左边的距离。

如果此矩形的左边位于容器之外，该值可能为负数。

### right

从容器右边到此矩形右边的距离。

如果此矩形的右边位于容器之外，该值可能为正数。

### top

从容器顶边到此矩形顶边的距离。

如果此矩形的顶边位于容器之外，该值可能为负数。

## 实例方法

### deflate

```dart
RelativeRect deflate(double delta)
```

返回一个新矩形，其各边按给定的 delta 向内移动。

### inflate

```dart
RelativeRect inflate(double delta)
```

返回一个新矩形，其各边按给定的 delta 向外移动。

### intersect

```dart
RelativeRect intersect(RelativeRect other)
```

返回给定矩形与此矩形的交集所构成的新矩形。

### shift

```dart
RelativeRect shift(Offset offset)
```

返回按给定偏移量平移后的新矩形对象。

### toRect

```dart
Rect toRect(Rect container)
```

将此 [RelativeRect] 转换为容器坐标空间中的 [Rect]。

另请参阅：

- [toSize]，基于容器的尺寸返回该矩形的大小部分。

### toSize

```dart
Size toSize(Size container)
```

假设存在一个具有给定尺寸的容器，将此 [RelativeRect] 转换为 [Size]。

另请参阅：

- [toRect]，同时会计算相对于容器的位置。
