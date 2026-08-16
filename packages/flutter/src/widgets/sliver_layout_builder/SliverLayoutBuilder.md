---
title: SliverLayoutBuilder
slug: SliverLayoutBuilder-class
---

构建一个可以依赖自身 [SliverConstraints] 的 sliver 组件树。

与 [LayoutBuilder] 组件类似，只是它的 builder 应返回一个 sliver 组件，且 [SliverLayoutBuilder] 本身就是一个 sliver。框架会在布局时调用 [builder] 函数，并提供当前的 [SliverConstraints]。[SliverLayoutBuilder] 最终的 [SliverGeometry] 会与其子组件的 [SliverGeometry] 保持一致。

{@macro flutter.widgets.ConstrainedLayoutBuilder}

另请参阅：

- [LayoutBuilder]，该组件的非 sliver 版本。

## 构造函数

### new

```dart
const SliverLayoutBuilder({
  Key? key,
  required Widget Function(BuildContext context, ConstraintType constraints)
  builder,
})
```

创建一个将其构建过程推迟到布局阶段的 sliver 组件。
