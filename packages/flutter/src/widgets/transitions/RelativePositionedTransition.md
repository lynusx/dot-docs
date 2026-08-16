---
title: RelativePositionedTransition
slug: RelativePositionedTransition-class
---

[Positioned] 的动画版本，根据 [rect] 相对于指定 [size] 的边界框的值来过渡子组件的位置。

只有作为 [Stack] 的子组件时才能生效。

下图展示了 [RelativePositionedTransition] 组件的效果，其 [rect] 由设置为 [Curves.elasticInOut] 的 [CurvedAnimation] 驱动：
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/relative_positioned_transition.mp4}

{@tool dartpad}
以下代码实现了上面视频中展示的 [RelativePositionedTransition]：

** See code in examples/api/lib/widgets/transitions/relative_positioned_transition.0.dart **
{@end-tool}

另请参阅：

- [PositionedTransition]：在动画生命周期内，将子组件从起始位置动画过渡到结束位置的组件。
- [AlignTransition]：[Align] 的动画版本，用于对其 [Align.alignment] 属性做动画。
- [ScaleTransition]：对经过变换的组件的缩放做动画的组件。
- [SizeTransition]：对自身尺寸做动画，并对子组件进行裁剪和对齐的组件。
- [SlideTransition]：对组件相对于其正常位置的位移做动画的组件。

## 构造函数

### new

```dart
const RelativePositionedTransition({
  Key? key,
  required Animation<Rect?> rect,
  required Size size,
  required Widget child,
})
```

创建一个动画版的 [Positioned]。

在假定 stack 具有给定 [size] 的前提下，每一帧 [Positioned] 组件都会被配置为体现 [rect] 参数的当前值。

## 实例属性

### child

该组件在组件树中的下级组件。

{@macro flutter.widgets.ProxyWidget.child}

### rect

无 setter
控制子组件尺寸和位置的动画。

如果该动画返回空值（null）的 [Rect]，则该矩形会被视为 [Rect.zero]。

另请参阅：

- [size]：获取 [Positioned] 组件偏移量所依据的盒子尺寸。

### size

[Positioned] 组件的偏移量是相对于原点为 0,0、尺寸为此值的盒子而言的。
