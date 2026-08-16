---
title: FocusNode
slug: FocusNode-class
---

一个可供有状态组件用来获取键盘焦点并处理键盘事件的对象。

_请参阅 [Focus] 和 [FocusScope] 组件，它们分别是管理各自 [FocusNode] 和 [FocusScopeNode] 的实用组件。如果它们不适用，可以直接管理 [FocusNode]，但这种做法很少见。_

[FocusNode] 是持久性对象，构成了一棵*焦点树*，表示组件层级结构中对焦点感兴趣的组件。如果需要从某个 [Focus] 组件的祖先传入焦点节点、以便从祖先处控制子组件的焦点，那么可能需要创建一个焦点节点；如果没有使用组件子系统，或者 [Focus] 和 [FocusScope] 组件提供的控制力不够，组件也可能需要自行承载一个焦点节点。

[FocusNode] 被组织为若干*作用域*（参见 [FocusScopeNode]），构成把遍历限制在一组节点内的子树。在一个作用域内，系统会记住最近获得过焦点的节点；如果某个节点获得焦点后又失去焦点，之前的那个节点会再次获得焦点。

可以使用 [parent]、[children]、[ancestors] 和 [descendants] 访问器遍历焦点节点的层级结构。

[FocusNode] 是 [ChangeNotifier]，因此可以注册一个监听器，在焦点发生变化时收到通知。当 [skipTraversal]、[canRequestFocus]、[descendantsAreFocusable] 和 [descendantsAreTraversable] 属性更新时，监听器同样会收到通知。如果正在使用 [Focus] 和 [FocusScope] 组件来管理节点，建议改为通过调用 [Focus.of] 或 [FocusScope.of] 建立对它们的 [InheritedWidget] 依赖。[FocusNode.hasFocus] 也可用于建立类似的依赖，尤其是在只需要在构建时判断组件是否获得焦点的情况下。

要在调试控制台中查看焦点树，请调用 [debugDumpFocusTree]。要以字符串形式获取焦点树，请调用 [debugDescribeFocusTree]。

{@template flutter.widgets.FocusNode.lifecycle}

## 生命周期

[FocusNode]/[FocusScopeNode] 的生命周期涉及若干参与方：它们由其*所有者*（owner）创建和销毁；由其*宿主*（host，必须由某个 [StatefulWidget] 的 [State] 所拥有）通过 [FocusAttachment] 进行附加、分离和重新设置父节点；并由 [FocusManager] 进行管理。[FocusNode] API 的不同部分分别面向这些不同的参与方。

[FocusNode]（以及由此衍生的 [FocusScopeNode]）是持久性对象，构成*焦点树*的一部分，是组件层级结构中对接收键盘事件感兴趣的组件的一种稀疏表示。它们必须像其他持久性状态一样被管理，这通常由拥有该节点的 [StatefulWidget] 来完成。拥有某个焦点作用域节点的有状态组件，必须在其 [State.dispose] 方法中调用 [dispose]。

[FocusNode] 一旦创建，就必须通过一个 [FocusAttachment] 对象附加到组件树上。此附加操作是通过调用 [attach] 完成的，通常在 [State.initState] 方法中进行。如果宿主组件被更新为使用不同的焦点节点，那么需要在对之前的 [FocusAttachment] 调用 [FocusAttachment.detach] 之后，在 [State.didUpdateWidget] 中附加更新后的节点。

由于 [FocusNode] 构成了组件树的一种稀疏表示，因此每当组件树被重建时都必须对其进行更新。这是通过调用 [FocusAttachment.reparent] 完成的，通常在代表焦点区域的组件的 [State.build] 或 [State.didChangeDependencies] 方法中进行，以便跟踪分配给 [FocusScopeNode] 的 [BuildContext]（该 context 用于获取 [RenderObject]，从而可以确定焦点区域的几何形状）。

每次调用 [State.build] 都创建一个新的 [FocusNode]，会导致组件每次被构建时都丢失焦点，这通常不是所期望的行为（如果确实希望失去焦点，请调用 [unfocus]）。

如果像通常情况那样，宿主 [StatefulWidget] 同时也是该焦点节点的所有者，那么它也会在其 [State.dispose] 中调用 [dispose]（在这种情况下可以跳过 [FocusAttachment.detach]，因为 dispose 会自动完成分离）。如果焦点节点由另一个对象拥有，那么该对象必须在节点使用完毕后调用 [dispose]。
{@endtemplate}

{@template flutter.widgets.FocusNode.keyEvents}

## 按键事件传播

[FocusManager] 从 [HardwareKeyboard] 接收按键事件，并将其传递给已获得焦点的节点。它会先从拥有主焦点的节点开始，调用该节点的 [onKeyEvent] 回调。如果该回调返回 [KeyEventResult.ignored]，表示它没有处理该事件，[FocusManager] 就会移动到该节点的父节点，并调用其 [onKeyEvent]。如果那个 [onKeyEvent] 返回 [KeyEventResult.handled]，就会停止事件的继续传播。如果一直传播到根 [FocusScopeNode]（即 [FocusManager.rootScope]），该事件就会被丢弃。
{@endtemplate}

## 焦点遍历

_遍历_（traversal）一词，有时也称为*Tab 遍历*，指的是按特定顺序把焦点从一个组件移动到下一个组件（有时也称为*Tab 顺序*，因为 TAB 键通常被绑定到移动到下一个组件这一操作上）。

要把焦点赋予界面中逻辑上的*下一个*或*上一个*组件，请调用 [nextFocus] 或 [previousFocus] 方法。要把焦点赋予某个特定方向上的组件，请调用 [focusInDirection] 方法。

关于什么是*下一个*或*上一个*组件、或者某个特定方向上的组件，其判定策略由当前生效的 [FocusTraversalPolicy] 决定。

当前生效的策略是通过在组件层级结构中向上查找 [FocusTraversalGroup] 组件、并从中获取焦点遍历策略来确定的。不同的焦点节点可以继承不同的策略，因此根据使用场景，应用的一部分可以按预定义的顺序进行遍历（使用 [OrderedTraversalPolicy]），另一部分则可以按阅读顺序进行遍历（使用 [ReadingOrderTraversalPolicy]）。

预定义的策略包括 [WidgetOrderTraversalPolicy]、[ReadingOrderTraversalPolicy]、[OrderedTraversalPolicy] 和 [DirectionalFocusTraversalPolicyMixin]，但也可以在这些策略的基础上构建自定义策略。更多信息请参阅 [FocusTraversalPolicy]。

{@tool dartpad}
本示例展示了在不使用 [Focus] 或 [FocusScope] 组件的情况下，应如何管理一个 FocusNode。使用 [Focus] 和 [FocusScope] 组件的类似示例，请参阅 [Focus] 组件。

** See code in examples/api/lib/widgets/focus_manager/focus_node.0.dart **
{@end-tool}

另请参阅：

- [Focus]：一个管理 [FocusNode] 并为其后代组件提供焦点信息和相关操作访问权限的组件。
- [FocusTraversalGroup]：一个用于把组件子树归为一组并配置其焦点遍历策略的组件。
- [FocusManager]：一个管理主焦点、并把按键事件分发给已获得焦点节点的单例。
- [FocusTraversalPolicy]：一个用于确定如何把焦点移动到其他节点的类。

## 构造函数

### new

```dart
FocusNode({
  String? debugLabel,
  FocusOnKeyCallback? onKey,
  FocusOnKeyEventCallback? onKeyEvent,
  bool skipTraversal = false,
  bool canRequestFocus = true,
  bool descendantsAreFocusable = true,
  bool descendantsAreTraversable = true,
})
```

创建一个焦点节点。

[debugLabel] 在发布构建中会被忽略。

要接收此节点获得焦点时的按键事件，请为 `onKeyEvent` 传入一个监听器。

## 实例属性

### ancestors

无设置方法
遍历此节点祖先的一个 [Iterable]。

从父节点开始，依次遍历此节点越来越远的祖先，直到根 [FocusScopeNode]（[FocusManager.rootScope]）为止。

### canRequestFocus

无设置方法
如果为 true，此焦点节点可以请求主焦点。

默认为 true。如果希望在对此节点调用 [requestFocus] 时不产生任何效果，请将其设为 false。

如果在某个 [FocusScopeNode] 上设为 false，会导致该作用域节点的所有子节点都无法获得焦点。

如果在某个 [FocusNode] 上设为 false，不会影响其子节点的可获焦性。

如果此节点是拥有主焦点的某个节点的祖先，[hasFocus] 成员仍可能返回 true。

这与 [skipTraversal] 不同：[skipTraversal] 仍然允许该节点获得焦点，只是不能通过 [FocusTraversalPolicy] 遍历到它。

把 [canRequestFocus] 设为 false，也意味着该节点在遍历时会被跳过。

另请参阅：

- [FocusTraversalGroup]：一个用于把组件子树归为一组并配置其焦点遍历策略的组件。
- [FocusTraversalPolicy]：一个可以被继承以描述遍历策略的类。

### children

无设置方法
遍历此节点子节点的一个迭代器。

### context

无设置方法
提供给 [attach] 的 context。

这通常是正在获得焦点的组件的 context，用于确定该组件的边界。

### debugLabel

无设置方法
用于诊断输出的调试标签。

在发布构建中始终返回 null。

### descendants

无设置方法
以深度优先顺序遍历此节点之下所有子孙层级的一个 [Iterable]。

### descendantsAreFocusable

无设置方法
如果为 false，会禁用此节点所有后代的焦点能力。

默认为 true。不影响此节点本身的可获焦性：如需控制这一点，请使用 [canRequestFocus]。

如果在设为 false 时有任何后代处于获得焦点的状态，它们会失去焦点。当 [descendantsAreFocusable] 重新设为 true 时，它们不会被自动重新聚焦，不过它们将重新能够接受焦点。

不会影响后代节点上 [canRequestFocus] 的值。

如果在此值改变时某个后代节点失去了焦点，焦点会移动到包裹此节点的作用域。

另请参阅：

- [ExcludeFocus]：一个使用此属性有条件地为某个子树排除焦点的组件。
- [descendantsAreTraversable]：使此组件的后代无法被遍历。
- [ExcludeFocusTraversal]：一个有条件地为某个子树排除焦点遍历的组件。
- [Focus]：一个把此设置作为参数暴露出来的组件。
- [FocusTraversalGroup]：一个用于把组件子树归为一组并配置其焦点遍历策略的组件，它同样拥有一个 `descendantsAreFocusable` 参数，用于阻止其子组件获得焦点。

### descendantsAreTraversable

无设置方法
如果为 false，会告知焦点遍历策略在遍历算法中跳过此节点的所有后代。

默认为 true。不影响此节点本身的焦点遍历：如需控制这一点，请使用 [skipTraversal]。

不会影响后代节点上 [FocusNode.skipTraversal] 的值。不影响后代的可获焦性。

另请参阅：

- [ExcludeFocusTraversal]：一个使用此属性有条件地为某个子树排除焦点遍历的组件。
- [descendantsAreFocusable]：使此组件的后代无法获得焦点。
- [ExcludeFocus]：一个有条件地为某个子树排除焦点的组件。
- [FocusTraversalGroup]：一个用于把组件子树归为一组并配置其焦点遍历策略的组件，它同样拥有一个 `descendantsAreFocusable` 参数，用于阻止其子组件获得焦点。

### enclosingScope

无设置方法
返回此节点之上最近的包裹作用域节点；如果该节点尚未被添加到焦点树中，则返回 null。

如果此节点本身就是一个作用域，此方法只会返回该作用域的祖先。

如需从此节点本身（而不是其之上）开始查找，请使用 [nearestScope]。

### hasFocus

无设置方法
此节点是否拥有输入焦点。

当 [FocusNode] 是某个 [hasPrimaryFocus] 返回 true 的节点的祖先，或者它本身就拥有主焦点时，该节点即拥有焦点。

[hasFocus] 访问器与 [hasPrimaryFocus] 的区别在于：只要节点位于焦点链的任意位置，[hasFocus] 就为 true；而 [hasPrimaryFocus] 必须是位于该链末端的节点才会返回 true。

如果某个节点的所有已获得焦点的后代都没有从其 [onKey] 处理器返回 true，那么 [hasFocus] 返回 true 的节点将接收按键事件。

此对象是 [ChangeNotifier]，每当此值发生变化时，都会通知通过 [addListener] 注册的 [Listenable] 监听器。

另请参阅：

- [Focus.isAt]：一个静态方法，返回最近的祖先 [Focus] 组件的焦点节点的焦点状态。

### hasPrimaryFocus

无设置方法
如果此节点当前拥有应用范围内的输入焦点，则返回 true。

当某个 [FocusNode] 在其最近的祖先 [FocusScopeNode] 中获得焦点，并且其所有祖先节点的 [hasFocus] 都为 true，而其后代节点均不满足此条件时，该 [FocusNode] 即拥有主焦点。

这与 [hasFocus] 不同：只要节点位于焦点链的任意位置，[hasFocus] 就为 true，而这里节点必须位于链的末端才会返回 true。

[hasPrimaryFocus] 返回 true 的节点，将是第一个通过其 [onKey] 处理器接收按键事件的节点。

此对象每当此值发生变化时都会通知其监听器。

### highlightMode

无设置方法
返回此节点当前生效的 [FocusHighlightMode]。

### nearestScope

无设置方法
返回此节点之上（包括此节点本身，如果它就是一个作用域）最近的包裹作用域节点。

如果找不到作用域，返回 null。

如需只在此节点之上查找作用域，请使用 [enclosingScope]。

### offset

无设置方法
以逻辑单位返回附加组件的 [RenderObject] 左上角的全局偏移量。

Offset 是经过变换的组件在全局坐标系中的偏移量。

### onKey

当此焦点节点在获得焦点期间（即 [hasFocus] 返回 true 时）收到按键事件时调用。

此属性已被弃用，未来将被移除。请改用 [onKeyEvent]。

这是一个基于 [RawKeyEvent] 的遗留 API，未来会被弃用。建议改用 [onKeyEvent]。

{@macro flutter.widgets.FocusNode.keyEvents}

### onKeyEvent

当此焦点节点在获得焦点期间（即 [hasFocus] 返回 true 时）收到按键事件时调用。

{@macro flutter.widgets.FocusNode.keyEvents}

### parent

无设置方法
返回此对象的父节点。

除根 [FocusScopeNode]（[FocusManager.rootScope]）外，所有节点在被添加到焦点树时都会被赋予一个父节点，这一操作是通过 [FocusAttachment.reparent] 完成的。

### rect

无设置方法
以逻辑单位返回附加组件的 [RenderObject] 的全局矩形范围。

Rect 是经过变换的组件在全局坐标系中的矩形范围。

### size

无设置方法
以逻辑单位返回附加组件的 [RenderObject] 的大小。

Size 是经过变换的组件在全局坐标系中的大小。

### skipTraversal

无设置方法
如果为 true，会告知焦点遍历策略在遍历算法中跳过此节点。

这可用于把可获得焦点、但不参与遍历的节点放入焦点树中，使其能作为焦点链的一部分接收按键事件，但不会通过焦点遍历被到达。

这与 [canRequestFocus] 不同：它只意味着无法通过遍历到达该节点，不意味着该节点无法获得焦点。它仍然可以被显式聚焦。

### traversalChildren

无设置方法
遍历允许被 [FocusTraversalPolicy] 遍历到的子节点的一个迭代器。

返回此节点中可获得焦点、可被遍历的子节点列表，无论此焦点节点本身的这些设置如何。如果 [descendantsAreFocusable] 为 false，则返回一个空的可迭代对象。

另请参阅

- [traversalDescendants]：遍历该节点的所有后代，而不仅仅是直接子节点。

### traversalDescendants

无设置方法
返回所有未设置 [skipTraversal] 标志、且设置了 [canRequestFocus] 标志的后代。

## 实例方法

### attach

```dart
FocusAttachment attach(
  BuildContext? context, {
  FocusOnKeyEventCallback? onKeyEvent,
  @Deprecated(
    'Use onKeyEvent instead. '
    'This feature was deprecated after v3.18.0-2.0.pre.',
  )
  FocusOnKeyCallback? onKey,
})
```

由*宿主* [StatefulWidget] 调用，用于把某个 [FocusNode] 附加到组件树上。

要把某个 [FocusNode] 附加到组件树上，请调用 [attach]，通常在 [StatefulWidget] 的 [State.initState] 方法中进行。

如果宿主组件中的焦点节点被替换，就需要附加新的节点。应先对旧节点调用 [FocusAttachment.detach]，再对新节点调用 [attach]。这通常发生在 [State.didUpdateWidget] 方法中。

要接收此节点获得焦点时的按键事件，请为 `onKeyEvent` 传入一个监听器。

### consumeKeyboardToken

```dart
bool consumeKeyboardToken()
```

如果此焦点节点持有键盘令牌，则将其移除。

这一机制有助于区分某个输入控件是默认获得焦点，还是由于用户的显式操作而获得焦点。

当某个焦点节点请求焦点时（通过 [FocusScopeNode.requestFocus] 或 [FocusScopeNode.autofocus]），如果它尚未持有键盘令牌，就会获得一个。之后，当该焦点节点获得焦点时，管理 [TextInputConnection] 的组件只有在成功从该焦点节点消费掉键盘令牌之后，才应显示键盘（即调用 [TextInputConnection.show]）。

如果此方法成功消费了键盘令牌，返回 true。

### focusInDirection

```dart
bool focusInDirection(TraversalDirection direction)
```

通过调用 [FocusTraversalPolicy.inDirection] 方法，请求把焦点移动到给定方向上最近的焦点节点。

如果成功找到节点并请求了焦点，返回 true。

### nextFocus

```dart
bool nextFocus()
```

通过调用 [FocusTraversalPolicy.next] 方法，请求把焦点移动到下一个焦点节点。

如果成功找到节点并请求了焦点，返回 true。

### previousFocus

```dart
bool previousFocus()
```

通过调用 [FocusTraversalPolicy.previous] 方法，请求把焦点移动到上一个焦点节点。

如果成功找到节点并请求了焦点，返回 true。

### requestFocus

```dart
void requestFocus([FocusNode? node])
```

为此节点，或为提供的 [node]（这同时也会使其 [ancestors] 获得焦点）请求主焦点。

如果调用时未提供节点，则为此节点请求焦点。如果该节点尚未被添加到焦点树中，则会推迟该焦点请求，直到它被添加为止，从而让新创建的组件在被添加后能立即请求焦点。

如果给定的 [node] 尚不属于焦点树的一部分，此方法会先把 [node] 添加为此节点的子节点，然后再请求焦点。

如果给定的 [node] 是一个 [FocusScopeNode]，且该焦点作用域节点的 [FocusScopeNode.focusedChild] 不为 null，则会为该已获焦子节点请求焦点。这一过程是递归的，会持续进行，直到遇到某个 focusedChild 为 null 的焦点作用域节点，或者找到一个普通（非作用域）的 [FocusNode] 为止。

该节点会在一个微任务中收到已获得主焦点的通知，因此通知可能比请求延迟最多一帧。

### unfocus

```dart
void unfocus({
  UnfocusDisposition disposition = UnfocusDisposition.scope,
})
```

通过把主焦点移动到另一个节点，取消此节点上的焦点。

此方法会取消某个拥有主焦点的节点的焦点，取消任何尚未完成的聚焦请求，同时根据 `disposition` 把主焦点设置到另一个节点上。

无论此节点是否曾经请求过焦点，调用此方法都是安全的。如果此节点没有焦点或主焦点，则不会有任何效果。

`disposition` 参数决定了此节点失去焦点后，哪个节点会获得主焦点。

如果 `disposition` 设为 [UnfocusDisposition.scope]（默认值），那么包裹作用域中先前获得焦点的节点历史记录会被清空，主焦点会被移动到最近的、已启用焦点的包裹作用域祖先，而忽略该作用域的 [FocusScopeNode.focusedChild]。

如果 `disposition` 设为 [UnfocusDisposition.previouslyFocusedChild]，那么此节点会从 [enclosingScope] 中先前获得焦点的节点列表中移除，焦点会被移动到 [enclosingScope] 中先前获得焦点的节点——如果该节点本身也是一个作用域，就会继续查找其已获焦子节点，如此往复，直到找到一个叶子焦点节点为止。如果不存在先前获得焦点的子节点，那么该作用域本身将获得焦点，就如同指定了 [UnfocusDisposition.scope] 一样。

如果希望此节点失去焦点，并让焦点移动到包裹的 [FocusTraversalGroup] 中的下一个或上一个节点，请调用 [nextFocus] 或 [previousFocus]，而不是调用 [unfocus]。

{@tool dartpad}
本示例展示了 [unfocus] 的不同 [UnfocusDisposition] 取值之间的差异。

尝试通过选中四个文本框来为它们设置焦点，然后选择"UNFOCUS"，观察当前的 [FocusManager.primaryFocus] 被取消焦点时会发生什么。

取消焦点后尝试按下 TAB 键，观察下一个被选中的组件是哪一个。

** See code in examples/api/lib/widgets/focus_manager/focus_node.unfocus.0.dart **
{@end-tool}
