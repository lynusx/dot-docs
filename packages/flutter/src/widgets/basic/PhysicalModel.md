---
title: PhysicalModel
slug: PhysicalModel-class
---

一个表示物理图层的组件，它会将其子组件裁剪为某种形状。

{@youtube 560 315 https://www.youtube.com/watch?v=XgUOSS30OQk}

物理图层会根据 [elevation]（名义上以逻辑像素为单位，垂直方向脱离渲染表面）投射阴影。

对于无法表示为带圆角矩形的形状，请使用 [PhysicalShape]。

另请参阅：

- [AnimatedPhysicalModel]，它会在给定时长内平滑地为属性变化添加动画效果。
- [DecoratedBox]，它可以应用更任意复杂的阴影效果。
- [ClipRect]，它会为其子组件应用裁剪。

## 构造函数

### new

```dart
const PhysicalModel({
  Key? key,
  BoxShape shape = BoxShape.rectangle,
  Clip clipBehavior = Clip.none,
  BorderRadius? borderRadius,
  double elevation = 0.0,
  required Color color,
  Color shadowColor = const Color(0xFF000000),
  Widget? child,
})
```

创建一个带圆角矩形裁剪的物理模型。

[color] 是必需的；物理事物都有颜色。

[shape]、[elevation]、[color]、[clipBehavior] 和 [shadowColor] 都不能为 null。此外，[elevation] 必须为非负数。

## 实例属性

### borderRadius

圆角的边框半径。

数值会被限制在合理范围内，使水平和垂直方向的半径之和不超过宽度/高度。

如果 [shape] 不是 [BoxShape.rectangle]，该值会被忽略。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.none]。

### color

背景颜色。

### elevation

相对于父组件放置该物理对象的 z 坐标。

该值为非负数。

### shadowColor

阴影颜色。

### shape

形状的类型。
