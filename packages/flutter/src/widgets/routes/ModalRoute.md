---
title: ModalRoute
slug: ModalRoute-class
---

一个会阻止与之前路由进行交互的路由。

[ModalRoute] 会覆盖整个 [Navigator]。但它并不一定是 [opaque]（不透明的）;例如,弹出菜单虽然使用 [ModalRoute],但只在一个与之前路由重叠的小方框中显示菜单。

`T` 类型参数是该路由的返回值。如果没有返回值,可以将 `void` 用作返回值类型。

另请参阅：

- [Route],其中进一步记录了 `T` 泛型类型参数的含义。

## 构造函数

### new

```dart
ModalRoute({
  RouteSettings? settings,
  bool? requestFocus,
  ui.ImageFilter? filter,
  TraversalEdgeBehavior? traversalEdgeBehavior,
  TraversalEdgeBehavior? directionalTraversalEdgeBehavior,
})
```

创建一个会阻止与之前路由进行交互的路由。

## 静态方法

### canPopOf

```dart
bool? canPopOf(BuildContext context)
```

返回与给定 context 关联最紧密的模态路由的 [ModalRoute.canPop]。

如果给定的 context 未关联任何模态路由,则返回 null。

使用该方法会导致给定的 [context] 在祖先 [_ModalScopeStatus] 的 [ModalRoute.canPop] 属性发生变化时重新构建。

### isActiveOf

```dart
bool? isActiveOf(BuildContext context)
```

返回与给定 context 关联最紧密的模态路由的 [ModalRoute.isActive]。

如果给定的 context 未关联任何模态路由,则返回 null。

调用该方法会为给定 [context] 关联的 [ModalRoute] 建立依赖。因此,当路由的 [ModalRoute.isActive] 发生变化时,[context] 对应的 widget 就会被重建。

### isCurrentOf

```dart
bool? isCurrentOf(BuildContext context)
```

返回与给定 context 关联最紧密的模态路由的 [ModalRoute.isCurrent]。

如果给定的 context 未关联任何模态路由,则返回 null。

使用该方法会导致给定的 [context] 在祖先 [_ModalScopeStatus] 的 [ModalRoute.isCurrent] 属性发生变化时重新构建。

### isFirstOf

```dart
bool? isFirstOf(BuildContext context)
```

返回与给定 context 关联最紧密的模态路由的 [ModalRoute.isFirst]。

如果给定的 context 未关联任何模态路由,则返回 null。

调用该方法会为给定 [context] 关联的 [ModalRoute] 建立依赖。因此,当路由的 [ModalRoute.isFirst] 发生变化时,[context] 对应的 widget 就会被重建。

### of

```dart
ModalRoute<T>? of(BuildContext context)
```

返回与给定 context 关联最紧密的模态路由。

如果给定的 context 未关联任何模态路由,则返回 null。

{@tool snippet}

典型用法如下：

```dart
ModalRoute<int>? route = ModalRoute.of<int>(context);
```

{@end-tool}

如果路由处于可见状态时其状态发生变化（具体来说,是 [isCurrent] 或 [canPop] 发生变化）,给定的 [BuildContext] 就会被重建。

### opaqueOf

```dart
bool? opaqueOf(BuildContext context)
```

返回与给定 context 关联最紧密的模态路由的 [ModalRoute.opaque]。

如果给定的 context 未关联任何模态路由,则返回 null。

调用该方法会为给定 [context] 关联的 [ModalRoute] 建立依赖。因此,当路由的 [ModalRoute.opaque] 发生变化时,[context] 对应的 widget 就会被重建。

### popDispositionOf

```dart
RoutePopDisposition? popDispositionOf(BuildContext context)
```

返回与给定 context 关联最紧密的模态路由的 [ModalRoute.popDisposition]。

如果给定的 context 未关联任何模态路由,则返回 null。

调用该方法会为给定 [context] 关联的 [ModalRoute] 建立依赖。因此,当路由的 [ModalRoute.popDisposition] 发生变化时,[context] 对应的 widget 就会被重建。

### settingsOf

```dart
RouteSettings? settingsOf(BuildContext context)
```

返回与给定 context 关联最紧密的模态路由的 [ModalRoute.settings]。

如果给定的 context 未关联任何模态路由,则返回 null。

调用该方法会为给定 [context] 关联的 [ModalRoute] 建立依赖。因此,当路由的 [ModalRoute.settings] 发生变化时,[context] 对应的 widget 就会被重建。

### withName

```dart
RoutePredicate withName(String name)
```

返回一个断言函数,当路由具有指定名称,且弹出该路由不会得到同一个路由时（即该路由的 [willHandlePopInternally] 属性为 false 时）,该断言函数返回 true。

该函数通常与 [Navigator.popUntil()] 一起使用。

## 实例属性

### barrierColor

无 setter
{@template flutter.widgets.ModalRoute.barrierColor}
用于模态遮罩层（barrier）的颜色。如果为 null,遮罩层将是透明的。

模态遮罩层是渲染在每个路由后面的暗幕,它通常会阻止用户与当前路由下方的路由进行交互,并且通常会部分遮挡这些路由。

例如,当屏幕上显示对话框时,对话框下方的页面通常会被模态遮罩层变暗。

当 [ModalRoute.offstage] 为 true 时,该颜色会被忽略,遮罩层会变为不可见。

在路由动画进入其位置的过程中,颜色会从透明动画过渡到指定的颜色。
{@endtemplate}

如果这个 getter 会开始返回不同的颜色,应该调用 [changedInternalState] 或 [changedExternalState] 方法之一,以使该变化生效。

在这里使用 `navigator.context` 查找继承 widget 是安全的,因为 [Navigator] 会在其依赖发生变化时调用 [changedExternalState],而 [changedExternalState] 会导致模态遮罩层重建。

{@tool snippet}

例如,要让遮罩层颜色使用主题的背景色,可以这样写：

```dart
Color get barrierColor => Theme.of(navigator.context).colorScheme.surface;
```

{@end-tool}

另请参阅：

- [barrierDismissible],用于控制遮罩层被点击时的行为。
- [ModalBarrier],实现该功能的 widget。

### barrierCurve

无 setter
用于遮罩层进入和退出动画的曲线。

模态遮罩层是渲染在每个路由后面的暗幕,它通常会阻止用户与当前路由下方的路由进行交互,并且通常会部分遮挡这些路由。

例如,当屏幕上显示对话框时,对话框下方的页面通常会被模态遮罩层变暗。

在路由动画进入其位置的过程中,颜色会从透明动画过渡到指定的 [barrierColor]。

如果这个 getter 会开始返回不同的曲线,应该调用 [changedInternalState] 或 [changedExternalState],以使该变化生效。

在这里使用 `navigator.context` 查找继承 widget 是安全的,因为 [Navigator] 会在其依赖发生变化时调用 [changedExternalState],而 [changedExternalState] 会导致模态遮罩层重建。

默认值为 [Curves.ease]。

另请参阅：

- [barrierColor],它决定了模态过渡到的颜色。
- [Curves],用于获取一组常用曲线。
- [AnimatedModalBarrier],实现该功能的 widget。

### barrierDismissible

无 setter
{@template flutter.widgets.ModalRoute.barrierDismissible}
是否可以通过点击模态遮罩层来关闭该路由。

模态遮罩层是渲染在每个路由后面的暗幕,它通常会阻止用户与当前路由下方的路由进行交互,并且通常会部分遮挡这些路由。

例如,当屏幕上显示对话框时,对话框下方的页面通常会被模态遮罩层变暗。

如果 [barrierDismissible] 为 true,那么点击遮罩层、按下键盘上的 escape 键,或调用诸如 [Navigator.pop] 之类的路由弹出函数,都会导致当前路由以 null 作为值被弹出。

如果 [barrierDismissible] 为 false,点击遮罩层不会产生任何效果。

如果这个 getter 会开始返回不同的值,应该调用 [changedInternalState] 或 [changedExternalState],以使该变化生效。

在这里使用 `navigator.context` 查找继承 widget 是安全的,因为 [Navigator] 会在其依赖发生变化时调用 [changedExternalState],而 [changedExternalState] 会导致模态遮罩层重建。

另请参阅：

- [Navigator.pop],用于关闭该路由。
- [barrierColor],用于控制该路由遮罩层的颜色。
- [ModalBarrier],实现该功能的 widget。
  {@endtemplate}

### barrierLabel

无 setter
{@template flutter.widgets.ModalRoute.barrierLabel}
用于可关闭遮罩层的语义标签。

如果该遮罩层是可关闭的,当无障碍工具（例如 iOS 上的 VoiceOver）聚焦到该遮罩层时,会读出这个标签。

模态遮罩层是渲染在每个路由后面的暗幕,它通常会阻止用户与当前路由下方的路由进行交互,并且通常会部分遮挡这些路由。

例如,当屏幕上显示对话框时,对话框下方的页面通常会被模态遮罩层变暗。
{@endtemplate}

如果这个 getter 会开始返回不同的标签,应该调用 [changedInternalState] 或 [changedExternalState],以使该变化生效。

在这里使用 `navigator.context` 查找继承 widget 是安全的,因为 [Navigator] 会在其依赖发生变化时调用 [changedExternalState],而 [changedExternalState] 会导致模态遮罩层重建。

另请参阅：

- [barrierDismissible],用于控制遮罩层被点击时的行为。
- [ModalBarrier],实现该功能的 widget。

### canPop

无 setter
该路由是否可以被弹出。

如果该路由下方至少有一个活动路由,或者 [willHandlePopInternally] 返回 true,则该路由可以被弹出。

当该值发生变化时,如果该路由可见,该路由就会重建,并且所有使用了 [ModalRoute.of] 的 widget 都会收到通知。

### delegatedTransition

无 setter
提供给导航堆栈中位于该路由下方那个路由的 [DelegatedTransitionBuilder]。

{@template flutter.widgets.delegatedTransition}
用于在两个使用不同路由过渡效果的路由之间协调过渡。当一个路由被添加到堆栈中时,原本处于最顶层的路由会查找这个过渡效果,如果存在,它就会使用来自新加入路由的 `delegatedTransition` 来为自己的退出播放离场动画。

如果 [DelegatedTransitionBuilder] 的返回值为 null,则默认使用路由原本的过渡效果。这在路由需要根据 [BuildContext] 有条件地提供过渡效果时很有用。
{@endtemplate}

接收该过渡效果的 [ModalRoute] 会将其设置到自己的 [receivedTransition] 属性中。

{@tool dartpad}
该示例展示了一个使用三种不同页面过渡效果的应用：Material 缩放过渡、标准 Cupertino 滑动过渡,以及自定义的垂直过渡。所有页面路由都能够告知前一个页面如何离场,以便与新页面的过渡效果同步。

** See code in examples/api/lib/widgets/routes/flexible_route_transitions.0.dart **
{@end-tool}

{@tool dartpad}
该示例展示了一个使用与上一个示例相同过渡效果的应用,不同之处在于这次是在 [MaterialApp.router] 中实现的。

** See code in examples/api/lib/widgets/routes/flexible_route_transitions.1.dart **
{@end-tool}

### directionalTraversalEdgeBehavior

控制焦点在超出 [FocusScopeNode] 首尾两端时的方向性转移行为。

如果设为 null,则使用 [Navigator.routeDirectionalTraversalEdgeBehavior]。

### filter

添加到遮罩层的过滤器。

如果指定了该过滤器,它会通过 [BackdropFilter] 应用到模态遮罩层上。这样例如可以实现模糊效果。

### fullscreenDialog

无 setter
{@macro flutter.widgets.RawDialogRoute.fullscreenDialog}

### hasScopedWillPopCallback

无 setter
如果存在一个或多个 [WillPopCallback] 回调,则为 true。

该方法用于在 [TargetPlatform.iOS] 和 [TargetPlatform.macOS] 上禁用 [MaterialPageRoute] 支持的水平滑动返回手势。如果弹出操作可能被否决,返回手势就会被禁用。

如果该值发生变化,[buildTransitions] 方法不会被再次调用,因为它可能在构建期间发生变化——路由的后代会在此期间添加或移除回调。

另请参阅：

- [addScopedWillPopCallback],用于添加一个回调。
- [removeScopedWillPopCallback],用于移除一个回调。
- [willHandlePopInternally],它记录了弹出操作可能被否决的另一个原因。

### impliesAppBarDismissal

无 setter
该路由中的 [AppBar] 是否应该自动添加返回按钮或关闭按钮。

如果该路由下方至少存在一个活动路由,或者至少存在一个 [impliesAppBarDismissal] 设为 true 的 [LocalHistoryEntry],该 getter 就返回 true。

### maintainState

无 setter
{@template flutter.widgets.ModalRoute.maintainState}
该路由在处于非活动状态时是否应保留在内存中。

如果该值为 true,该路由就会被保留,这样它从下一个路由持有的任何 future 都能在下一个路由弹出时正确地解析（resolve）。如果不需要这样做,可以将其设为 false,让框架在该路由不可见时完全丢弃其 widget 树。

将 [maintainState] 设为 false 并不能保证该路由一定会被丢弃。例如,如果该路由由于其上方的路由不是不透明的（例如是一个弹出对话框）而仍然可见,它就不会被丢弃。
{@endtemplate}

如果这个 getter 会开始返回不同的值,应该调用 [changedInternalState],以使该变化生效。

另请参阅：

- [OverlayEntry.maintainState],该属性的底层实现方式。

### offstage

无 setter
该路由当前是否处于离屏（offstage）状态。

在路由进入过渡的第一帧,该路由会以动画进度为 1.0 的状态用 [Offstage] 构建。此时该路由不可见且不可交互,但每个 widget 都具有其最终的大小和位置。这一机制让 [HeroController] 能够确定作为过渡一部分而进行动画的任意 hero widget 的最终位置。

如果 [offstage] 为 true,模态遮罩层（如果有的话）不会被渲染（参见 [barrierColor]）。

每当该值发生变化,就会调用 [changedInternalState]。

### popDisposition

override
无 setter
如果通过 [registerPopEntry] 注册的任意 [PopEntry] 实例的 [PopEntry.canPopNotifier] 被设为 false,则返回 [RoutePopDisposition.doNotPop]。

通常不会重写该方法,因为应用一般不会直接创建模态路由,而是使用 [showDialog] 之类的更高层原语。作用域内的 [PopEntry] 列表使得 ModalRoute 的子类能够共同决定 [popDisposition] 的值。

另请参阅：

- [Form],它提供了一个类似的 `onPopInvokedWithResult` 回调。
- [registerPopEntry],用于向该方法所检查的列表添加一个 [PopEntry]。
- [unregisterPopEntry],用于从该方法所检查的列表中移除一个 [PopEntry]。

### popGestureEnabled

override
无 setter
用户是否可以为该路由发起返回手势。

如果用户可以通过边缘滑动返回到前一个路由,则返回 true。

该属性只应在帧与帧之间使用,而不应在构建（build）期间使用。

### popGestureInProgress

无 setter
如果当前正在为该路由进行返回手势（iOS 风格的返回滑动或 Android 预测性返回）,则为 true。

另请参阅：

- [popGestureEnabled],如果用户触发的弹出手势会被允许,则返回 true。

### receivedTransition

从导航堆栈中位于该路由上方那个路由接收到的 [DelegatedTransitionBuilder]。

{@macro flutter.widgets.delegatedTransition}

当上方路由进入或离开导航堆栈时,`receivedTransition` 会使用上方路由的 [delegatedTransition] 来展示正确的路由过渡效果。如果不为 null,`receivedTransition` 会包裹该路由的内容。

### semanticsDismissible

无 setter
模态遮罩层的语义信息是否包含在语义树中。

模态遮罩层是渲染在每个路由后面的暗幕,它通常会阻止用户与当前路由下方的路由进行交互,并且通常会部分遮挡这些路由。

如果 [semanticsDismissible] 为 true,模态遮罩层的语义信息会包含在语义树中。

如果 [semanticsDismissible] 为 false,模态遮罩层的语义信息会从语义树中排除,并且点击模态遮罩层不会产生任何效果。

如果这个 getter 会开始返回不同的值,应该调用 [changedInternalState] 或 [changedExternalState],以使该变化生效。

在这里使用 `navigator.context` 查找继承 widget 是安全的,因为 [Navigator] 会在其依赖发生变化时调用 [changedExternalState],而 [changedExternalState] 会导致模态遮罩层重建。

### subtreeContext

无 setter
包含该路由主要内容的子树所使用的 build context。

### traversalEdgeBehavior

控制焦点在超出 [FocusScopeNode] 首尾两端时的转移行为。

如果设为 null,则使用 [Navigator.routeTraversalEdgeBehavior]。

## 实例方法

### addScopedWillPopCallback

```dart
void addScopedWillPopCallback(WillPopCallback callback)
```

让该路由能够否决用户关闭它的尝试。

该回调是异步运行的,有可能在其所属路由已被销毁后才被调用。回调应该在执行任何操作之前检查 [State.mounted]。

该回调的一个典型应用场景是：当用户尝试退出表单时,警告用户存在未保存的 [Form] 数据。此时,可以使用 [Form.onWillPop] 属性来注册该回调。

另请参阅：

- [WillPopScope],它会自动管理注册和取消注册的过程。
- [Form],它提供了一个使用该机制的 `onWillPop` 回调。
- [willPop],用于运行通过该方法添加的回调。
- [removeScopedWillPopCallback],用于从 [willPop] 检查的列表中移除一个回调。

### buildModalBarrier

```dart
Widget buildModalBarrier()
```

构建该 [ModalRoute] 的遮罩层,子类可以重写该方法,以创建具有自定义特性（如颜色或无障碍聚焦大小）的遮罩层。

另请参阅：

- [ModalBarrier],通常用于构建遮罩层。
- [ModalBottomSheetRoute],它重写了该方法以构建自定义遮罩层。

### buildPage

```dart
Widget buildPage(
  BuildContext context,
  Animation<double> animation,
  Animation<double> secondaryAnimation,
)
```

重写该方法以构建该路由的主要内容。

各参数的含义如下：

- `context`：构建该路由所在的 context。
- [animation]：该路由过渡效果所使用的动画。进入时,该动画从 0.0 正向运行到 1.0。退出时,该动画从 1.0 反向运行到 0.0。
- [secondaryAnimation]：为压入该路由之上的路由所使用的动画。该动画让该路由能够与压入其上方的路由的进入和退出过渡效果相协调。

该方法只在路由首次构建时被调用,此后很少再被调用。具体来说,除非路由使用了 [ModalRoute.of],否则当路由状态发生变化时不会自动再次调用该方法。如果需要一个在路由状态每次变化时都被调用的构建器,请考虑使用 [buildTransitions]。如果 widget 需要在路由状态变化时改变自身行为,请考虑使用 [ModalRoute.of] 来获取该路由的引用；这会使该 widget 在路由每次改变状态时都被重建。

一般来说,[buildPage] 应该用于构建页面内容,而 [buildTransitions] 应该用于构建随页面进出屏幕而变化的 widget。避免将 [buildTransitions] 用于始终不变的内容；从 [buildPage] 中一次性构建这类内容效率更高。

### buildTransitions

```dart
Widget buildTransitions(
  BuildContext context,
  Animation<double> animation,
  Animation<double> secondaryAnimation,
  Widget child,
)
```

重写该方法,用一个或多个过渡 widget 包裹 [child],以定义该路由如何进入和离开屏幕。

默认情况下,child（其中包含 [buildPage] 返回的 widget）不会被包裹在任何过渡 widget 中。

与 [buildPage] 不同,[buildTransitions] 方法会在该 [Route] 可见期间,每次其状态发生变化时被调用（例如,当活动路由的 [canPop] 发生变化时）。

[buildTransitions] 方法通常用于定义那些为新的最顶层路由的进出场景设置动画的过渡效果。当 [Navigator] 将一个路由压入其堆栈顶部时,新路由的主 [animation] 会从 0.0 运行到 1.0。当 Navigator 弹出最顶层路由时（例如因为用户按下了返回按钮）,主动画会从 1.0 运行到 0.0。

{@tool snippet}
下面的示例使用主动画来驱动一个 [SlideTransition],使新路由的顶部在被压入时从屏幕底部垂直平移进入。当该路由被弹出时,SlideTransition 会将该路由从屏幕顶部平移回底部。

我们在这里使用 [PageRouteBuilder] 来演示 [buildTransitions] 方法。重写 [buildTransitions] 方法时,其方法体的写法与此相同。

```dart
PageRouteBuilder<void>(
  pageBuilder: (BuildContext context,
      Animation<double> animation,
      Animation<double> secondaryAnimation,
  ) {
    return Scaffold(
      appBar: AppBar(title: const Text('Hello')),
      body: const Center(
        child: Text('Hello World'),
      ),
    );
  },
  transitionsBuilder: (
      BuildContext context,
      Animation<double> animation,
      Animation<double> secondaryAnimation,
      Widget child,
   ) {
    return SlideTransition(
      position: Tween<Offset>(
        begin: const Offset(0.0, 1.0),
        end: Offset.zero,
      ).animate(animation),
      child: child, // child is the value returned by pageBuilder
    );
  },
)
```

{@end-tool}

当 [Navigator] 将一个路由压入其堆栈顶部时,[secondaryAnimation] 可以用来定义原本处于堆栈顶部的路由如何离开屏幕。类似地,当最顶层路由被弹出时,secondaryAnimation 可以用来定义其下方的路由如何重新出现在屏幕上。当 Navigator 将新路由压入其堆栈顶部时,原本处于最顶层路由的 secondaryAnimation 会从 0.0 运行到 1.0。当 Navigator 弹出最顶层路由时,其下方路由的 secondaryAnimation 会从 1.0 运行到 0.0。

{@tool snippet}
下面的示例添加了一个由 [secondaryAnimation] 驱动的过渡效果。当该路由因为有新路由被压入其上方而消失时,它会沿着与新路由相反的方向平移。同样地,当最顶层路由被弹出、该路由重新露出时,也会有相应效果。

```dart
PageRouteBuilder<void>(
  pageBuilder: (BuildContext context,
      Animation<double> animation,
      Animation<double> secondaryAnimation,
  ) {
    return Scaffold(
      appBar: AppBar(title: const Text('Hello')),
      body: const Center(
        child: Text('Hello World'),
      ),
    );
  },
  transitionsBuilder: (
      BuildContext context,
      Animation<double> animation,
      Animation<double> secondaryAnimation,
      Widget child,
  ) {
    return SlideTransition(
      position: Tween<Offset>(
        begin: const Offset(0.0, 1.0),
        end: Offset.zero,
      ).animate(animation),
      child: SlideTransition(
        position: Tween<Offset>(
          begin: Offset.zero,
          end: const Offset(0.0, 1.0),
        ).animate(secondaryAnimation),
        child: child,
      ),
     );
  },
)
```

{@end-tool}

实际使用中,`secondaryAnimation` 用得相当少。

该方法的参数如下：

- `context`：构建该路由所在的 context。
- [animation]：当 [Navigator] 将一个路由压入其堆栈顶部时,新路由的主 [animation] 会从 0.0 运行到 1.0。当 [Navigator] 弹出最顶层路由时,该动画会从 1.0 运行到 0.0。
- [secondaryAnimation]：当 Navigator 将新路由压入其堆栈顶部时,原本处于最顶层路由的 [secondaryAnimation] 会从 0.0 运行到 1.0。当 [Navigator] 弹出最顶层路由时,其下方路由的 [secondaryAnimation] 会从 1.0 运行到 0.0。
- `child`：页面内容,由 [buildPage] 返回。

另请参阅：

- [buildPage],用于描述页面的实际内容,其结果会被传给该方法的 `child` 参数。

### registerPopEntry

```dart
void registerPopEntry(PopEntry<Object?> popEntry)
```

在该路由中注册一个 [PopEntry] 的存在。

以这种方式注册的 [PopEntry] 实例,会在路由被弹出或有弹出尝试时,调用其 [PopEntry.onPopInvokedWithResult] 回调。它们也能够通过这个路由的 [popDisposition] 方法,借助 [PopEntry.canPopNotifier] 来阻止弹出操作。

另请参阅：

- [unregisterPopEntry],执行相反的操作。

### removeScopedWillPopCallback

```dart
void removeScopedWillPopCallback(WillPopCallback callback)
```

移除由 [willPop] 运行的回调之一。

另请参阅：

- [Form],它提供了一个使用该机制的 `onWillPop` 回调。
- [addScopedWillPopCallback],用于向 [willPop] 检查的列表添加回调。

### setState

```dart
void setState(VoidCallback fn)
```

安排一次对 [buildTransitions] 的调用。

每当需要更改 [ModalRoute] 对象的内部状态时,应该在传给 [setState] 的函数中进行更改,例如：

```dart
setState(() { _myState = newValue; });
```

如果直接更改状态而不调用 [setState],该路由就不会被安排重建,意味着其渲染结果不会更新。

### unregisterPopEntry

```dart
void unregisterPopEntry(PopEntry<Object?> popEntry)
```

在该路由的 widget 子树中取消注册一个 [PopEntry]。

另请参阅：

- [registerPopEntry],执行相反的操作。

### willPop

```dart
Future<RoutePopDisposition> willPop()
```

override
如果通过 [addScopedWillPopCallback] 添加的任意回调返回 false 或 null,则返回 [RoutePopDisposition.doNotPop]。如果它们全部返回 true,则返回基类 [Route.willPop] 的结果。这些回调会按添加顺序被调用,并且只有在之前所有回调都返回 true 的情况下才会被调用。

通常不会重写该方法,因为应用一般不会直接创建模态路由,而是使用 [showDialog] 之类的更高层原语。作用域内的 [WillPopCallback] 列表使得 ModalRoute 的子类能够共同决定 [willPop] 的值。

另请参阅：

- [Form],它提供了一个使用该机制的 `onWillPop` 回调。
- [addScopedWillPopCallback],用于向该方法检查的列表添加一个回调。
- [removeScopedWillPopCallback],用于从该方法检查的列表中移除一个回调。
