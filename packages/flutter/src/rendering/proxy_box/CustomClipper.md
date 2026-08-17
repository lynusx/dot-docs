---
title: CustomClipper
slug: CustomClipper-class
---

用于提供自定义裁剪的接口。

许多裁剪组件（例如 [ClipRect] 和 [ClipPath]）都使用此类。

每当自定义裁剪需要更新时，都会调用 [getClip] 方法。

每当提供该类的新实例时，都会调用 [shouldReclip] 方法，以检查新实例是否真的代表了不同的信息。

更新此类所提供裁剪最高效的方式，是为 [CustomClipper] 的构造函数提供一个 `reclip` 参数。该自定义对象会监听这个动画，并在动画每次 tick 时更新裁剪，从而避免流水线中的构建和布局阶段。

另请参阅：

- [ClipRect]，可用 [CustomClipper<Rect>] 自定义。
- [ClipRRect]，可用 [CustomClipper<RRect>] 自定义。
- [ClipOval]，可用 [CustomClipper<Rect>] 自定义。
- [ClipPath]，可用 [CustomClipper<Path>] 自定义。
- [ShapeBorderClipper]，用于借助 [ShapeBorder] 指定裁剪路径。

## 构造函数

### new

```dart
const CustomClipper({Listenable? reclip})
```

创建一个自定义裁剪器。

每当 [reclip] 通知其监听器时，该裁剪器就会更新其裁剪。

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

override
注册一个闭包，在需要重新裁剪时收到通知。

如果构造函数的 `reclip` 参数不为 null，[CustomClipper] 的实现只是将调用转发给该 [Listenable] 上的同名方法。

### getApproximateClipRect

```dart
Rect getApproximateClipRect(Size size)
```

返回 [getClip] 所返回裁剪的近似值，以一个轴对齐的 Rect 表示。语义层用它来判断组件是否应被排除。

默认情况下，此方法返回一个与 RenderObject 尺寸相同的矩形。如果 getClip 返回的形状与 RenderObject 大致相同（例如，一个圆角只是很小的弧度的圆角矩形），那么这个默认值可能就足够了。

### getClip

```dart
T getClip(Size size)
```

在被裁剪的渲染对象具有给定尺寸的前提下，返回该裁剪的描述。

### removeListener

```dart
void removeListener(VoidCallback listener)
```

override
从需要重新裁剪时通知的闭包列表中移除先前注册的闭包。

如果构造函数的 `reclip` 参数不为 null，[CustomClipper] 的实现只是将调用转发给该 [Listenable] 上的同名方法。

### shouldReclip

```dart
bool shouldReclip(covariant CustomClipper<T> oldClipper)
```

每当向裁剪对象提供自定义裁剪委托类的新实例时，或每当使用自定义裁剪委托类的新实例创建新的裁剪对象时（这两者实际上是一回事，因为后者是基于前者实现的），都会调用此方法。

如果新实例所代表的信息与旧实例不同，则此方法应返回 true，否则应返回 false。

如果该方法返回 false，则 [getClip] 调用可能会被优化掉。

即使 [shouldReclip] 返回 false，或者 [shouldReclip] 方法从未被调用过（例如盒子改变了大小），[getClip] 方法仍可能被调用。
