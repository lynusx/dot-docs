---
title: RenderTransform
slug: RenderTransform-class
---

在绘制其子级之前应用一个变换。

## 构造函数

### new

```dart
RenderTransform({
  required Matrix4 transform,
  Offset? origin,
  AlignmentGeometry? alignment,
  TextDirection? textDirection,
  bool transformHitTests = true,
  FilterQuality? filterQuality,
  RenderBox? child,
})
```

创建一个对其子级进行变换的渲染对象。

## 实例属性

### alignment

no setter
原点相对于盒子尺寸的对齐方式。

这等效于根据盒子的尺寸设置一个原点。如果同时指定了偏移量，两者会一并应用。

如果 [textDirection] 为 [TextDirection.ltr]，[AlignmentDirectional.centerStart] 值与 [Alignment.x] 值为 `-1.0` 的 [Alignment] 相同；如果 [textDirection] 为 [TextDirection.rtl]，则为 `1.0`。类似地，如果 [textDirection] 为 [TextDirection.ltr]，[AlignmentDirectional.centerEnd] 与 [Alignment.x] 值为 `1.0` 的 [Alignment] 相同；如果 [textDirection] 为 [TextDirection.rtl]，则为 `-1.0`。

### filterQuality

no setter
以位图操作方式应用该变换时使用的滤镜质量。

{@macro flutter.widgets.Transform.optional.FilterQuality}

### origin

no setter
应用该矩阵所使用坐标系的原点（相对于此渲染对象左上角）。

设置原点等效于用一次平移对变换矩阵做共轭变换。此属性仅为方便使用而提供。

### textDirection

no setter
用于解析 [alignment] 的文本方向。

可以将其改为 null，但前提是 [alignment] 已被改为不依赖方向的值。

### transform

绘制期间用于变换子级的矩阵。赋值时会复制所提供的值。

[transform] 没有对应的获取器，因为 [Matrix4] 是可变的，在渲染对象控制范围之外发生的修改无法可靠地反映到渲染结果中。

### transformHitTests

设为 true 时，命中测试会基于子级绘制时的位置进行。设为 false 时，命中测试会忽略该变换。

无论此属性的值如何，[applyPaintTransform]（以及由此衍生的 [localToGlobal] 和 [globalToLocal]）始终会遵循该变换。

## 实例方法

### rotateX

```dart
void rotateX(double radians)
```

将一次绕 x 轴的旋转合并到变换中。

### rotateY

```dart
void rotateY(double radians)
```

将一次绕 y 轴的旋转合并到变换中。

### rotateZ

```dart
void rotateZ(double radians)
```

将一次绕 z 轴的旋转合并到变换中。

### scale

```dart
void scale(double x, [double? y, double? z])
```

将一次缩放合并到变换中。

### setIdentity

```dart
void setIdentity()
```

将变换设为单位矩阵。

### translate

```dart
void translate(double x, [double y = 0.0, double z = 0.0])
```

将一次沿 (x, y, z) 的平移合并到变换中。
