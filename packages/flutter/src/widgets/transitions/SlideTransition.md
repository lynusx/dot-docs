---
title: SlideTransition
slug: SlideTransition-class
---

对组件相对于其正常位置的位移做动画。

位移量以相对于子组件尺寸缩放后的 [Offset] 来表示。例如，`dx` 为 0.25 的 [Offset] 会产生相当于子组件宽度四分之一的水平位移。

默认情况下，偏移量按画布的坐标系应用（因此正的 x 偏移会使子组件向右移动）。如果提供了 [textDirection]，偏移量则会按阅读方向应用：在从右到左的文本中，正的 x 偏移会使其向左移动；在从左到右的文本中，正的 x 偏移会使其向右移动。

下图展示了 [SlideTransition] 组件的效果，其 [position] 由设置为 [Curves.elasticIn] 的 [CurvedAnimation] 驱动：
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/slide_transition.mp4}

{@tool dartpad}
以下代码实现了上面视频中展示的 [SlideTransition]：

** See code in examples/api/lib/widgets/transitions/slide_transition.0.dart **
{@end-tool}

另请参阅：

- [AlignTransition]：[Align] 的动画版本，用于对其 [Align.alignment] 属性做动画。
- [PositionedTransition]：在动画生命周期内，将子组件从起始位置动画过渡到结束位置的组件。
- [RelativePositionedTransition]：根据某个矩形相对于边界框的值，对子组件的位置做过渡动画的组件。

## 构造函数

### new

```dart
const SlideTransition({
  Key? key,
  required Animation<Offset> position,
  bool transformHitTests = true,
  TextDirection? textDirection,
  Widget? child,
})
```

创建一个按比例位移的过渡效果。

## 实例属性

### child

该组件在组件树中的下级组件。

{@macro flutter.widgets.ProxyWidget.child}

### position

无 setter
控制子组件位置的动画。

如果位置动画的当前值为 `(dx, dy)`，子组件在应用 [textDirection]（如果有）之后，会水平位移 `width * dx`，垂直位移 `height * dy`。

### textDirection

用于确定 [position] 所描述的 x 偏移方向。

如果 [textDirection] 为空值（null），x 偏移会按画布的坐标系应用（因此正的 x 偏移会使子组件向右移动）。

如果 [textDirection] 为 [TextDirection.rtl]，x 偏移会按阅读方向应用，使子组件向左移动。

如果 [textDirection] 为 [TextDirection.ltr]，x 偏移会按阅读方向应用，使子组件向右移动。

### transformHitTests

滑动动画是否应影响命中测试。

如果为 false，命中测试会按照子组件完全没有发生位移的情况进行。当动画速度较快、且预期用户通常会在子组件的最终位置与其交互，并希望用户从"肌肉记忆"中获益时，将该值设为 false 会很有用。
