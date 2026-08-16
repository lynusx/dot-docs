---
title: AnimatedPhysicalModel
slug: AnimatedPhysicalModel-class
---

[PhysicalModel] 的动画版本。

[borderRadius] 和 [elevation] 会执行动画。

如果设置了 [animateColor] 属性，[color] 也会执行动画；否则，颜色会在其他两个属性动画开始时立即变化。这使得颜色可以独立执行动画（例如，因为它是由 [AnimatedTheme] 驱动的）。

[shape] 不会执行动画。

下面是使用此组件效果的示意，使用了 [Curves.fastOutSlowIn] 作为 [curve]。
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_physical_model.mp4}

## 构造函数

### new

```dart
const AnimatedPhysicalModel({
  Key? key,
  required Widget child,
  BoxShape shape = BoxShape.rectangle,
  Clip clipBehavior = Clip.none,
  BorderRadius? borderRadius,
  double elevation = 0.0,
  required Color color,
  bool animateColor = true,
  required Color shadowColor,
  bool animateShadowColor = true,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个对 [PhysicalModel] 的属性执行动画的组件。

[elevation] 必须是非负数。

[color] 的动画是可选的，由 [animateColor] 标志控制。

[shadowColor] 的动画是可选的，由 [animateShadowColor] 标志控制。

## 实例属性

### animateColor

颜色是否应执行动画。

### animateShadowColor

阴影颜色是否应执行动画。

### borderRadius

矩形形状圆角的目标边框半径。

如果为 null，则视为 [BorderRadius.zero]。

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.none]。

### color

目标背景颜色。

### elevation

放置此物理对象时，相对于父组件的目标 z 坐标。

该值始终为非负数。

### shadowColor

目标阴影颜色。

### shape

形状的类型。

此属性不会执行动画。
