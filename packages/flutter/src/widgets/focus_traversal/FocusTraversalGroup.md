---
title: FocusTraversalGroup
slug: FocusTraversalGroup-class
---

一个组件，为其后代描述所继承的焦点遍历策略，并将它们分到一个独立的遍历组中。

遍历算法在排序时会把一个遍历组视为一个整体，因此当使用 [OrderedTraversalPolicy] 时，可以用它来分隔组件树中需要采用不同算法和/或排序方式的不同部分。

在组内，会使用给定的 [policy] 对元素排序；该组本身则会按父级组的策略进行排序。

默认情况下，使用 [ReadingOrderTraversalPolicy] 按阅读顺序遍历。

要阻止该组内的成员获得焦点，将 [descendantsAreFocusable] 属性设为 false 即可。

{@tool dartpad}
本示例展示了三行按钮，每行都通过 [FocusTraversalGroup] 分组，并各自采用不同的遍历顺序策略。使用 Tab 键遍历，可以观察它们的遍历顺序：第一行按数字顺序遍历，第二行按词法顺序遍历（从右到左），第三行则忽略了赋予它的数字顺序，按组件顺序遍历。

** See code in examples/api/lib/widgets/focus_traversal/focus_traversal_group.0.dart **
{@end-tool}

另请参阅：

- [FocusNode]：关于焦点系统的说明。
- [WidgetOrderTraversalPolicy]：依据组件创建顺序来描述遍历顺序的策略。
- [ReadingOrderTraversalPolicy]：按照当前 [Directionality] 下自然的"阅读顺序"来描述遍历顺序的策略。
- [DirectionalFocusTraversalPolicyMixin]：实现按方向进行焦点遍历的 mixin 类。

## 构造函数

### new

```dart
FocusTraversalGroup({
  Key? key,
  FocusTraversalPolicy? policy,
  bool descendantsAreFocusable = true,
  bool descendantsAreTraversable = true,
  void Function(FocusNode)? onFocusNodeCreated,
  FocusNode? parentNode,
  required Widget child,
})
```

创建一个 [FocusTraversalGroup] 对象。

## 静态方法

### maybeOf

```dart
FocusTraversalPolicy? maybeOf(BuildContext context)
```

给定一个 [BuildContext]，返回适用于最近的祖先 [Focus] 组件的 [FocusNode] 的 [FocusTraversalPolicy]，找不到则返回空值。

如果没有找到祖先 [Focus] 或 [FocusScope] 组件，或没有找到适用于该节点的 [FocusTraversalPolicy]，将返回空值。

{@macro flutter.widgets.focus_traversal.FocusTraversalGroup.of}

另请参阅：

- [maybeOfNode]：功能类似的函数，会使用给定的 [FocusNode] 来查找策略。
- [of]：功能类似的函数，如果没有适用的 [FocusTraversalPolicy] 会抛出异常。

### maybeOfNode

```dart
FocusTraversalPolicy? maybeOfNode(FocusNode node)
```

返回适用于给定 [FocusNode] 最近祖先的 [FocusTraversalPolicy]。

如果没有 [FocusTraversalPolicy] 祖先适用于给定的 [FocusNode]，将返回空值。

[FocusTraversalPolicy] 是通过在组件树中引入 [FocusTraversalGroup] 来设置的，它会将一个策略与最近的祖先 [Focus] 组件下方的焦点树关联起来。

该函数与 [maybeOf] 的区别在于，它接受一个 [FocusNode]，只遍历焦点树来确定生效的策略。而 [maybeOf] 函数接受一个 [BuildContext]，先沿组件树向上查找最近的祖先 [Focus] 或 [FocusScope] 组件，然后用与该组件关联的焦点节点调用本函数，来确定生效的策略。

### of

```dart
FocusTraversalPolicy of(BuildContext context)
```

给定一个 [BuildContext]，返回适用于最近的祖先 [Focus] 组件的 [FocusNode] 的 [FocusTraversalPolicy]。

如果没有找到 [Focus] 祖先，或没有 [FocusTraversalPolicy] 适用于关联的 [FocusNode]，在调试模式下会抛出 [FlutterError]，在发布模式下会抛出空值检查异常。

{@template flutter.widgets.focus_traversal.FocusTraversalGroup.of}
该函数查找最近的祖先 [Focus]（或 [FocusScope]）组件，并使用其 [FocusNode]（或 [FocusScopeNode]）沿焦点树向上查找，找到适用于该节点的 [FocusTraversalPolicy]。

调用该函数不会创建重建依赖，因为改变遍历顺序不会改变组件树，因此顺序变化不需要重建任何内容。

[FocusTraversalPolicy] 是通过在组件树中引入 [FocusTraversalGroup] 来设置的，它会将一个策略与最近的祖先 [Focus] 组件下方的焦点树关联起来。
{@endtemplate}

另请参阅：

- [maybeOf]：功能类似的函数，如果没有找到 [FocusTraversalGroup] 祖先会返回空值。
- [maybeOfNode]：使用给定的 [FocusNode] 来查找策略的函数，如果没有适用的策略会返回空值。

## 实例属性

### child

该 [FocusTraversalGroup] 的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### descendantsAreFocusable

{@macro flutter.widgets.Focus.descendantsAreFocusable}

### descendantsAreTraversable

{@macro flutter.widgets.Focus.descendantsAreTraversable}

### onFocusNodeCreated

当该组件的 [FocusNode] 创建完成时调用。

### parentNode

在为该组的 [FocusNode] 重新指定父节点时使用的可选父节点。

如果为空值，则使用外层的 [FocusScope] 作为父节点，这与组件树保持一致，通常也是所需的行为。

设置该属性会将该组（以及其下方的焦点子树）附加到给定节点，而不是外层的 [FocusScope]，这在需要让某个子树的焦点独立于周围焦点树时很有用（例如，让每个 [View] 各自形成独立的焦点根节点）。

默认为空值。

### policy

使用键盘遍历焦点节点时，用于将焦点从一个节点移动到另一个节点的策略。

如果未指定，则使用 [ReadingOrderTraversalPolicy] 按阅读顺序遍历。

另请参阅：

- [FocusTraversalPolicy]：用于施加遍历顺序策略的 API。
- [WidgetOrderTraversalPolicy]：按节点被添加到组件树的顺序进行遍历的策略。
- [ReadingOrderTraversalPolicy]：按组件树中定义的阅读顺序、再自上而下进行遍历的策略。
