---
title: AlignTransition
slug: AlignTransition-class
---

[Align] 的动画版本，用于对其 [Align.alignment] 属性做动画。

下图展示了 [DecoratedBoxTransition] 组件的效果，其 [DecoratedBoxTransition.decoration] 由设置为 [Curves.decelerate] 的 [CurvedAnimation] 驱动：

{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/align_transition.mp4}

{@tool dartpad}
以下代码实现了上面视频中展示的 [AlignTransition]：

** See code in examples/api/lib/widgets/transitions/align_transition.0.dart **
{@end-tool}

另请参阅：

- [AnimatedAlign]：无需显式传入 [Animation] 参数即可对 [alignment] 的变化做动画。
- [PositionedTransition]：在动画生命周期内，将子组件从起始位置动画过渡到结束位置的组件。
- [RelativePositionedTransition]：根据某个矩形相对于边界框的值，对子组件的位置做过渡动画的组件。
- [SizeTransition]：对自身尺寸做动画，并对子组件进行裁剪和对齐的组件。
- [SlideTransition]：对组件相对于其正常位置的位移做动画的组件。

## 构造函数

### new

```dart
const AlignTransition({
  Key? key,
  required Animation<AlignmentGeometry> alignment,
  required Widget child,
  double? widthFactor,
  double? heightFactor,
})
```

创建一个动画版的 [Align]，其 [AlignmentGeometry] 动画会更新该组件。

另请参阅：

- [Align.new]。

## 实例属性

### alignment

无 setter
控制子组件对齐方式的动画。

### child

该组件在组件树中的下级组件。

{@macro flutter.widgets.ProxyWidget.child}

### heightFactor

如果非空，则为子组件的高度因子，参见 [Align.heightFactor]。

### widthFactor

如果非空，则为子组件的宽度因子，参见 [Align.widthFactor]。
