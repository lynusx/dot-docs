---
title: ClipPath
slug: ClipPath-class
---

一个使用路径裁剪其子组件的组件。

在每次该组件需要绘制时，都会在一个委托上调用一个回调函数。该回调返回一个路径，组件会阻止子组件在这个路径之外绘制。

{@youtube 560 315 https://www.youtube.com/watch?v=oAUebVIb-7s}

按路径裁剪的开销较大。对于某些特定形状，有更优化的组件可供选择：

- 要裁剪为矩形，可以考虑使用 [ClipRect]。
- 要裁剪为椭圆或圆形，可以考虑使用 [ClipOval]。
- 要裁剪为圆角矩形，可以考虑使用 [ClipRRect]。

要裁剪为特定的 [ShapeBorder]，可以考虑使用 [ClipPath.shape] 静态方法，或者 [ShapeBorderClipper] 自定义裁剪类。

## 构造函数

### new

```dart
const ClipPath({
  Key? key,
  CustomClipper<Path>? clipper,
  Clip clipBehavior = Clip.antiAlias,
  Widget? child,
})
```

创建一个路径裁剪。

如果 [clipper] 为 null，裁剪区域将是一个与子组件布局大小和位置一致的矩形。不过，与其使用这个默认行为，不如考虑使用 [ClipRect]，它能以更高效的方式实现相同的效果。

如果 [clipBehavior] 为 [Clip.none]，则不会应用任何裁剪。

## 静态方法

### shape

```dart
Widget shape({
  Key? key,
  required ShapeBorder shape,
  Clip clipBehavior = Clip.antiAlias,
  Widget? child,
})
```

创建一个形状裁剪。

使用 [ShapeBorderClipper] 来配置 [ClipPath]，使其按给定的 [ShapeBorder] 进行裁剪。

## 实例属性

### clipBehavior

{@macro flutter.rendering.ClipRectLayer.clipBehavior}

默认为 [Clip.antiAlias]。

### clipper

如果非 null，决定使用哪种裁剪方式。

如果该属性为 null，则使用的默认裁剪区域是该组件的外接矩形。[ClipRect] 是实现该效果的更高效方式。
