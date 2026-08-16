---
title: Focus
slug: Focus-class
---

一个管理 [FocusNode] 的组件,使键盘焦点可以赋予该组件及其后代。

{@youtube 560 315 https://www.youtube.com/watch?v=JCDfh5bs1xc}

当获得或失去焦点时,会调用 [onFocusChange]。

对于键盘事件,如果此组件的 [focusNode] 上 [FocusNode.hasFocus] 为 true,则会调用 [onKey] 和 [onKeyEvent],除非某个已获得焦点的后代的 [onKey] 或 [onKeyEvent] 回调在调用时返回了 [KeyEventResult.handled]。

此组件不提供任何表明焦点已改变的视觉指示。任何所需的视觉变化都应在调用 [onFocusChange] 时进行。

要访问最近的祖先 [Focus] 组件的 [FocusNode] 并建立一种关系,使焦点改变时重建该组件,可使用 [Focus.of] 和 [FocusScope.of] 静态方法。

要访问最近的 [Focus] 组件的焦点状态,可在 build 方法中使用 [FocusNode.hasFocus],这也会在调用组件与 [Focus] 组件之间建立一种关系,使焦点改变时重建调用组件。

管理 [FocusNode] 意味着管理它的生命周期、监听焦点变化,并在需要时对其重新设定父节点,以使焦点层级与组件层级保持同步。此组件为你完成了所有这些工作。如果不使用 [Focus] 组件而需要自行完成这些工作,请参阅 [FocusNode] 以了解节点管理具体涉及哪些内容的更多信息。

如果使用 [Focus] 的默认构造函数,则此组件会在 [Focus] 组件每次更新时,用 [FocusNode.onKey]、[FocusNode.onKeyEvent]、[FocusNode.skipTraversal]、[FocusNode.canRequestFocus] 和 [FocusNode.descendantsAreFocusable] 的值覆盖给定 [focusNode] 的相应值,以此管理该节点。

如果改为使用 [Focus.withExternalFocusNode],则 [onKey]、[onKeyEvent]、[skipTraversal]、[canRequestFocus] 和 [descendantsAreFocusable] 返回的值将是外部焦点节点中的值,并且在组件更新时不会覆盖外部焦点节点的值。

要将一个节点子树收集到一个限制焦点遍历范围的独占组中,可使用 [FocusScope]。要将一个节点子树收集到一个具有特定遍历顺序、但允许遍历跳出该组的组中,可使用 [FocusTraversalGroup]。

要移动焦点,可通过 [of] 方法获取 [FocusNode],再使用 [FocusNode] 上的方法。例如,要将焦点移动到焦点遍历顺序中的下一个节点,可调用 `Focus.of(context).nextFocus()`。要取消组件的焦点,可调用 `Focus.of(context).unfocus()`。

{@tool dartpad}
此示例展示了如何使用 [Focus] 和 [FocusScope] 组件管理焦点。有关不使用 [Focus] 或 [FocusScope] 的类似示例,请参阅 [FocusNode]。

** See code in examples/api/lib/widgets/focus_scope/focus.0.dart **
{@end-tool}

{@tool dartpad}
此示例展示了如何将另一个组件包裹在 [Focus] 组件中使其可获得焦点。它包裹了一个 [Container],并在其被设为 [FocusManager.primaryFocus] 时改变该容器的颜色。

如果你还想处理组件上的鼠标悬停和/或键盘操作,可考虑使用 [FocusableActionDetector],它组合了多个不同的组件以提供这些能力。

** See code in examples/api/lib/widgets/focus_scope/focus.1.dart **
{@end-tool}

{@tool dartpad}
此示例展示了如何在一个新创建的组件被创建后立即使其获得焦点。

焦点节点实际获得焦点要等到它请求焦点所在的那一帧绘制完成之后,因此对尚未加入焦点树的节点调用 [FocusNode.requestFocus] 是可以的。

** See code in examples/api/lib/widgets/focus_scope/focus.2.dart **
{@end-tool}

另请参阅：

- [FocusNode],它表示焦点层级中的一个节点,[FocusNode] 的 API 文档中详细说明了它在整个焦点系统中的作用。
- [FocusScope],一个使用 [FocusScopeNode] 管理一组可获得焦点组件的组件。
- [FocusScopeNode],一个将焦点节点收集到一个组中以供遍历的节点。
- [FocusManager],一个管理主焦点并将按键事件分发给已获得焦点节点的单例。
- [FocusTraversalPolicy],一个用于确定如何将焦点移动到其他节点的对象。
- [FocusTraversalGroup],一个将组件分组,并对其组件层级下方的 [Focus] 节点施加遍历策略的组件。

## 构造函数

### new

```dart
const Focus({
  Key? key,
  required Widget child,
  FocusNode? focusNode,
  FocusNode? parentNode,
  bool autofocus = false,
  ValueChanged<bool>? onFocusChange,
  FocusOnKeyEventCallback? onKeyEvent,
  @Deprecated(
    'Use onKeyEvent instead. '
    'This feature was deprecated after v3.18.0-2.0.pre.',
  )
  FocusOnKeyCallback? onKey,
  bool? canRequestFocus,
  bool? skipTraversal,
  bool? descendantsAreFocusable,
  bool? descendantsAreTraversable,
  bool includeSemantics = true,
  String? debugLabel,
})
```

创建一个管理 [FocusNode] 的组件。

### withExternalFocusNode

```dart
const Focus.withExternalFocusNode({
  Key? key,
  required Widget child,
  required FocusNode focusNode,
  FocusNode? parentNode,
  bool autofocus,
  ValueChanged<bool>? onFocusChange,
  bool includeSemantics,
})
```

创建一个 Focus 组件,该组件使用给定的 [focusNode] 作为节点上属性的真实来源,而不是使用此组件自身的属性。

## 静态方法

### isAt

```dart
bool isAt(BuildContext context)
```

如果最近的封闭 [Focus] 组件的节点已获得焦点,则返回 true。

这是一个便捷方法,使 build 方法可以写作 `Focus.isAt(context)`,以获取组件层级中最近的 [Focus] 当前是否拥有输入焦点。

如果在到达最近的 [FocusScope] 之前没有找到 [Focus] 组件,或者到达焦点树的根仍未找到 [Focus] 组件,则返回 false。

调用此函数会建立一种依赖关系,使焦点改变时重建给定的 context。

### maybeOf

```dart
FocusNode? maybeOf(
  BuildContext context, {
  bool scopeOk = false,
  bool createDependency = true,
})
```

返回最紧密包围给定 [BuildContext] 的 [Focus] 的 [focusNode]。

如果在到达最近的 [FocusScope] 组件之前没有找到 [Focus] 节点,或者作用域内没有 [Focus] 组件,则此方法将返回 null。

{@template flutter.widgets.focus_scope.Focus.maybeOf}
如果 `createDependency` 为 true(默认值),调用此函数会建立一种依赖关系,使焦点节点获得或失去焦点时重建给定的 context。
{@endtemplate}

另请参阅：

- [of],与此函数类似,但如果没有找到 [Focus] 节点,会抛出异常而不是返回 null。

### of

```dart
FocusNode of(
  BuildContext context, {
  bool scopeOk = false,
  bool createDependency = true,
})
```

返回最紧密包围给定 [BuildContext] 的 [Focus] 的 [focusNode]。

如果在到达最近的 [FocusScope] 组件之前没有找到 [Focus] 节点,或者 context 中没有 [Focus] 组件,则此方法将抛出异常。

{@macro flutter.widgets.focus_scope.Focus.maybeOf}

另请参阅：

- [maybeOf],与此函数类似,但如果没有找到 [Focus] 节点,会返回 null 而不是抛出异常。

## 实例属性

### autofocus

{@template flutter.widgets.Focus.autofocus}
如果为 true,当其所在作用域中没有其他节点获得焦点时,该组件将被选为初始焦点。

理想情况下,每个 [FocusScope] 中只有一个组件设置了 autofocus。如果有多个组件设置了 autofocus,则最先添加到树中的组件将获得焦点。

默认为 false。
{@endtemplate}

### canRequestFocus

无 setter
{@template flutter.widgets.Focus.canRequestFocus}
如果为 true,该组件可以请求主焦点。

默认为 true。如果希望在对该组件所管理的 [FocusNode] 调用 [FocusNode.requestFocus] 时什么都不发生,可将其设为 false。这不影响该节点的子节点,如果该节点是主焦点的祖先,[FocusNode.hasFocus] 仍可以返回 true。

这与 [Focus.skipTraversal] 不同,因为 [Focus.skipTraversal] 仍允许组件获得焦点,只是不能通过遍历到达。

将 [FocusNode.canRequestFocus] 设为 false 也意味着该组件在遍历时会被跳过。

另请参阅：

- [FocusTraversalGroup],一个为其后代设置遍历策略的组件。
- [FocusTraversalPolicy],一个可被扩展以描述遍历策略的类。
  {@endtemplate}

### child

此 [Focus] 的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### debugLabel

无 setter
此组件的调试标签。

除了在 [toString] 或 [toStringDeep] 的诊断输出中打印外,不用于其他任何用途。

要获取包含整棵树的字符串,可调用 [debugDescribeFocusTree]。要将其打印到控制台,可调用 [debugDumpFocusTree]。

默认为 null。

### descendantsAreFocusable

无 setter
{@template flutter.widgets.Focus.descendantsAreFocusable}
如果为 false,将使此组件的后代不可获得焦点。

默认为 true。不影响该节点本身(仅影响其后代)的可获焦性：如需控制该节点自身,请使用 [FocusNode.canRequestFocus]。

如果在设置为 false 时有后代正处于焦点状态,它们将失去焦点。当 [descendantsAreFocusable] 再次设为 true 时,它们不会被重新赋予焦点,不过它们将能够再次接受焦点。

不影响后代上 [FocusNode.canRequestFocus] 的值。

如果某个后代节点因该值改变而失去焦点,焦点将移动到包围该节点的作用域。

另请参阅：

- [ExcludeFocus],一个使用此属性有条件地为子树排除焦点的组件。
- [descendantsAreTraversable],它使此组件的后代不可被遍历。
- [ExcludeFocusTraversal],一个有条件地为子树排除焦点遍历的组件。
- [FocusTraversalGroup],一个用于将组件分组并为具有 `descendantsAreFocusable` 参数的组件子树配置焦点遍历策略的组件,以便有条件地阻止子树获得焦点。
  {@endtemplate}

### descendantsAreTraversable

无 setter
{@template flutter.widgets.Focus.descendantsAreTraversable}
如果为 false,将使此组件的后代不可被遍历。

默认为 true。不影响该节点本身(仅影响其后代)的可遍历性：如需控制该节点自身,请使用 [FocusNode.skipTraversal]。

不影响后代上 [FocusNode.skipTraversal] 的值。不影响后代的可获焦性。

另请参阅：

- [ExcludeFocusTraversal],一个使用此属性有条件地为子树排除焦点遍历的组件。
- [descendantsAreFocusable],它使此组件的后代不可获得焦点。
- [ExcludeFocus],一个有条件地为子树排除焦点的组件。
- [FocusTraversalGroup],一个用于将组件分组并为具有 `descendantsAreFocusable` 参数的组件子树配置焦点遍历策略的组件,以便有条件地阻止子树获得焦点。
  {@endtemplate}

### focusNode

{@template flutter.widgets.Focus.focusNode}
一个可选的焦点节点,用作此组件的焦点节点。

如果未提供,则会由此组件自动分配、拥有并管理一个。即使未提供 [focusNode],该组件也是可获得焦点的。如果提供了,给定的 [focusNode] 将由此组件*托管(hosted)*,但不为其所拥有。有关托管和/或拥有分别意味着什么的更多信息,请参阅 [FocusNode]。

如果此组件的某个祖先想要控制该组件何时获得焦点,提供焦点节点有时会很有用。所有者负责在使用完焦点节点后调用其 [FocusNode.dispose],但此组件会在需要时对该节点进行挂接/分离和重新设定父节点。
{@endtemplate}

如果使用 [Focus.withExternalFocusNode] 构造函数,必须提供非空的 [focusNode]。

### includeSemantics

{@template flutter.widgets.Focus.includeSemantics}
在此组件中包含语义信息。

如果为 true,此组件将包含一个表明 [SemanticsProperties.focusable] 和 [SemanticsProperties.focused] 属性的 [Semantics] 节点。

通常不建议将其设为 false,因为这会影响无障碍系统可获取的语义信息。

默认为 true。
{@endtemplate}

### onFocusChange

焦点改变时调用的处理程序。

如果此组件的节点获得焦点,则以 true 调用；如果失去焦点,则以 false 调用。

### onKey

无 setter
当此对象或其某个子级获得焦点时,按下的按键的处理程序。

此属性已废弃,将来会被移除。请改用 [onKeyEvent]。

按键事件首先交给拥有主焦点的 [FocusNode],如果其 [onKey] 方法返回 false,则依次沿焦点层级向上交给每个祖先节点。如果事件到达层级的根,则会被丢弃。

这不是像文本框那样获取文本输入的方式：它不支持输入法编辑器,也普遍不支持软键盘。对于文本输入,请改用支持这些功能的 [TextField]、[EditableText] 或 [CupertinoTextField]。

### onKeyEvent

无 setter
当此对象或其某个子级获得焦点时,按下的按键的处理程序。

按键事件首先交给拥有主焦点的 [FocusNode],如果其 [onKeyEvent] 方法返回 [KeyEventResult.ignored],则依次沿焦点层级向上交给每个祖先节点。如果事件到达层级的根,则会被丢弃。

这不是像文本框那样获取文本输入的方式：它不支持输入法编辑器,也普遍不支持软键盘。对于文本输入,请改用支持这些功能的 [TextField]、[EditableText] 或 [CupertinoTextField]。

### parentNode

在为此 [Focus] 组件重新设定 [focusNode] 的父节点时使用的可选父节点。

如果 [parentNode] 为 null,则使用 [Focus.maybeOf] 在组件树中查找父节点,这通常是所需要的行为,因为如果焦点树的形状与组件树的形状一致,会更容易推理焦点树。

如果焦点树需要具有与组件树不同的形状,可设置此属性。这通常出现在对话框位于 [Overlay](或组件树的其他部分)中的情况,此时出于焦点考虑,应使该 Overlay 中的组件表现得如同给定 [parentNode] 的后代。

默认为 null。

### skipTraversal

无 setter
在焦点节点上设置 [FocusNode.skipTraversal] 标志,使其不会被 [FocusTraversalPolicy] 访问到。

如果某个 [Focus] 组件应作为焦点链的一部分接收按键事件,但不应通过焦点遍历访问到,这有时会很有用。

这与 [FocusNode.canRequestFocus] 不同,因为它只意味着该组件无法通过遍历到达,而不意味着它不能获得焦点。它仍可以被显式地赋予焦点。
