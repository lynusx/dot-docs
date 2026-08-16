---
title: ScaleTransition
slug: ScaleTransition-class
---

对经过变换的组件的缩放做动画。

下图展示了 [ScaleTransition] 组件的效果，其 [scale] 由设置为 [Curves.fastOutSlowIn] 的 [CurvedAnimation] 驱动：
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/scale_transition.mp4}

{@tool dartpad}
以下代码实现了上面视频中展示的 [ScaleTransition]：

** See code in examples/api/lib/widgets/transitions/scale_transition.0.dart **
{@end-tool}

另请参阅：

- [PositionedTransition]：在动画生命周期内，将子组件从起始位置动画过渡到结束位置的组件。
- [RelativePositionedTransition]：根据某个矩形相对于边界框的值，对子组件的位置做过渡动画的组件。
- [SizeTransition]：对自身尺寸做动画，并对子组件进行裁剪和对齐的组件。

## 构造函数

### new

```dart
const ScaleTransition({
  Key? key,
  required Animation<double> scale,
  Alignment alignment = Alignment.center,
  FilterQuality? filterQuality,
  Widget? child,
})
```

创建一个缩放过渡效果。

[alignment] 参数默认为 [Alignment.center]。

## 实例属性

### scale

无 setter
控制子组件缩放的动画。
