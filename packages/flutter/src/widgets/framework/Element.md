---
title: Element
slug: Element-class
---

在树中某个特定位置实例化的一个 [Widget]。

组件描述了如何配置一棵子树，但由于组件是不可变的，同一个组件可以同时用于配置多棵子树。一个 [Element] 表示某个组件在树中某个具体位置的一次使用。随着时间推移，与给定元素关联的组件可能会发生变化，例如当父组件重建并为此位置创建了一个新组件时。

元素构成一棵树。大多数元素只有唯一一个子元素，但有些组件（例如 [RenderObjectElement] 的子类）可以有多个子元素。

元素拥有以下生命周期：

- 框架通过对将作为元素初始配置的组件调用 [Widget.createElement] 来创建一个元素。
- 框架调用 [mount]，将新创建的元素添加到树中给定父级的给定槽位处。[mount] 方法负责膨胀任何子组件，并在必要时调用 [attachRenderObject] 将任何关联的渲染对象附加到渲染树上。
- 此时，该元素被视为"活动的"（active），可能会出现在屏幕上。
- 在某个时刻，父级可能会决定改变用于配置此元素的组件，例如因为父级带着新状态重建了。发生这种情况时，框架会用新组件调用 [update]。新组件始终会拥有与旧组件相同的 [runtimeType] 和 key。如果父级希望改变树中此位置组件的 [runtimeType] 或 key，可以通过卸载此元素并在此位置膨胀新组件来实现。
- 在某个时刻，某个祖先可能会决定将此元素（或某个中间祖先）从树中移除，具体做法是祖先在自身上调用 [deactivateChild]。停用该中间祖先会将该元素的渲染对象从渲染树中移除，并将此元素添加到 [owner] 的非活动元素列表中，从而导致框架对此元素调用 [deactivate]。
- 此时，该元素被视为"非活动的"（inactive），不会出现在屏幕上。一个元素只能在非活动状态下保留到当前动画帧结束。在动画帧结束时，任何仍处于非活动状态的元素都会被卸载。
- 如果该元素被重新纳入树中（例如，因为它或其某个祖先拥有一个被复用的全局键），框架会将该元素从 [owner] 的非活动元素列表中移除，对该元素调用 [activate]，并将该元素的渲染对象重新附加到渲染树上。（此时，该元素再次被视为"活动的"，可能会出现在屏幕上。）
- 如果该元素在当前动画帧结束前没有被重新纳入树中，框架会对该元素调用 [unmount]。
- 此时，该元素被视为"失效的"（defunct），未来将不会再被纳入树中。

## 构造函数

### new

```dart
Element(Widget widget)
```

创建一个以给定组件作为其配置的元素。

通常由 [Widget.createElement] 的重写实现调用。

## 静态方法

### describeElements

```dart
DiagnosticsNode describeElements(
  String name,
  Iterable<Element> elements,
)
```

返回一份从当前构建上下文到错误报告的 [Element] 列表。

## 实例属性

### buildScope

无设置方法
一个 [BuildScope]，其中的脏 [Element] 只能通过 `context` 参数是此 [BuildScope] 内某个 [Element] 的 [BuildOwner.buildScope] 调用来重建。

通常只有在此 [Element] 已经 [mounted] 时，访问这个 getter 才是安全的。

默认实现返回父级 [Element] 的 [buildScope]，因为在大多数情况下，一旦某个 [Element] 的祖先不再是脏的，该元素就已经准备好重建了。一个值得注意的例外是 [LayoutBuilder] 的子孙，它们在传入的约束条件可用之前不得重建。[LayoutBuilder] 的 [Element] 重写了 [buildScope]，使其任何子孙都无法在传入约束确定之前重建。

如果你选择重写这个 getter 来建立自己的 [BuildScope]，那么要清空该 [BuildScope] 中的脏 [Element]，需要在适当的时候手动用你的 [BuildScope] 的根 [Element] 调用 [BuildOwner.buildScope]，因为 Flutter 框架不会尝试注册或管理自定义的 [BuildScope]。

如果你重写这个 getter，请始终返回同一个 [BuildScope] 实例。不支持在运行时改变这个 getter 返回的值。

[updateChild] 方法会忽略 [buildScope]：如果父级 [Element] 对拥有不同 [BuildScope] 的子元素调用 [updateChild]，该子元素仍然可能会重建。

另请参阅：

- [LayoutBuilder]：一个建立自定义 [BuildScope] 的组件。

### debugIsActive

无设置方法
如果该 Element 处于活动状态，返回 true。

在 profile 和 release 构建中，这个 getter 始终返回 false。有关更多信息，参见 [Element] 的生命周期文档。

### debugIsDefunct

无设置方法
如果该 Element 已失效，返回 true。

在 profile 和 release 构建中，这个 getter 始终返回 false。有关更多信息，参见 [Element] 的生命周期文档。

### depth

无设置方法
一个整数，保证大于其父级（如果有的话）的深度。树根处的元素深度必须大于 0。

### dirty

无设置方法
如果该元素已被标记为需要重建，返回 true。

该元素首次创建时该标志为 true，调用 [markNeedsBuild] 之后也是如此。通常这个标志会在 [performRebuild] 的实现中被重置为 false，但某些元素（例如 [LayoutBuilder] 组件的元素）可能会选择重写 [markNeedsBuild]，使其被调用时不会将 [dirty] 标志设为 `true`。

### owner

重写
无设置方法
管理此元素生命周期的对象。

### renderObject

无设置方法
树中此位置（或其下方）的渲染对象。

如果该对象是 [RenderObjectElement]，则渲染对象就是树中此位置的那一个。否则，这个 getter 会沿树向下遍历，直到找到一个 [RenderObjectElement]。

树中有些位置没有对应的渲染对象。在这种情况下，这个 getter 返回 null。当元素位于 [View] 之外时可能出现这种情况，因为只有以某个 view 为根的元素子树才关联着一棵渲染树。

### renderObjectAttachingChild

无设置方法
返回此 [Element] 的子元素中，会将一个 [RenderObject] 插入到此 Element 祖先中以构建渲染树的那个子元素。

如果此 Element 没有任何需要将 [RenderObject] 附加到此 [Element] 祖先上的子元素，则返回 null。因此 [RenderObjectElement] 会返回 null，因为它的子元素是将其 [RenderObject] 插入到该 [RenderObjectElement] 自身中，而不是插入到该 [RenderObjectElement] 的祖先中。

此外，对于那些承载自己独立渲染树、不扩展祖先渲染树的 [Element]，这个方法也可能返回 null。

### slot

无设置方法
由父级设置的信息，用于定义此子元素在其父级子元素列表中所处的位置。

一个子组件的槽位是在父级调用其 [updateChild] 方法来膨胀该子组件时确定的。关于槽位的更多细节，参见 [RenderObjectElement]。

### widget

重写
无设置方法
此元素的配置。

应避免在 [Element] 的子类型上重写这个字段以提供更具体的组件类型（即 [StatelessElement] 和 [StatelessWidget]）。而应该在需要更具体类型的调用点处进行类型转换。这样可以避免给这个 getter 带来显著的类型转换开销，因为它在构建阶段被框架内部各处频繁访问，而其中大多数场景并不需要更具体的类型信息。

## 实例方法

### activate

```dart
void activate()
```

从"非活动"（inactive）生命周期状态转变为"活动"（active）状态。

当一个此前被停用的元素被重新纳入树中时，框架会调用这个方法。框架不会在元素首次变为活动状态时（即从"初始"生命周期状态转变时）调用这个方法，而是会在那种情况下调用 [mount]。

有关更多信息，参见 [Element] 的生命周期文档。

这个方法的实现应该以调用继承方法开始，即 `super.activate()`。

### attachNotificationTree

```dart
void attachNotificationTree()
```

在 [Element.mount] 和 [Element.activate] 中调用，将此元素注册到通知树中。

暴露这个方法仅仅是为了让 [NotifiableElementMixin] 能够实现。希望响应通知的 [Element] 子类应该改为混入那个 mixin。

另请参阅：

- [NotificationListener]：一个允许监听通知的组件。

### attachRenderObject

```dart
void attachRenderObject(Object? newSlot)
```

将 [renderObject] 添加到渲染树中 `newSlot` 指定的位置。

这个函数的默认实现会对每个子元素递归调用 [attachRenderObject]。[RenderObjectElement.attachRenderObject] 的重写实现完成了将 [renderObject] 添加到渲染树中的实际工作。

`newSlot` 参数指定了此元素 [slot] 的新值。

### deactivate

```dart
void deactivate()
```

从"活动"（active）生命周期状态转变为"非活动"（inactive）状态。

当一个此前活动的元素被移到非活动元素列表中时，框架会调用这个方法。处于非活动状态期间，该元素不会出现在屏幕上。一个元素只能在非活动状态下保留到当前动画帧结束。在动画帧结束时，如果该元素还没有被重新激活，框架就会卸载该元素。

在重建组件子树时如果发生未捕获的异常，框架也会对出问题的子树调用这个方法，以确保组件树保持相对一致的状态。这类子树的停用只是尽力而为，停用过程中抛出的错误不会被重新抛出。

这个方法会被 [deactivateChild] 间接调用。

有关更多信息，参见 [Element] 的生命周期文档。

这个方法的实现应该以调用继承方法结尾，即 `super.deactivate()`。

### deactivateChild

```dart
void deactivateChild(Element child)
```

将给定的元素移到非活动元素列表中，并将其渲染对象从渲染树中分离。

这个方法通过将给定元素的渲染对象从渲染树中分离、并将该元素移到非活动元素列表中，来使该元素不再是此元素的子元素。

这个方法会（间接地）对该子元素调用 [deactivate]。

调用者负责将该子元素从其子对象模型中移除。通常 [deactivateChild] 是由元素自身在更新其子对象模型时调用的；不过，在 [GlobalKey] 重新挂接（reparenting）的过程中，新的父级会主动调用旧父级的 [deactivateChild]，并先使用 [forgetChild] 促使旧父级更新其子对象模型。

### debugDeactivated

```dart
void debugDeactivated()
```

在 debug 模式下，在子元素被停用之后调用（参见 [deactivate]）。

这个方法不会在 release 构建中被调用。

### debugExpectsRenderObjectForSlot

```dart
bool debugExpectsRenderObjectForSlot(Object? slot)
```

给定 `slot` 中的子元素（或其某个子孙）是否必须通过对其祖先 [RenderObjectElement] 调用 [RenderObjectElement.insertRenderObjectChild] 来插入一个 [RenderObject]。

这个方法用于在元素树中定义非渲染区域（关于渲染区域和非渲染区域的解释，参见 [WidgetsBinding]）：

预期 [Element] 树的大多数分支最终都会将一个 [RenderObject] 插入到其 [RenderObjectElement] 祖先中以构建渲染树。然而，有一个值得注意的例外：某个 [Element] 可能会预期其某个子槽位的占用者会创建一棵新的独立渲染树，因此不允许将渲染对象插入到现有渲染树中。对于这类元素，针对相关槽位，这个方法必须返回 false，以向该槽位中的子元素表明，它不能对其祖先调用 [RenderObjectElement.insertRenderObjectChild]。

举例来说，支撑 [ViewAnchor] 的元素针对 [ViewAnchor.view] 槽位从这个方法返回 false，以强制要求该槽位由例如 [View] 组件占用，而后者最终会为该 view 引导出一棵独立的渲染树。另一个例子是 [ViewCollection] 组件，出于同样的原因，它对其所有槽位都返回 false。

重写这个方法并不常见，因为像上述这样行为的元素十分罕见。

### debugGetCreatorChain

```dart
String debugGetCreatorChain(int limit)
```

返回一段描述，说明是什么导致创建了此元素。

对调试某个元素的来源很有用。

### debugGetDiagnosticChain

```dart
List<Element> debugGetDiagnosticChain()
```

返回从此元素回溯到树根的父级链条。

对调试展示一棵 Element 树很有用，此时只展开从根到此 Element 路径上的节点。

### debugVisitOnstageChildren

```dart
void debugVisitOnstageChildren(ElementVisitor visitor)
```

对每个被视为"在场"（onstage）的子元素调用参数。

像 [Offstage] 和 [Overlay] 这样的类会重写这个方法，以隐藏它们的子元素。

是否"在场"会影响该元素在测试中使用 Flutter 的 [Finder] 对象时的可发现性。例如，当你指示测试框架点击某个组件时，默认情况下 finder 只会查找在场的元素，而忽略不在场（offstage）的元素。

默认实现会转交给 [visitChildren]，因此会将该元素视为在场。

另请参阅：

- [Offstage] 组件：隐藏其子元素。
- [Finder]：默认会跳过不在场的组件。
- [RenderObject.visitChildrenForSemantics]：与这个方法相对，它专门用于将 UI 的某些部分排除在语义树之外。

### detachRenderObject

```dart
void detachRenderObject()
```

将 [renderObject] 从渲染树中移除。

这个函数的默认实现会对每个子元素递归调用 [detachRenderObject]。[RenderObjectElement.detachRenderObject] 的重写实现完成了将 [renderObject] 从渲染树中移除的实际工作。

这个方法由 [deactivateChild] 调用。

### didChangeDependencies

```dart
void didChangeDependencies()
```

当此元素的某个依赖发生变化时调用。

[dependOnInheritedWidgetOfExactType] 会将此元素注册为依赖于给定类型的继承信息。当树中此位置该类型的信息发生变化时（例如，因为 [InheritedElement] 更新为一个新的 [InheritedWidget]，且 [InheritedWidget.updateShouldNotify] 返回了 true），框架就会调用这个函数来通知此元素该变化。

### doesDependOnInheritedElement

```dart
bool doesDependOnInheritedElement(InheritedElement ancestor)
```

如果之前曾用 [ancestor] 调用过 [dependOnInheritedElement]，返回 `true`。

### forgetChild

```dart
void forgetChild(Element child)
```

将给定的子元素从此元素的子元素列表中移除，为该子元素在元素树的其他地方被复用做准备。

这会更新子对象模型，使得诸如 [visitChildren] 之类的方法不再遍历该子元素。

调用这个方法时，该元素仍然拥有一个有效的父级，且该子元素的 [Element.slot] 值在该父级的上下文中仍然有效。调用这个方法之后，会调用 [deactivateChild] 来切断与此对象的连接。

[update] 负责更新或创建将要替换这个 [child] 的新子元素。

### inflateWidget

```dart
Element inflateWidget(Widget newWidget, Object? newSlot)
```

为给定组件创建一个元素，并将其作为此元素在给定槽位的子元素添加进来。

这个方法通常由 [updateChild] 调用，但也可以由需要对创建元素进行更细粒度控制的子类直接调用。

如果给定的组件拥有一个全局键，且已经存在一个拥有相同全局键组件的元素，那么这个函数会复用那个元素（可能是将其从树中另一个位置嫁接过来，或者从非活动元素列表中重新激活），而不是创建一个新元素。

`newSlot` 参数指定了此元素 [slot] 的新值。

这个函数返回的元素在此时已经完成了挂载，处于"活动"生命周期状态。

### markNeedsBuild

```dart
void markNeedsBuild()
```

将该元素标记为脏，并将其加入下一帧需要重建的全局组件列表中。

由于在一帧内构建同一个元素两次是低效的，应用和组件应该被组织成：只在帧开始之前的事件处理器中标记组件为脏，而不是在构建过程本身中这样做。

### mount

```dart
void mount(Element? parent, Object? newSlot)
```

将此元素添加到树中，位于给定父级的给定槽位处。

当一个新创建的元素首次被添加到树中时，框架会调用这个函数。可以用这个方法来初始化依赖于拥有父级这一前提的状态。不依赖于父级的状态更适合在构造函数中初始化。

这个方法使该元素从"初始"生命周期状态转变为"活动"生命周期状态。

重写这个方法的子类很可能也需要重写 [update]、[visitChildren]、[RenderObjectElement.insertRenderObjectChild]、[RenderObjectElement.moveRenderObjectChild] 和 [RenderObjectElement.removeRenderObjectChild]。

这个方法的实现应该以调用继承方法开始，即 `super.mount(parent, newSlot)`。

### performRebuild

```dart
void performRebuild()
```

使该组件自我更新。

在完成适当的检查之后，由 [rebuild] 调用。

基础实现只清除 [dirty] 标志。

### reassemble

```dart
void reassemble()
```

{@template flutter.widgets.Element.reassemble}
每当应用在调试期间被重新组装（reassemble）时调用，例如在热重载期间。

这个方法应该重新执行任何依赖于全局状态的初始化逻辑，例如从素材包（asset bundle）加载图片（因为该素材包可能已经发生变化）。

这个函数只会在开发期间被调用。在 release 构建中，`ext.flutter.reassemble` 这个 hook 不可用，因此这段代码永远不会执行。

实现者不应该依赖热重载启动之后，热重载源码更新、reassemble 和 build 方法之间的任何执行顺序。有可能某个 [Timer]（例如某个 [Animation]）或附加到该 isolate 的调试会话，会在调用 reassemble _之前_ 就用已重载的代码触发一次构建。依赖 reassemble 在热重载后设置的前置条件的代码，必须能够容忍被乱序调用，例如通过悄悄失效而不是抛出异常来应对。话虽如此，一旦调用了 reassemble，之后至少会调用一次 build。
{@endtemplate}

另请参阅：

- [State.reassemble]
- [BindingBase.reassembleApplication]
- [Image]：使用这个机制重新加载图片。

### rebuild

```dart
void rebuild({bool force = false})
```

使该组件自我更新。在 debug 构建中，还会验证各种不变量。

由 [BuildOwner] 在调用 [BuildOwner.scheduleBuildFor] 将此元素标记为脏之后调用；由 [mount] 在此元素首次构建时调用；由 [update] 在组件发生变化时调用。

这个方法只有在 [dirty] 为 true 时才会重建。要无视 [dirty] 标志强制重建，可以将 `force` 设为 true。从 [update] 中强制重建很方便，因为此时 [dirty] 为 false。

## 何时会发生重建

### 术语

[Widget] 表示 [Element] 的配置。每个 [Element] 都拥有一个组件，通过 [Element.widget] 指定。严格来说用"元素"更准确的场合，也常常使用"组件"这个术语。

虽然一个 [Element] 拥有一个当前的 [Widget]，但随着时间推移，这个组件可能会被其他组件替换。例如，支撑某个 [ColoredBox] 的元素，其组件最初可能是一个 [ColoredBox.color] 为蓝色的 [ColoredBox]，之后又被赋予一个颜色为绿色的新 [ColoredBox]。

在任意特定时刻，同一棵树中的多个 [Element] 可能拥有相同的 [Widget]。例如，同一个绿色的 [ColoredBox] 可能同时在组件树的多个地方被使用，每处都由一个不同的 [Element] 支撑。

### 将元素标记为脏

一个 [Element] 可以在两帧之间被标记为脏。这可能出于多种原因发生，包括以下几种：

- [StatefulWidget] 的 [State] 可以通过调用 [State.setState] 方法，导致其 [Element] 被标记为脏。

- 当某个 [InheritedWidget] 发生变化时，此前订阅过它的子孙会被标记为脏。

- 在热重载期间，每个元素都会被标记为脏（通过 [Element.reassemble]）。

### 重建

脏元素会在下一帧被重建。具体如何重建取决于元素的种类。[StatelessElement] 通过使用其组件的 [StatelessWidget.build] 方法来重建。[StatefulElement] 通过使用其组件所对应 state 的 [State.build] 方法来重建。[RenderObjectElement] 通过更新其 [RenderObject] 来重建。

在很多情况下，重建的最终结果是一个单一的子组件，或者（对于 [MultiChildRenderObjectElement]）一份子组件列表。

这些子组件会被用来更新该元素子元素（或多个子元素）的 [widget] 属性。如果新的 [Widget] 拥有相同的 [Type] 和 [Key]，就会被视为对应某个现有的 [Element]。（对于 [MultiChildRenderObjectElement]，即使组件顺序发生变化，框架也会花一定功夫来跟踪组件；参见 [RenderObjectElement.updateChildren]。）

如果没有对应的先前子元素，就会创建一个新的 [Element]（通过 [Widget.createElement]）；然后这个元素本身也会被递归地构建。

如果之前有一个子元素，但本次构建没有提供对应的子元素来更新它，那么旧的子元素就会被丢弃（或者，在涉及 [GlobalKey] 重新挂接的情况下，在元素树的其他地方被复用）。

不过，最常见的情况是存在对应的先前子元素。这种情况的处理方式是要求该子 [Element] 用新的子 [Widget] 来更新自身。对于 [StatefulElement] 来说，这正是触发 [State.didUpdateWidget] 的原因。

### 不发生重建

在要求一个 [Element] 用新的 [Widget] 更新自身之前，会先用 `operator ==` 比较新旧对象。

一般来说，这等价于使用 [identical] 进行比较，以判断这两个对象是否事实上是完全相同的实例。如果是，并且该元素没有因为其他原因已经被标记为脏，那么该元素就会跳过自我更新，因为它可以确定地判断出更新自身或其子孙不会带来任何价值。

强烈建议避免在 [Widget] 对象上重写 `operator ==`。虽然这样做看起来似乎能提升性能，但实际上，对于非叶子组件，这会导致 O(N²) 的行为。这是因为比较过程必然要包括比较子组件，如果这些子组件也实现了 `operator ==`，最终就会导致对整棵组件树的一次完整遍历……而这在树的每一层都会重复一次。实际上，直接重建反而更廉价。（此外，如果应用中使用的 _任何_ [Widget] 子类实现了 `operator ==`，编译器就无法在任何地方内联这个比较操作，因为它必须将该调用视为虚方法调用，以防该实例恰好是一个重写了该运算符的实例。）

相反，避免不必要重建的最佳方式，是缓存从 [State.build] 返回的组件，这样每一帧都会使用相同的组件，直到它们真正发生变化为止。有几种机制可以促成这一点：例如，`const` 组件就是一种自动缓存的形式（如果一个组件是用 `const` 关键字构造的，那么每次以相同参数构造它时都会返回同一个实例）。

另一个例子是 [AnimatedBuilder.child] 属性，它让子树中不参与动画的部分保持静态，即使 [AnimatedBuilder.builder] 回调重新创建了其他组件。

### toStringShort

```dart
String toStringShort()
```

重写
关于此元素的简短文字描述。

### unmount

```dart
void unmount()
```

从"非活动"（inactive）生命周期状态转变为"失效"（defunct）状态。

当框架确定一个非活动元素永远不会被重新激活时调用。在每个动画帧结束时，框架会对所有仍处于非活动状态的元素调用 [unmount]，从而防止非活动元素保持非活动状态超过一个动画帧。

调用这个函数之后，该元素将不会再被纳入树中。

此时应该释放该元素持有的任何资源。例如，[RenderObjectElement.unmount] 会调用 [RenderObject.dispose]，并将其对渲染对象的引用置空。

有关更多信息，参见 [Element] 的生命周期文档。

这个方法的实现应该以调用继承方法结尾，即 `super.unmount()`。

### update

```dart
void update(covariant Widget newWidget)
```

改变用于配置此元素的组件。

当父级希望使用另一个组件来配置此元素时，框架会调用这个函数。可以保证新组件与旧组件拥有相同的 [runtimeType]。

这个函数只会在"活动"生命周期状态下被调用。

### updateChild

```dart
Element? updateChild(
  Element? child,
  Widget? newWidget,
  Object? newSlot,
)
```

用给定的新配置更新给定的子元素。

这个方法是组件系统的核心。每次需要根据更新后的配置添加、更新或移除某个子元素时都会调用它。

`newSlot` 参数指定了此元素 [slot] 的新值。

如果 `child` 为 null，而 `newWidget` 不为 null，那么我们就有了一个新的子元素，需要为其创建一个以 `newWidget` 配置的 [Element]。

如果 `newWidget` 为 null，而 `child` 不为 null，那么我们就需要移除它，因为它已经没有配置了。

如果两者都不为 null，那么我们就需要将 `child` 的配置更新为由 `newWidget` 给出的新配置。如果 `newWidget` 可以被赋给现有的子元素（由 [Widget.canUpdate] 判断），就这样做。否则，旧的子元素需要被释放，并为新配置创建一个新的子元素。

如果两者都为 null，那么我们既没有子元素，也不会有子元素，因此什么都不做。

如果 [updateChild] 方法不得不创建一个新的子元素，就返回那个新子元素；如果它只是更新了子元素，就返回传入的那个子元素；如果它移除了子元素且没有替换它，则返回 null。

下表总结了上述规则：

| | **newWidget == null** | **newWidget != null** | | :-----------------: | :--------------------- | :---------------------- | | **child == null** | 返回 null。 | 返回新的 [Element]。 | | **child != null** | 旧的子元素被移除，返回 null。 | 尽可能更新旧的子元素，返回该子元素或新的 [Element]。 |

只有当 `newWidget` 不为 null 时，才会用到 `newSlot` 参数。如果 `child` 为 null（或者旧的子元素无法更新），那么 `newSlot` 会通过 [inflateWidget] 被赋给为该子元素新创建的 [Element]。如果 `child` 不为 null（且旧的子元素 _可以_ 更新），那么 `newSlot` 会被传给 [updateSlotForChild]，以更新其槽位，以防它自上次构建以来发生了移动。

关于槽位的更多信息，参见 [RenderObjectElement] 的文档。

### updateChildren

```dart
List<Element> updateChildren(
  List<Element> oldChildren,
  List<Widget> newWidgets, {
  Set<Element>? forgottenChildren,
  List<Object?>? slots,
})
```

更新此元素的子元素，使其使用新的组件。

尝试使用给定的新组件更新给定的旧子元素列表，按需移除过时的元素并引入新的元素，然后返回新的子元素列表。

在这个函数执行期间，`oldChildren` 列表不得被修改。如果调用者希望在此函数在调用栈上时可重入地从 `oldChildren` 中移除元素，可以提供一个 `forgottenChildren` 参数，它可以在此函数处于调用栈上时被修改。每当此函数要从 `oldChildren` 中读取时，都会先检查该子元素是否在 `forgottenChildren` 中。如果是，此函数就表现得像该子元素不在 `oldChildren` 中一样。

这个函数是围绕 [updateChild] 的一个便捷封装，[updateChild] 负责更新每一个单独的子元素。如果 `slots` 非空，那么 [updateChild] 的 `newSlot` 参数值会根据当前处理的 `child` 在 `newWidgets` 列表中对应的索引，从该列表中获取（`newWidgets` 和 `slots` 的长度必须相同）。如果 `slots` 为 null，则使用 [IndexedSlot<Element>] 作为 `newSlot` 参数的值。在这种情况下，[IndexedSlot.index] 被设为当前处理的 `child` 在 `newWidgets` 列表中对应的索引，[IndexedSlot.value] 被设为该列表中前一个组件的 [Element]（如果它是第一个子元素，则为 null）。

当某个 [Element] 的 [slot] 值发生变化时，其关联的 [renderObject] 需要移动到其父级子对象列表中的新位置。如果该 [RenderObject] 用链表组织其子对象（正如 [ContainerRenderObjectMixin] 所做的那样），可以通过将该子 [RenderObject] 重新插入到与 [slot] 对象中作为 [IndexedSlot.value] 提供的那个 [Element] 所关联的 [RenderObject] 之后，来实现这一点。

不过，仅仅将前一个兄弟节点用作 [slot] 是不够的，因为子 [RenderObject] 只有在其关联 [RenderObjectElement] 的 [slot] 被更新时才会被移动。当子 [Element] 的顺序改变时，列表中的某些元素可能移动到了新的索引位置，但仍然拥有相同的前一个兄弟节点。例如，当 `[e1, e2, e3, e4]` 变为 `[e1, e3, e4, e2]` 时，元素 e4 仍然以 e3 作为其前一个兄弟节点，尽管它在列表中的索引已经改变，且其 [RenderObject] 需要移动到 e2 的 [RenderObject] 之前。为了触发这次移动，每当某个 [Element] 在其父级子元素列表中的索引发生变化时，就需要为它赋予一个新的 [slot] 值。使用 [IndexedSlot<Element>] 正好能实现这一点，并且还能通过提供新的前一个兄弟节点，确保底层的父级 [RenderObject] 知道某个子对象需要移动到链表中的哪个位置。

### updateSlot

```dart
void updateSlot(Object? newSlot)
```

当框架需要改变此 [Element] 在其祖先中所占据的槽位时，由 [updateSlotForChild] 调用。

### updateSlotForChild

```dart
void updateSlotForChild(Element child, Object? newSlot)
```

改变给定子元素在其父级中所占据的槽位。

当某个子元素在此元素的子元素列表中从一个位置移动到另一个位置时，由 [MultiChildRenderObjectElement] 以及其他拥有多个子元素的 [RenderObjectElement] 子类调用。

### visitChildElements

```dart
void visitChildElements(ElementVisitor visitor)
```

重写
供 [BuildContext] 使用的 [visitChildren] 的封装。

### visitChildren

```dart
void visitChildren(ElementVisitor visitor)
```

对每个子元素调用参数。支持拥有子元素的子类必须重写这个方法。

访问子元素的顺序不作保证，但应该随时间保持一致。

在构建期间调用这个方法是危险的：此时子元素列表可能仍在更新中，因此子元素可能还没有被构造出来，或者可能是即将被替换的旧子元素。只有在能够证明子元素确实可用时，才应该调用这个方法。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

重写
比较两个组件是否相等。

当一个组件被另一个根据 `operator ==` 判定为相等的组件重建时，就会认为这次更新是多余的，从而跳过更新那部分树的工作。

一般不建议在任何拥有子组件的组件上重写 `operator ==`，因为正确的实现还必须转而依赖子组件的相等运算符，而这是一个 O(N²) 的操作：每个子组件自身都需要遍历它所有的子组件，逐层如此。

对于叶子组件（没有子组件的组件），如果已知重建该组件的开销远大于检查组件参数是否相等的开销，并且预期该组件经常会以完全相同的参数被重建，那么实现这个方法有时是合理的。

不过总的来说，如果已知 build 方法中使用的组件不会发生变化，缓存这些组件会更高效。
