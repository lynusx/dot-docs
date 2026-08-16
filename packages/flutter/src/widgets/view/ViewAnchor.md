---
title: ViewAnchor
slug: ViewAnchor-class
---

用一个附属 [View] 来装饰 [child] 组件。

该组件必须存在一个 [View] 祖先节点，[child] 组件会渲染到该祖先节点中。

通常在 [view] 插槽中使用一个 [View] 或 [ViewCollection] 组件来定义附属视图的内容。这些组件可以被包裹在其他非 [RenderObjectWidget] 中（例如 [InheritedWidget]）。但是，在 [view] 插槽中，[ViewAnchor] 与下一个 [View] 组件之间不允许出现任何 [RenderObjectWidget]。[view] 插槽中的组件可以访问组件树中 [ViewAnchor] 之上的所有 [InheritedWidget]。

从技术角度来说，[ViewAnchor] 只能用在组件树的渲染区域中，而 [view] 插槽标志着一个新的非渲染区域的开始（关于这些区域的定义，参见 [WidgetsBinding]）。通常该插槽会由一个 [View] 组件占据，它会开启一个新的渲染区域。

{@template flutter.widgets.ViewAnchor}
该组件的一个典型用例是按钮的工具提示（tooltip）。工具提示应能够延伸到主视图的边界之外。为此，可以将工具提示实现为一个独立的 [View]，并通过用 [ViewAnchor] 包裹按钮的方式，将该 View 锚定到主视图中的按钮上。在这个例子中，[view] 插槽配置为该工具提示 [View]，而 [child] 则是渲染在周围视图中的按钮组件。
{@endtemplate}

## 构造函数

### new

```dart
const ViewAnchor({Key? key, Widget? view, required Widget child})
```

创建一个 [ViewAnchor] 组件。

## 实例属性

### child

组件树中位于该组件下方的组件。

它会渲染到周围的视图中，而不是渲染到 [view] 所定义的视图中。

{@macro flutter.widgets.ViewAnchor}

### view

定义锚定到该组件的视图的组件。

通常使用一个 [View] 或 [ViewCollection] 组件，它可以被包裹在其他非 [RenderObjectWidget] 中（例如 [InheritedWidget]）。

{@macro flutter.widgets.ViewAnchor}
