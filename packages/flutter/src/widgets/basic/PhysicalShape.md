---
title: PhysicalShape
slug: PhysicalShape-class
---

一个表示物理图层的组件，它会将其子组件裁剪为某个路径。

物理图层会根据 [elevation]（名义上以逻辑像素为单位，垂直方向脱离渲染表面）投射阴影。

[PhysicalModel] 的作用相同，但只支持可以表示为带圆角矩形的形状。

{@tool dartpad}
本示例展示了如何在一个居中的 [SizedBox] 上使用 [PhysicalShape]，通过 [ShapeBorderClipper] 将其裁剪为一个圆角矩形，并为它赋予橙色和阴影。

** See code in examples/api/lib/widgets/basic/physical_shape.0.dart **
{@end-tool}

另请参阅：

- [ShapeBorderClipper]，它会按该组件的需要，将 [ShapeBorder] 转换为 [CustomClipper]。

## 构造函数

### new

```dart
const PhysicalShape({
  Key? key,
  required CustomClipper<Path> clipper,
  Clip clipBehavior = Clip.none,
  double elevation = 0.0,
  required Color color,
  Color shadowColor = const Color(0xFF000000),
  Widget? child,
})
```

创建一个带任意形状裁剪的物理模型。

[color] 是必需的；物理事物都有颜色。

[elevation] 必须为非负数。

## 实例属性

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.none]。

### clipper

决定使用哪种裁剪方式。

如果所涉及的路径是以某个 [ShapeBorder] 子类表示的，可以考虑使用 [ShapeBorderClipper] 委托类，将该形状适配给这个组件使用。

### color

背景颜色。

### elevation

相对于父组件放置该物理对象的 z 坐标。

该值为非负数。

### shadowColor

当 elevation 非零时，用作阴影的颜色。
