---
title: SizeTransition
slug: SizeTransition-class
---

对自身尺寸做动画，并对子组件进行裁剪和对齐。

[SizeTransition] 相当于一个 [ClipRect]，根据 [axis] 的值对宽度或高度做动画。子组件的对齐方式由 [alignment] 指定。

与大多数组件一样，[SizeTransition] 会遵循其所获得的约束，因此务必将它放置在可以改变尺寸的上下文中。例如，如果将它放入一个固定尺寸的 [Container] 中，[SizeTransition] 就无法改变尺寸，看起来就像什么都没做一样。

下图展示了 [SizeTransition] 组件的效果，其 [sizeFactor] 由设置为 [Curves.fastOutSlowIn] 的 [CurvedAnimation] 驱动：
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/size_transition.mp4}

{@tool dartpad}
以下代码定义了一个使用 [SizeTransition] 持续改变 [FlutterLogo] 尺寸的组件。它基于 [Scaffold] 构建，其内部组件有足够的空间来改变尺寸。

** See code in examples/api/lib/widgets/transitions/size_transition.0.dart **
{@end-tool}

另请参阅：

- [AnimatedCrossFade]：能在两个子组件的尺寸之间自动过渡并实现淡入淡出效果的组件。
- [ScaleTransition]：对子组件进行缩放而非裁剪的组件。
- [PositionedTransition]：在动画生命周期内，将子组件从起始位置动画过渡到结束位置的组件。
- [RelativePositionedTransition]：根据某个矩形相对于边界框的值，对子组件的位置做过渡动画的组件。

## 构造函数

### new

```dart
const SizeTransition({
  Key? key,
  Axis axis = Axis.vertical,
  required Animation<double> sizeFactor,
  double? axisAlignment,
  AlignmentGeometry? alignment,
  double? fixedCrossAxisSizeFactor,
  Widget? child,
})
```

创建一个尺寸过渡效果。

[axis] 参数默认为 [Axis.vertical]。[alignment] 默认为 [Alignment.center]，即在过渡期间使子组件在父组件内居中。

## 实例属性

### alignment

过渡期间子组件在父组件内的对齐方式。

### axis

如果 [sizeFactor] 改变的是宽度，则为 [Axis.horizontal]，否则为 [Axis.vertical]。

### axisAlignment

描述子组件在 [sizeFactor] 所改变的那根轴上应如何对齐。

当 [axis] 为 [Axis.vertical] 时，值为 -1.0 表示顶部；当 [axis] 为 [Axis.horizontal] 时，表示起始端。当生效的文本方向为 [TextDirection.ltr] 时起始端在左侧，为 [TextDirection.rtl] 时在右侧。

值为 1.0 表示底部或末端，具体取决于 [axis]。

值为 0.0（默认值）表示无论 [axis] 取何值都居中。

该属性已被弃用，由 [alignment] 取代。现有用法可按如下方式迁移到 [alignment]：

- 如果 [axis] 为 [Axis.horizontal]，替换为 `Alignment(axisAlignment ?? 0.0, -1.0)`。
- 如果 [axis] 为 [Axis.vertical]，替换为 `Alignment(-1.0, axisAlignment ?? 0.0)`。

### child

该组件在组件树中的下级组件。

{@macro flutter.widgets.ProxyWidget.child}

### fixedCrossAxisSizeFactor

用于乘以子组件交叉轴尺寸的系数。

如果 [fixedCrossAxisSizeFactor] 的值小于 1，子组件将沿相应的轴被裁剪。

如果为 `null`（默认值），交叉轴尺寸会和父组件一样大。

### sizeFactor

无 setter
控制子组件（裁剪后）尺寸的动画。

该组件的宽度或高度（取决于 [axis] 的值）等于其固有宽度或高度，乘以动画当前时刻 [sizeFactor] 的值。

如果 [sizeFactor] 的值小于 1，子组件将在相应的轴上被裁剪。
