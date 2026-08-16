---
title: BoxShadow
slug: BoxShadow-class
---

一个由盒子投射的阴影。

如果盒子不是矩形（例如带有边框半径或圆形形状），[BoxShadow] 也可以投射非矩形阴影。

此类与 CSS 的 box-shadow 类似。

另请参阅：

- [Canvas.drawShadow]，一种绘制阴影效率更高的方式。
- [PhysicalModel]，一个用于显示阴影的组件。
- [kElevationToShadow]，Material Design 中一些预定义的阴影。
- [Shadow]，其父类，不包含 [spreadRadius]。

## 构造函数

### new

```dart
const BoxShadow({
  super.color,
  super.offset,
  super.blurRadius,
  double spreadRadius = 0.0,
  BlurStyle blurStyle = BlurStyle.normal,
})
```

创建一个盒子阴影。

默认情况下，阴影为纯黑色，[offset]、[blurRadius]、[spreadRadius] 均为零，[blurStyle] 为 [BlurStyle.normal]。

## 静态方法

### lerp

```dart
BoxShadow? lerp(BoxShadow? a, BoxShadow? b, double t)
```

在两个盒子阴影之间进行线性插值。

如果其中一个盒子阴影为 null，此函数会将其视为一个颜色与另一个盒子阴影相同、但 offset 和 blurRadius 均为零的盒子阴影，并以此进行线性插值。

{@macro dart.ui.shadow.lerp}

### lerpList

```dart
List<BoxShadow>? lerpList(
  List<BoxShadow>? a,
  List<BoxShadow>? b,
  double t,
)
```

在两个盒子阴影列表之间进行线性插值。

如果两个列表长度不同，多出的项会与 null 进行插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### blurStyle

此阴影所使用的 [BlurStyle]。

默认值为 [BlurStyle.normal]。

当 [debugDisableShadows] 为 true 时，[toPaint] 会忽略 [blurStyle]，其行为如同使用了 [BlurStyle.normal]。

### spreadRadius

在应用模糊之前，此盒子应膨胀的量。

## 实例方法

### copyWith

```dart
BoxShadow copyWith({
  Color? color,
  Offset? offset,
  double? blurRadius,
  double? spreadRadius,
  BlurStyle? blurStyle,
})
```

创建此对象的一个副本，并用给定的新值替换指定字段。

### scale

```dart
BoxShadow scale(double factor)
```

override
返回一个新的盒子阴影，其 offset、blurRadius 和 spreadRadius 均按给定系数缩放。

### toPaint

```dart
Paint toPaint()
```

override
创建与此阴影描述相对应的 [Paint] 对象。

[offset] 和 [spreadRadius] 不会体现在 [Paint] 对象中。若要同时体现这两者的效果，应在填充此 [Paint] 之前，先将形状沿各方向膨胀 [spreadRadius] 像素，再按 [offset] 平移。

如果 [debugDisableShadows] 为 true，[blurStyle] 会被忽略。当使用 [BlurStyle.outer] 时，这会导致渲染结果发生特别明显的变化；如有需要，调用方需自行处理这种情况（这一点仅在使用 [debugDisableShadows] 时才重要，例如在使用 [matchesGoldenFile] 的测试中）。
