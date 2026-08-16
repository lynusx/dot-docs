---
title: FocusScope
slug: FocusScope-class
---

[FocusScope] 与 [Focus] 类似，但它还为其后代提供一个作用域（scope），将焦点遍历限制在该作用域内的控件中。

例如，当路由被压入时，会自动创建一个新的 [FocusScope]，从而阻止焦点遍历移动到前一个路由中的控件上。

如果你只是想把组件分组，以便它们按特定顺序被遍历，但仍允许焦点离开该组，请使用 [FocusTraversalGroup]。

与 [Focus] 一样，[FocusScope] 也提供了 [onFocusChange]，用于在该组件获得或失去焦点时接收通知。

[onKey] 参数允许指定一个按键事件处理程序，当此节点或其某个子节点获得焦点时会调用该处理程序。按键会首先交给主要的已获焦组件，然后沿该节点的祖先依次传播，如果其中某个祖先的 [onKey] 返回 [KeyEventResult.handled]，表示已处理该事件，则传播停止。

管理一个 [FocusScopeNode] 意味着要管理它的生命周期、监听焦点变化，并在需要时重新设置其父节点，以保持焦点层级与部件层级同步。该组件会替你完成所有这些工作。如果你没有使用 [FocusScope] 组件而需要自行完成节点管理，请参阅 [FocusScopeNode] 以了解节点管理具体涉及哪些细节。

[FocusScopeNode] 会记住其后代中最后一个获得焦点的 [FocusNode]，并且当在某个 [FocusNode] 或 [FocusScopeNode] 上调用 [FocusNode.nextFocus]、[FocusNode.previousFocus] 或 [FocusNode.focusInDirection] 时，可以将焦点移动到下一个/上一个节点，或某个特定方向上的节点。

要移动焦点，可通过 [of] 方法获取 [FocusNode]，再使用 [FocusNode] 上的方法。例如，要将焦点移动到焦点遍历顺序中的下一个节点，可调用 `Focus.of(context).nextFocus()`。要使某个组件失去焦点，可调用 `Focus.of(context).unfocus()`。

{@tool dartpad}
此示例演示了如何使用 [FocusScope] 将焦点限制在应用的特定部分。在本例中，是将焦点限制在 Stack 的可见部分内。

** See code in examples/api/lib/widgets/focus_scope/focus_scope.0.dart **
{@end-tool}

另请参阅：

- [FocusScopeNode]，表示焦点层级中的一个作用域节点。
- [FocusNode]，表示焦点层级中的一个节点，并对焦点系统有相关说明。
- [Focus]，一个管理 [FocusNode] 的组件，无需直接管理节点即可方便地进行焦点管理。
- [FocusManager]，一个管理焦点并向已获焦节点分发按键事件的单例。
- [FocusTraversalPolicy]，用于确定如何将焦点移动到其他节点的对象。
- [FocusTraversalGroup]，一个用于为部件子树配置焦点遍历策略的组件。

## 构造函数

### new

```dart
const FocusScope({
  Key? key,
  FocusScopeNode? node,
  FocusNode? parentNode,
  required Widget child,
  bool autofocus,
  ValueChanged<bool>? onFocusChange,
  bool? canRequestFocus,
  bool? skipTraversal,
  FocusOnKeyEventCallback? onKeyEvent,
  FocusOnKeyCallback? onKey,
  String? debugLabel,
  bool includeSemantics,
  bool? descendantsAreFocusable,
  bool? descendantsAreTraversable,
})
```

创建一个管理 [FocusScopeNode] 的组件。

### withExternalFocusNode

```dart
const FocusScope.withExternalFocusNode({
  Key? key,
  required Widget child,
  required FocusScopeNode focusScopeNode,
  FocusNode? parentNode,
  bool autofocus,
  bool includeSemantics,
  ValueChanged<bool>? onFocusChange,
})
```

创建一个 FocusScope 组件，该组件以给定的 [focusScopeNode] 作为节点属性的唯一权威来源，而不是使用该组件自身的属性。

## 静态方法

### of

```dart
FocusScopeNode of(
  BuildContext context, {
  bool createDependency = true,
})
```

返回最紧密包围给定 [context] 的 [Focus] 或 [FocusScope] 的 [FocusNode.nearestScope]。

如果该节点没有 [Focus] 或 [FocusScope] 组件祖先，则返回 [FocusManager.rootScope]。

{@macro flutter.widgets.focus_scope.Focus.maybeOf}
