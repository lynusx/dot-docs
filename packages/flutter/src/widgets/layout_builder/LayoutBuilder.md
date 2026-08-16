---
title: LayoutBuilder
slug: LayoutBuilder-class
---

构建一个可以依赖父组件尺寸的组件树。

与 [Builder] 组件类似，不同之处在于框架会在布局阶段调用 [builder] 函数，并提供父组件的约束。当父组件约束子组件的尺寸、且不依赖子组件的固有尺寸时，这个类非常有用。[LayoutBuilder] 的最终尺寸会与其子组件的尺寸一致。

{@macro flutter.widgets.ConstrainedLayoutBuilder}

{@youtube 560 315 https://www.youtube.com/watch?v=IYDVcriKjsw}

如果子组件的尺寸应当小于父组件，可以考虑将子组件包裹在 [Align] 组件中。如果子组件可能需要更大的尺寸，可以考虑将其包裹在 [SingleChildScrollView] 或 [OverflowBox] 中。

{@tool dartpad}
本示例使用 [LayoutBuilder] 根据可用宽度构建不同的组件。调整 DartPad 窗口大小即可看到 [LayoutBuilder] 的实际效果！

** See code in examples/api/lib/widgets/layout_builder/layout_builder.0.dart **
{@end-tool}

另请参阅：

- [SliverLayoutBuilder]，本组件对应的 sliver 版本。
- [Builder]，在构建阶段调用 `builder` 函数。
- [StatefulBuilder]，会将 `setState` 回调传给其 `builder` 函数。
- [CustomSingleChildLayout]，在布局阶段定位其子组件。
- [布局类组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const LayoutBuilder({
  Key? key,
  required Widget Function(BuildContext context, ConstraintType constraints)
  builder,
})
```

创建一个将构建过程推迟到布局阶段的组件。
