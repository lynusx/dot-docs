---
title: PositionedTransition
slug: PositionedTransition-class
---

[Positioned] 的动画版本，接受一个特定的 [Animation<RelativeRect>]，在动画生命周期内将子组件的位置从起始位置过渡到结束位置。

只有作为 [Stack] 的子组件时才能生效。

下图展示了 [PositionedTransition] 组件的效果，其 [rect] 由设置为 [Curves.elasticInOut] 的 [CurvedAnimation] 驱动：
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/positioned_transition.mp4}

{@tool dartpad}
以下代码实现了上面视频中展示的 [PositionedTransition]：

** See code in examples/api/lib/widgets/transitions/positioned_transition.0.dart **
{@end-tool}

另请参阅：

- [AnimatedPositioned]：无需显式传入 [Animation] 参数即可对子组件位置做过渡动画。
- [RelativePositionedTransition]：根据某个矩形相对于边界框的值，对子组件的位置做过渡动画的组件。
- [SlideTransition]：对组件相对于其正常位置的位移做动画的组件。
- [AlignTransition]：[Align] 的动画版本，用于对其 [Align.alignment] 属性做动画。
- [ScaleTransition]：对经过变换的组件的缩放做动画的组件。
- [SizeTransition]：对自身尺寸做动画，并对子组件进行裁剪和对齐的组件。

## 构造函数

### new

```dart
const PositionedTransition({
  Key? key,
  required Animation<RelativeRect> rect,
  required Widget child,
})
```

为 [Positioned] 创建一个过渡效果。

## 实例属性

### child

该组件在组件树中的下级组件。

{@macro flutter.widgets.ProxyWidget.child}

### rect

无 setter
控制子组件尺寸和位置的动画。
