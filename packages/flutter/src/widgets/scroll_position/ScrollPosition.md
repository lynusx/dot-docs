---
title: ScrollPosition
slug: ScrollPosition-class
---

决定滚动视图中哪一部分内容可见。

[pixels] 值决定了滚动视图用来选择显示哪部分内容的滚动偏移量。当用户滚动视口时，该值会发生变化，从而改变所显示的内容。

[ScrollPosition] 将 [physics] 应用于滚动，并保存 [minScrollExtent] 和 [maxScrollExtent]。

滚动由当前的 [activity] 控制，该值由 [beginActivity] 设置。[ScrollPosition] 自身不会启动任何活动；相反，诸如 [ScrollPositionWithSingleContext] 之类的具体子类通常会响应用户输入或 [ScrollController] 的指令来启动活动。

该对象是一个 [Listenable]，当 [pixels] 发生变化时会通知其监听器。

{@template flutter.widgets.scrollPosition.listening}

### 获取滚动信息

有多种方式可以获取滚动及可滚动组件的相关信息，但每种方式提供的关于滚动活动、位置以及 [Viewport] 尺寸的信息类型各不相同。

[ScrollController] 是一个 [Listenable]。每当任何一个已附加的 [ScrollPosition] 通知*自己的*监听器时（例如发生滚动时），[ScrollController] 就会通知自己的监听器。这与使用 [ScrollNotification] 类型的 [NotificationListener] 来监听滚动位置的变化非常相似，区别在于通知监听器还会提供关于滚动活动的信息。通知监听器还可以进一步监听 [ScrollNotification] 的具体子类，比如 [UserScrollNotification]。

{@tool dartpad}
本示例展示了使用 [ScrollController] 与使用 [ScrollNotification] 类型的 [NotificationListener] 来监听滚动活动之间的区别。切换 [Radio] 按钮可在两者之间切换。使用 [ScrollNotification] 会提供滚动活动的详细信息，以及 [ScrollPosition] 的度量数据，但不会提供滚动位置对象本身；而通过 [ScrollController] 监听，则可以直接访问该位置对象。这两种通知都只会在发生滚动时触发。

** See code in examples/api/lib/widgets/scroll_position/scroll_controller_notification.0.dart **
{@end-tool}

当附加到该滚动控制器的 [ScrollPosition] 列表发生变化时，[ScrollController] 不会通知其监听器。若要监听滚动位置附加到、或从该控制器分离的事件，请使用 [ScrollController.onAttach] 和 [ScrollController.onDetach] 方法。当滚动位置是在 [Scrollable] 的 build 方法中创建时，这也有助于为 [ScrollPosition.isScrollingNotifier] 添加监听器。

在滚动位置附加的那一刻，诸如 [ScrollMetrics.maxScrollExtent] 之类的 [ScrollMetrics] 尚不可用。这些值要等到 [Scrollable] 完成其内容的布局，并计算出内容的完整范围等信息后才会确定。可以使用 [ScrollPosition.hasContentDimensions] 来判断这些度量值何时可用，也可以使用 [ScrollMetricsNotification]，详见下文进一步讨论。

{@tool dartpad}
本示例展示了如何使用 [ScrollController.onAttach] 为 [ScrollPosition.isScrollingNotifier] 添加监听器。它用于在滚动发生时改变 [AppBar] 的颜色。

** See code in examples/api/lib/widgets/scroll_position/scroll_controller_on_attach.0.dart **
{@end-tool}

#### 从不同的 context 中访问

当需要从可滚动组件自身内部的某个 context 访问滚动信息时，可以使用 [Scrollable.of] 来获取 [ScrollableState] 及其 [ScrollableState.position]，这与附加到某个 [ScrollController] 上的 [ScrollPosition] 是同一个对象。

当需要从并非该可滚动组件祖先的某个 context 访问滚动信息时，请使用 [ScrollNotificationObserver]。[AppBar] 就是用它来实现“滚动至下方”效果的。由于 [Scaffold.appBar] 与 [Scaffold.body] 是彼此独立的两棵子树，滚动通知不会冒泡到 app bar。可以使用 [ScrollNotificationObserverState.addListener] 来监听发生在当前 context 之外的滚动通知。

#### 尺寸变化

最后需要说明的是，监听 [ScrollController] 或 [ScrollPosition] *不会*在给定滚动位置的 [ScrollMetrics] 发生变化时（例如窗口尺寸改变，从而改变了 [Viewport] 的尺寸以及前面提到的可滚动区域的范围）发出通知。若要监听滚动度量的变化，请使用 [ScrollMetricsNotification] 类型的 [NotificationListener]。这类通知与 [ScrollNotification] 不同，它并不与滚动这一活动本身相关联，而是与可滚动区域的尺寸（例如窗口大小）相关。

{@tool dartpad}
本示例展示了当 `windowSize` 发生变化时，[ScrollMetricsNotification] 是如何被分发的。点击悬浮操作按钮可增大可滚动窗口的尺寸。

** See code in examples/api/lib/widgets/scroll_position/scroll_metrics_notification.0.dart **
{@end-tool}
{@endtemplate}

## 继承 ScrollPosition

随着时间推移，一个 [Scrollable] 可能会拥有多个不同的 [ScrollPosition] 对象。例如，如果 [Scrollable.physics] 改变了类型，[Scrollable] 会用新的物理特性创建一个新的 [ScrollPosition]。为了将状态从旧实例转移到新实例，子类需要实现 [absorb]，详情参见 [absorb]。

子类还需要在 [userScrollDirection] 的值发生变化时调用 [didUpdateScrollDirection]。

另请参阅：

- [Scrollable]，使用 [ScrollPosition] 来决定显示其内容的哪一部分。
- [ScrollController]，可与 [ListView]、[GridView] 及其他可滚动组件搭配使用，以控制某个 [ScrollPosition]。
- [ScrollPositionWithSingleContext]，[ScrollPosition] 最常用的具体子类。
- [ScrollNotification] 和 [NotificationListener]，可用于在不使用 [ScrollController] 的情况下监视滚动位置。

## 构造函数

### new

```dart
ScrollPosition({
  required ScrollPhysics physics,
  required ScrollContext context,
  bool keepScrollOffset = true,
  ScrollPosition? oldPosition,
  String? debugLabel,
})
```

创建一个用于决定滚动视图中哪一部分内容可见的对象。

## 实例属性

### activity

无 setter
当前正在运作的 [ScrollActivity]。

如果该滚动位置没有执行任何更具体的活动，该活动将是一个 [IdleScrollActivity]。要判断该滚动位置是否处于空闲状态，可检查 [isScrollingNotifier]。

调用 [beginActivity] 可更改当前活动。

### context

滚动发生的场所。

通常由 [ScrollableState] 实现。

### debugLabel

用于 [toString] 输出的标签。

旨在帮助在调试输出中识别动画控制器实例。

### haveDimensions

无 setter
[viewportDimension]、[minScrollExtent]、[maxScrollExtent]、[outOfRange] 和 [atEdge] 是否可用。

在首次调用 [applyNewDimensions] 之前会被设为 true。

### isScrollingNotifier

如果正在进行滚动，此 notifier 的值为 true；如果滚动位置处于空闲状态，则为 false。

有状态组件添加的监听器应在该组件的 [State.dispose] 方法中移除。

{@tool dartpad}
本示例展示了如何通过监听此 notifier 的值，触发一次自动滚动，使最后一个部分可见的固定高度列表项对齐显示。类似的效果也可以通过用 [NotificationListener] 监听 [ScrollEndNotification] 来实现。[ScrollEndNotification] 中提供了另一个示例。

** See code in examples/api/lib/widgets/scroll_position/is_scrolling_listener.0.dart **
{@end-tool}

### keepScrollOffset

使用 [PageStorage] 保存当前的滚动偏移量，并在此滚动位置所对应的可滚动组件被重新创建时恢复该偏移量。

另请参阅：

- [ScrollController.keepScrollOffset] 和 [PageController.keepPage]，用于创建滚动位置并初始化此属性。

### physics

滚动位置应如何响应用户输入。

例如，决定该组件在用户停止拖动滚动视图后如何继续动画。

### shouldIgnorePointer

无 setter
可滚动组件是否应在此位置吸收指针事件。

这个值与当前的 [ScrollActivity] 有关，后者决定滚动视图或其子组件是否应继续接收触摸输入。如果该位置发生了过滚动（[BouncingScrollPhysics] 允许这种情况），那么在滚动视图从过滚动状态回弹的过程中，滚动视图的子组件仍会接收指针事件。

## 实例方法

### absorb

```dart
void absorb(ScrollPosition other)
```

从给定的 [ScrollPosition] 中获取任何当前适用的状态。

如果构造函数被传入了 `oldPosition`，就会调用此方法。`other` 参数的 [runtimeType] 可能与本对象不同。

此方法可能会对另一个 [ScrollPosition] 造成破坏性影响。调用此对象构造函数的一方，必须在此调用之后立即（在同一调用栈中、微任务解析之前）释放另一个对象。

如果旧的 [ScrollPosition] 对象的 [runtimeType] 与本对象不同，则会在新采用的 [ScrollActivity] 上调用 [ScrollActivity.resetActivity] 方法。

## 重写

重写此方法时，必须在设置好任何与度量或活动相关的状态之后调用 `super.absorb`，因为该方法可能会重启活动，而滚动活动在重启时通常会用到这些度量值。

如果重写方法无法从另一个 [ScrollPosition] 中获取（absorb）活动，可能需要启动一个 [IdleScrollActivity]。

如果重写方法本身充当 [ScrollActivityDelegate]，可能还需要更新已获取的滚动活动的委托对象。

### animateTo

```dart
Future<void> animateTo(
  double to, {
  required Duration duration,
  required Curve curve,
})
```

override
将位置从当前值动画过渡到给定值。

任何正在进行的动画都会被取消。如果用户正在滚动，该操作也会被取消。

返回的 [Future] 会在动画结束时完成，无论动画是正常结束还是被提前中断。

只要用户尝试手动滚动，或启动了另一个活动，或动画到达视口边缘并试图过滚动，该动画就会被中断。（如果 [ScrollPosition] 不发生过滚动，而是允许滚动超出范围，那么超出范围并不会中断动画。）

该动画不受视口或内容尺寸变化的影响。

动画完成后，滚动位置会尝试启动一个惯性（ballistic）活动，以应对其值不稳定的情况（例如，如果滚动超出了范围，此时滚动位置通常会回弹）。

duration 不能为零。若要不经动画直接跳转到某个值，请使用 [jumpTo]。

该动画通常由 [DrivenScrollActivity] 处理。

### applyBoundaryConditions

```dart
double applyBoundaryConditions(double value)
```

应用边界条件后返回过滚动量。

如果给定值在范围内，返回 0.0。否则，返回由于边界条件而无法应用到 [pixels] 上的那部分值。如果 [physics] 允许超出范围滚动，此方法始终返回 0.0。

默认实现委托给 [physics] 对象的 [ScrollPhysics.applyBoundaryConditions]。

### applyNewDimensions

```dart
void applyNewDimensions()
```

通知该活动：底层视口或内容的尺寸已发生变化。

在 [applyViewportDimension] 或 [applyContentDimensions] 改变了 [minScrollExtent]、[maxScrollExtent] 或 [viewportDimension] 之后调用。调用此方法时，应当在使用 [correctPixels] 对 [pixels] 进行任何修正*之后*调用，而不是之前。

默认实现通过调用 [activity] 的 [ScrollActivity.applyNewDimensions] 方法，将新的尺寸告知该活动。

另请参阅：

- [applyViewportDimension]，在建立新的视口尺寸时调用。
- [applyContentDimensions]，在新的视口尺寸建立之后调用，在建立新的内容尺寸时也会调用，并且会调用 [ScrollPosition.applyNewDimensions]。

### beginActivity

```dart
void beginActivity(ScrollActivity? newActivity)
```

更改当前的 [activity]，释放旧活动，并在必要时发送滚动通知。

如果参数为 null，此方法不会产生任何效果。这在新活动是从另一个方法获取、且该方法可能返回 null 的情况下很方便，因为调用方无需显式检查参数是否为 null。

### correctBy

```dart
void correctBy(double correction)
```

override
对滚动偏移量应用一个布局期修正。

此方法应将 [pixels] 值改变 `correction` 这么多，但不应调用 [notifyListeners]。它在布局期间由 [RenderViewport] 调用，发生在 [applyContentDimensions] 之前。此方法调用之后，布局会被重新计算，这可能导致此方法被再次调用，不过这种情况应当非常罕见。

另请参阅：

- [jumpTo]，用于在非布局期间更改滚动位置。[jumpTo] 会立即应用更改并通知其监听器。
- [correctPixels]，供 [ScrollPosition] 自身使用，用于在构造期间或在 [applyViewportDimension] 或 [applyContentDimensions] 调用之后，初始设置偏移量。

### correctForNewDimensions

```dart
bool correctForNewDimensions(
  ScrollMetrics oldPosition,
  ScrollMetrics newPosition,
)
```

验证新的内容尺寸和视口尺寸是否可接受。

由 [applyContentDimensions] 调用，以确定其返回值。

如果在新的内容尺寸和视口尺寸下，当前滚动偏移量是正确的，应返回 true。

否则，应调用 [correctPixels]，根据新的尺寸修正滚动偏移量，然后返回 false。

只有在 [haveDimensions] 为 true 时才会调用此方法。

默认实现委托给 [ScrollPhysics.adjustPositionForNewDimensions]。

### correctPixels

```dart
void correctPixels(double value)
```

将 [pixels] 的值改为新值，且不通知任何使用者。

此方法用于在布局期间调整位置。具体来说，它通常作为对 [applyViewportDimension] 或 [applyContentDimensions] 的响应而被调用（这两种情况下，如果调用了此方法，那些方法随后应返回 false，以表示位置已被调整）。

在其他场景下调用此方法很少是正确的。它不会立即导致渲染发生变化，因为它不会通知可能正在监听此对象的组件（widget）或渲染对象（render object）：它们只会在下次读取该值时才发生变化，而这可能会延迟到任意之后的时刻。通常只有在值于布局期间被修正这种非常特定的情况下（因为此时该值会被立即读取），也就是 [ScrollPosition] 只有一个视口使用者的特定情形下，调用此方法才是合适的。

若要让位置跳转或动画过渡到新值，可考虑使用 [jumpTo] 或 [animateTo]，它们会遵循更改滚动偏移量的常规约定。

若要在不遵循更改滚动偏移量常规约定的情况下，强制将 [pixels] 设为特定值，可考虑使用 [forcePixels]。（但请参阅那里的讨论，了解为什么这样做仍可能不是个好主意。）

另请参阅：

- [correctBy]，[ViewportOffset] 的一个方法，供视口渲染对象在布局期间修正偏移量而不通知其监听器时使用。
- [jumpTo]，用于在非布局过程中更改位置，并立即应用新位置。
- [animateTo]，与 [jumpTo] 类似，但是以动画方式过渡到目标偏移量。

### didEndScroll

```dart
void didEndScroll()
```

由 [beginActivity] 调用，用于报告某个活动已经结束。

此方法还会使用 [saveScrollOffset] 保存滚动偏移量。

### didOverscrollBy

```dart
void didOverscrollBy(double value)
```

在尝试更改 [pixels] 位置时，由 [setPixels] 调用，以报告过滚动。过滚动是指未能应用到 [pixels] 值上的那部分变化量。

### didStartScroll

```dart
void didStartScroll()
```

由 [beginActivity] 调用，用于报告某个活动已经开始。

### didUpdateScrollDirection

```dart
void didUpdateScrollDirection(ScrollDirection direction)
```

分发一个通知，表示 [userScrollDirection] 已发生变化。

子类在更改 [userScrollDirection] 时应调用此函数。

### didUpdateScrollMetrics

```dart
void didUpdateScrollMetrics()
```

分发一个通知，表示 [ScrollMetrics] 已发生变化。

### didUpdateScrollPositionBy

```dart
void didUpdateScrollPositionBy(double delta)
```

由 [setPixels] 调用，用于报告 [pixels] 位置发生的变化。

### drag

```dart
Drag drag(DragStartDetails details, VoidCallback dragCancelCallback)
```

启动一个与给定的 [DragStartDetails] 相对应的拖动活动。

如果拖动被提前结束（例如被另一个活动接管），将调用 `onDragCanceled` 参数。详见 [ScrollDragController.onDragCanceled]。

### ensureVisible

```dart
Future<void> ensureVisible(
  RenderObject object, {
  double alignment = 0.0,
  Duration duration = Duration.zero,
  Curve curve = Curves.ease,
  ScrollPositionAlignmentPolicy alignmentPolicy =
      ScrollPositionAlignmentPolicy.explicit,
  RenderObject? targetRenderObject,
})
```

以动画方式改变位置，使给定对象尽可能可见，仅通过滚动此位置来实现。

可选参数 `targetRenderObject` 用于确定该对象的哪个区域应尽可能可见。如果 `targetRenderObject` 为 null，则整个 [RenderObject]（由其 [RenderObject.paintBounds] 定义）都会尽可能地可见。如果提供了 `targetRenderObject`，它必须是该对象的后代。

另请参阅：

- [ScrollPositionAlignmentPolicy]，说明 `alignment` 的应用方式，以及给定 `object` 的对齐方式。

### forcePixels

```dart
void forcePixels(double value)
```

将 [pixels] 的值改为新值，并通知所有使用者，但不遵循更改滚动偏移量的常规约定。

此方法用于实现 [jumpTo]。它也可用于在视口尺寸发生变化时调整位置。只有在手动实现遵循该类相关约定的逻辑时，才应使用此方法。例如，[ScrollPositionWithSingleContext] 引入了 [ScrollActivity] 对象，并结合调整活动来使用 [forcePixels]，例如调用 [ScrollPositionWithSingleContext.goIdle]，以使该活动不会立即将值改回去。（比如考虑这样一种情况：正在使用 [DrivenScrollActivity]。该对象会忽略对 [forcePixels] 的任何调用，这会导致渲染出现卡顿：先响应 [forcePixels] 发生变化，然后又变回由动画推导出的下一个值。）

若要让位置跳转或动画过渡到新值，可考虑使用 [jumpTo] 或 [animateTo]。

不应在布局期间调用此方法（例如设置初始滚动偏移量时）。如果发现需要在布局期间调整位置，可考虑使用 [correctPixels]。

### hold

```dart
ScrollHoldController hold(VoidCallback holdCancelCallback)
```

停止当前活动，并启动一个 [HoldScrollActivity]。

### jumpTo

```dart
void jumpTo(double value)
```

override
将滚动位置从当前值直接跳转到给定值，不使用动画，也不检查新值是否在范围内。

任何正在进行的动画都会被取消。如果用户正在滚动，该操作也会被取消。

如果此方法更改了滚动位置，将会分发一系列 start/update/end 滚动通知。此方法不会产生任何过滚动通知。

### jumpToWithoutSettling

```dart
void jumpToWithoutSettling(double value)
```

已弃用。请改用 [jumpTo] 或自定义 [ScrollPosition]。

### moveTo

```dart
Future<void> moveTo(
  double to, {
  Duration? duration,
  Curve? curve,
  bool? clamp = true,
})
```

override
如果 duration 为 null 或 [Duration.zero]，则调用 [jumpTo]，否则调用 [animateTo]。

如果 [clamp] 为 true（默认值），则会对 [to] 进行调整，以防止发生过滚动或欠滚动。

如果调用了 [animateTo]，则 [curve] 默认为 [Curves.ease]。

### pointerScroll

```dart
void pointerScroll(double delta)
```

根据指针信号，将滚动位置从当前值改变 delta 这么多，不使用动画，也不检查新值是否在范围内，但会考虑最小/最大滚动范围。

任何正在进行的动画都会被取消。如果用户正在滚动，该操作也会被取消。

此方法会分发 start/update/end 一系列滚动通知。

此方法与 [jumpTo] 非常相似，但 [pointerScroll] 会更新 [ScrollDirection]。

### recommendDeferredLoading

```dart
bool recommendDeferredLoading(BuildContext context)
```

提供一种启发式方法，用于判断是否应当推迟执行开销较大的、与帧绑定的任务。

实际工作通过 [ScrollPhysics.recommendDeferredLoading] 委托给 [physics]，调用时会传入当前 [activity] 的 [ScrollActivity.velocity]。

此方法返回 true，表示 [ScrollPhysics] 判断当前滚动速度已经足够大，应当推迟执行影响 UI 的开销较大的操作。

### restoreOffset

```dart
void restoreOffset(double offset, {bool initialRestore = false})
```

由 [context] 调用，用于将滚动偏移量恢复为提供的值。

所提供的值此前已通过调用 [ScrollContext.saveOffset]（例如来自 [saveOffset]）提供给了 [context]。

此方法可能会在滚动位置刚创建、布局尚未发生时就被调用。在这种情况下，`initialRestore` 会被设为 true，且视口尺寸此时尚不可知。如果 [context] 没有任何可用于恢复滚动偏移量的信息，则不会调用此方法。

在 [ScrollPosition] 的生命周期中，此方法可能会被多次调用，以将其恢复到不同的滚动偏移量。

### restoreScrollOffset

```dart
void restoreScrollOffset()
```

每当创建 [ScrollPosition] 时都会调用，以便在可能的情况下恢复滚动偏移量。

该值会在滚动位置发生变化时由 [saveScrollOffset] 存储，以便在同一会话中 [Scrollable] 被释放后又重新创建的情况下能够被恢复。例如，当某个 [ListView] 位于 [TabBarView] 内某个页面上，该页面先显示、再隐藏、然后又再次显示时，就可能发生这种情况。

默认实现会从 [context] 的 [ScrollContext.storageContext] 属性所找到的最近的 [PageStorage] 中读取该值，如果 [pixels] 仍为 null，则使用 [correctPixels] 设置该值。

此方法在构造函数中被调用，因此调用时布局尚未发生，视口尺寸也还不可知。

### saveOffset

```dart
void saveOffset()
```

每当滚动结束时都会调用，用于持久化当前滚动偏移量，以便状态恢复。

默认实现通过调用 [ScrollContext.saveOffset]，将 [pixels] 的当前值存储在 [context] 上。之后的某个时刻，或应用重启之后，[context] 可能会通过调用 [restoreOffset]，将滚动位置恢复到已持久化的偏移量。

### saveScrollOffset

```dart
void saveScrollOffset()
```

每当滚动结束时都会调用，用于将当前滚动偏移量存储到一种生命周期与应用生命周期相匹配的存储机制中。

在同一会话中 [Scrollable] 被释放后又重新创建、从而 [ScrollPosition] 也被重新创建的情况下，存储的值将被 [restoreScrollOffset] 使用。例如，当某个 [ListView] 位于 [TabBarView] 内某个页面上，该页面先显示、再隐藏、然后又再次显示时，就可能发生这种情况。

默认实现使用从 [context] 的 [ScrollContext.storageContext] 属性所找到的最近的 [PageStorage] 来写入 [pixels]。

### setPixels

```dart
double setPixels(double newPixels)
```

将滚动位置（[pixels]）更新为给定的像素值。

此方法只应由当前的 [ScrollActivity] 调用，无论是在瞬态回调阶段还是响应用户输入时。

返回过滚动量（如果存在）。如果返回值为 0.0，表示 [pixels] 现在会返回给定的 `value`。如果返回值为正，表示 [pixels] 比请求的 `value` 小该数值（超出最大范围的过滚动）；如果返回值为负，表示 [pixels] 比请求的 `value` 大该数值（超出最小范围的欠滚动）。

过滚动量由 [applyBoundaryConditions] 计算得出。

实际应用的变化量通过 [didUpdateScrollPositionBy] 报告。如果存在过滚动，则通过 [didOverscrollBy] 报告。
