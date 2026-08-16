---
title: View
slug: View-class
---

引导一棵渲染树，并将其渲染到所提供的 [FlutterView] 中。

渲染到该视图中的内容由提供的 [child] 决定。同一 [LookupBoundary] 内的后代组件可以通过 [View.of] 和 [View.maybeOf] 查找它们所渲染到的视图。

所提供的 [child] 会被包裹在一个根据给定 [view] 构造的 [MediaQuery]、一个 [FocusScope] 和一个 [RawView] 组件中。

在大多数使用场景下，使用 [MediaQuery.of] 或其相关的 "...Of" 系列方法是获取 [FlutterView] 所暴露信息的更合适方式。例如，使用 [MediaQuery.sizeOf] 会暴露*逻辑*设备尺寸（[MediaQueryData.size]），而不是物理尺寸（[FlutterView.physicalSize]）。类似地，虽然 [FlutterView.padding] 传递的是操作系统提供的信息，但（通过 [MediaQuery.paddingOf] 获得的）[MediaQueryData.padding] 属性会进一步根据组件所处的上下文调整这一信息；例如 [Scaffold] 组件会为其各个子组件调整这些值。

组件树中，每个 [FlutterView] 最多只能关联一个 [View] 或 [RawView] 组件。配置了相同 [FlutterView] 的两个或多个 [View] 或 [RawView] 组件绝不能同时存在于同一棵组件树中。这一限制通过一个 [GlobalObjectKey] 来强制实施，该 key 的身份派生自传给此组件的 [view]。

由于 [View] 组件通过其内嵌的 [RawView] 引导出自己独立的渲染树，因此它本身及其所有后代都不会向现有渲染树中插入 [RenderObject]。因此，[View] 组件只能用在组件树中那些不需要参与构建周围渲染树的部分。换句话说，该组件只能用在组件树的非渲染区域（关于渲染区域和非渲染区域的定义，参见 [WidgetsBinding]）。

在实际使用中，该组件通常用在组件树的根部（不嵌套于任何其他 [View] 或 [RawView] 组件之内）、用作 [ViewCollection] 组件的子组件，或用在 [ViewAnchor] 组件的 [ViewAnchor.view] 插槽中。不过它不要求必须是直接子组件，因为其他非 [RenderObjectWidget]（例如 [InheritedWidget]、[Builder]，或者只产生非 [RenderObjectWidget] 的 [StatefulWidget]/[StatelessWidget]）允许出现在这些组件与 [View] 组件之间。

另请参阅：

- [RawView]：[View] 用来创建渲染树的核心组件，但不包含 [View] 所添加的 [MediaQuery] 和 [FocusScope]。
- [Element.debugExpectsRenderObjectForSlot]：定义了在给定的子组件插槽中是否允许使用 [View] 组件。

## 构造函数

### new

```dart
View({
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

创建一个 [View] 组件，用于引导一棵渲染树，并将其渲染到所提供的 [FlutterView] 中。

渲染到该 [view] 中的内容由给定的 [child] 组件决定。

## 静态方法

### maybeOf

```dart
FlutterView? maybeOf(BuildContext context)
```

返回给定 `context` 将渲染到的 [FlutterView]。

如果 `context` 未关联任何 [FlutterView]，则返回 null。

该方法会在 `context` 上建立一个依赖：当 [FlutterView] 的身份发生变化时（即 `context` 被移动到渲染进另一个与之前不同的 [FlutterView] 中），会通知该 context。但当 [FlutterView] 自身的*属性*值发生变化时，不会通知 context。要访问 [FlutterView] 的属性值，最佳实践是改用 [MediaQuery.maybeOf]，它能确保在视图属性发生变化时通知到 `context`。

另请参阅：

- [View.of]：与本方法不同，若未找到 [FlutterView] 则会抛出异常，而不是返回 null。

### of

```dart
FlutterView of(BuildContext context)
```

返回给定 `context` 将渲染到的 [FlutterView]。

如果 `context` 未关联任何 [FlutterView]，则抛出异常。

该方法会在 `context` 上建立一个依赖：当 [FlutterView] 的身份发生变化时（即 `context` 被移动到渲染进另一个与之前不同的 [FlutterView] 中），会通知该 context。但当 [FlutterView] 自身的*属性*值发生变化时，不会通知 context。要访问 [FlutterView] 的属性值，建议改用 [MediaQuery] 上的访问方法，例如 [MediaQuery.sizeOf]，它能确保在视图属性发生变化时通知到 `context`。

另请参阅：

- [View.maybeOf]：与本方法不同，若未找到 [FlutterView] 则返回 null，而不是抛出异常。

### pipelineOwnerOf

```dart
PipelineOwner pipelineOwnerOf(BuildContext context)
```

返回一个父级 [PipelineOwner]，子 [View] 应将其 [PipelineOwner] 附加到该父级上。

如果 `context` 存在 [View] 祖先节点，则返回负责管理该视图渲染树的 [PipelineOwner]。如果不存在 [View] 祖先节点，则返回 [RendererBinding.rootPipelineOwner]。

## 实例属性

### child

组件树中位于该组件下方的组件，将被绘制到 [view] 中。

{@macro flutter.widgets.ProxyWidget.child}

### view

[child] 被绘制到的目标 [FlutterView]。
