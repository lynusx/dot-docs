---
title: RawView
slug: RawView-class
---

[View] 的底层核心组件，用于为一个视图（view）引导（bootstrap）一棵渲染树。

通常应使用 [View] 组件而非 [RawView] 组件来创建视图，因为除了创建视图本身，[View] 还会添加一些有用的组件，比如 [MediaQuery] 和 [FocusScope]。只有在不希望生成的组件树中包含这些额外组件时，才会直接使用 [RawView] 组件。[View] 组件在内部使用 [RawView] 组件来管理其 [FlutterView]。

该组件可以用在组件树的根部（不嵌套于任何其他 [View] 或 [RawView] 组件之内）、用作 [ViewCollection] 的子组件，或用在 [ViewAnchor] 组件的 [ViewAnchor.view] 插槽中。它不要求必须是这些组件的直接子组件；两者之间可以出现其他非 [RenderObjectWidget]（例如 [InheritedWidget]）。

组件树中，每个 [FlutterView] 最多只能关联一个 [View] 或 [RawView] 组件。配置了相同 [FlutterView] 的两个或多个 [View] 或 [RawView] 组件绝不能同时存在于同一棵组件树中。这一限制通过一个 [GlobalObjectKey] 来强制实施，该 key 的身份派生自传给此组件的 [view]。

由于 [RawView] 组件会引导出自己独立的渲染树，因此它本身及其所有后代都不会向现有渲染树中插入 [RenderObject]。因此，[RawView] 组件只能用在组件树中那些不需要参与构建周围渲染树的部分。换句话说，该组件只能用在组件树的非渲染区域（关于渲染区域和非渲染区域的定义，参见 [WidgetsBinding]）。

要查找与某个 [BuildContext] 关联的 [FlutterView]，请使用 [View.of] 或 [View.maybeOf]，即使该视图是用 [RawView] 而非 [View] 创建的也是如此。

另请参阅：

- [View]：一个更高层级的接口，同时还会为视图的组件树设置 [MediaQuery] 和 [FocusScope]。

## 构造函数

### new

```dart
RawView({
  Key? key,
  required FlutterView view,
  @Deprecated(
    'Do not use. '
    'This parameter only exists to implement the deprecated RendererBinding.pipelineOwner property until it is removed. '
    'This feature was deprecated after v3.10.0-12.0.pre.',
  )
  PipelineOwner? deprecatedDoNotUseWillBeRemovedWithoutNoticePipelineOwner,
  @Deprecated(
    'Do not use. '
    'This parameter only exists to implement the deprecated RendererBinding.renderView property until it is removed. '
    'This feature was deprecated after v3.10.0-12.0.pre.',
  )
  RenderView? deprecatedDoNotUseWillBeRemovedWithoutNoticeRenderView,
  required Widget child,
})
```

创建一个 [RawView] 组件。

## 实例属性

### child

组件树中位于该组件下方的组件，将被绘制到 [view] 中。

{@macro flutter.widgets.ProxyWidget.child}

### view

[child] 被绘制到的目标 [FlutterView]。
