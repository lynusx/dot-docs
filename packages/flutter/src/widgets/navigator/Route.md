---
title: Route
slug: Route-class
---

对由 [Navigator] 管理的条目的一种抽象。

这个类定义了 navigator 与被压入、出栈的"路由"之间的抽象接口。大多数路由都有视觉表现，它们会用一个或多个 [OverlayEntry] 对象将其放置在 navigator 的 [Overlay] 中。

关于如何在导航中使用 [Route] 的更多说明（包括代码示例），请参阅 [Navigator]。

关于以平台自适应过渡方式替换整个屏幕的路由，请参阅 [MaterialPageRoute]。

如果 [settings] 是 [Page] 的子类，该路由就可以归属于某个页面。与无页面路由相对，基于页面的路由是在 [Navigator.pages] 更新期间由 [Page.createRoute] 创建的。与该路由关联的页面在路由的生命周期内可能会发生变化。如果 [Navigator] 更新了该路由的页面，它会调用 [changedInternalState] 来通知该路由页面已更新。

类型参数 `T` 是该路由的返回类型，会被 [currentResult]、[popped] 和 [didPop] 使用。如果该路由不返回值，可以使用 `void` 类型。

## 构造函数

### new

```dart
Route({RouteSettings? settings, bool? requestFocus})
```

初始化该 [Route]。

如果未提供 [settings]，则会改用一个空的 [RouteSettings] 对象。

{@template flutter.widgets.navigator.Route.requestFocus}
如果未提供 [requestFocus]，则会改用 [Navigator.requestFocus] 的值。
{@endtemplate}

## 实例属性

### currentResult

无 setter
当此路由被出栈（参阅 [Navigator.pop]）时，如果没有指定结果，或结果为 null，就会改用这个值。

这个兜底行为是由 [didComplete] 实现的：当传给该方法的参数为 null 时，就会使用此值。

### hasActiveRouteBelow

无 setter
此路由下方是否至少存在一个活跃路由。

### isActive

无 setter
此路由是否处于 navigator 上。

如果该路由不仅是活跃的，还是当前路由（最顶层路由），那么 [isCurrent] 也会为 true。如果它是第一个路由（最底层路由），那么 [isFirst] 也会为 true。

如果上方有一个完全不透明的路由，那么此路由虽然处于活跃状态，但不会被渲染。甚至有可能出现路由处于活跃状态、但其内部的有状态组件尚未被实例化的情况，参阅 [ModalRoute.maintainState]。

### isCurrent

无 setter
此路由是否是 navigator 上最顶层的路由。

如果此项为 true，那么 [isActive] 也为 true。

### isFirst

无 setter
此路由是否是 navigator 上最底层的活跃路由。

如果 [isFirst] 和 [isCurrent] 同时为 true，那么这就是 navigator 上唯一的路由（此时 [isActive] 也会为 true）。

### navigator

无 setter
此路由所在的 navigator（如果有的话）。

### overlayEntries

无 setter
此路由的 overlay 条目。

这些条目通常由 [install] 填充。[Navigator] 负责将它们添加到 [Overlay] 中，以及从中移除。

[install] 被调用之后，此列表中必须至少有一个条目。

如果该路由在历史记录中被移动，[Navigator] 会负责让这些条目保持在一起。

### popDisposition

无 setter
返回当此 [Route] 是当前路由（[isCurrent]）时，调用 [Navigator.maybePop] 是否应该产生任何行为。

通常会用 [Navigator.maybePop] 而不是 [Navigator.pop] 来处理系统返回按钮——前提是它没有被 [SystemNavigator.setFrameworkHandlesBack] 禁用。

默认情况下，如果某个 [Route] 是历史记录中的第一个路由（即 [isFirst] 为 true），它会报告出栈应该被向上冒泡（[RoutePopDisposition.bubble]）。这种行为可以防止用户把第一个路由从历史记录中出栈后被困在一片空白屏幕上；取而代之的是，更大范围的作用域会被出栈（例如应用退出，让用户回到上一个应用）。

在其他情况下，默认行为是接受出栈（[RoutePopDisposition.pop]）。

第三种可能的值是 [RoutePopDisposition.doNotPop]，它会导致出栈请求被完全忽略。

另请参阅：

- [Form]，它提供了一个功能类似的 [Form.canPop] 布尔值。
- [PopScope]，一个提供拦截返回按钮方式的组件。
- [Page.canPop]，[Page] 影响此属性的一种方式。

### popped

无 setter
一个在此路由从 navigator 出栈时完成的 future。

该 future 会以传给 [Navigator.pop] 的值（如果有的话）完成，否则以 [currentResult] 的值完成。关于这个话题的更多讨论请参阅 [didComplete]。

### requestFocus

无 setter
路由状态更新时，如果当前路由处于顶层，就请求获取焦点。

如果未在构造函数中提供，则会改用 [Navigator.requestFocus]。

### restorationScopeId

无 setter
用于此路由周围 [RestorationScope] 的恢复作用域 ID。

如果当前禁用了该路由的状态恢复，恢复作用域 ID 就为 null。

如果恢复作用域 ID 在路由的生命周期内发生变化（例如因为恢复功能被启用或禁用），[ValueListenable] 会通知其监听者。举例来说，当路由正在过渡离开屏幕时，该 ID 会变为 null，从而触发此字段上的通知。此时，就状态恢复而言，该路由被视为已不再存在，其状态也不会被恢复。

### settings

无 setter
此路由的设置。

详情请参阅 [RouteSettings]。

设置可能会在路由的生命周期内发生变化。如果设置发生变化，路由的 overlay 会被标记为脏（参阅 [changedInternalState]）。

如果该路由是从 [Navigator.pages] 列表中的某个 [Page] 创建的，那么此值就会是一个 [Page] 子类，并且每当 [Navigator.pages] 中对应的 [Page] 发生变化时，它都会随之更新。一旦该 [Route] 从历史记录中移除，此值就会停止更新（并保留其最后一次的值）。

### willHandlePopInternally

无 setter
调用 [didPop] 是否会返回 false。

## 实例方法

### changedExternalState

```dart
void changedExternalState()
```

每当 [Navigator] 以某种可能影响路由的方式更新时被调用，用以表明该路由也可能需要重建。

每当 [NavigatorState] 的 [State.widget] 发生变化时（如 [State.didUpdateWidget] 中那样），例如因为 [MaterialApp] 已被重建，[Navigator] 就会调用此方法。这确保了直接引用构建 [MaterialApp] 的那个组件状态的路由，会在该组件重建时得到通知——否则很难通知这些路由，让它们知道自己依赖的状态可能已经改变。

每当 [Navigator] 的依赖发生变化时（如 [State.didChangeDependencies] 中那样），此方法也会被调用。这使得路由可以使用 [Navigator] 的 context（[NavigatorState.context]）——例如在 [ModalRoute.barrierColor] 中——并据此更新。

[ModalRoute] 子类重写了此方法，以强制重建遮罩层（barrier overlay）。

另请参阅：

- [changedInternalState]，与此方法作用相同，但针对的是路由内部状态的变化。

### changedInternalState

```dart
void changedInternalState()
```

每当路由的内部状态发生变化时被调用。

每当 [willHandlePopInternally]、[didPop]、[ModalRoute.offstage] 或路由的其他内部状态发生值变化时，都应该调用此方法。例如，[ModalRoute] 会用它通过其继承组件（InheritedWidget）把新信息报告给该路由的任何子组件。

另请参阅：

- [changedExternalState]，当 [Navigator] 以某种可能影响路由的方式更新时会调用此方法。

### didAdd

```dart
void didAdd()
```

在 [install] 之后、路由被添加到 navigator 时调用。

当路由不带任何压入过渡直接出现在屏幕上时，会调用此方法而不是 [didPush]。

[didChangeNext] 和 [didChangePrevious] 方法通常会在此方法被调用后立即被调用。

### didChangeNext

```dart
void didChangeNext(Route<dynamic>? nextRoute)
```

此路由的下一个路由已变更为给定的新路由。

只要该路由仍在历史记录中，每当下一个路由因任何原因发生变化时，包括路由首次被添加到 [Navigator]（例如通过 [Navigator.push]）时，都会在该路由上调用此方法，但会调用 [didPopNext] 的情况除外。

如果没有新的下一个路由（即 [isCurrent] 为 true），`nextRoute` 参数将为 null。

### didChangePrevious

```dart
void didChangePrevious(Route<dynamic>? previousRoute)
```

此路由的上一个路由已变更为给定的新路由。

只要该路由仍在历史记录中，每当上一个路由因任何原因发生变化时，都会在该路由上调用此方法，但该路由自身刚被压入之后的情况除外（这种情况下会改为调用 [didPush] 或 [didReplace]）。

如果没有上一个路由（即 [isFirst] 为 true），`previousRoute` 参数将为 null。

### didComplete

```dart
void didComplete(T? result)
```

该路由被出栈，或以某种较为平缓的方式被移除。

此方法由 [didPop] 调用，也会在响应 [NavigatorState.pushReplacement] 时被调用。如果没有调用 [didPop]，就必须立即调用 [NavigatorState.finalizeRoute] 方法，并且不会运行任何退出动画。

[popped] future 由此方法完成。`result` 参数指定该 future 要以什么值完成，除非它为 null，此时会改用 [currentResult]。

此方法应该在出栈动画（如果有的话）发生之前被调用，不过在某些情况下，动画可能会在路由被确定要出栈之前就由用户驱动——这种情况在 iOS 风格的返回手势中尤其可能发生。参阅 [NavigatorState.didStartUserGesture]。

### didPop

```dart
bool didPop(T? result)
```

收到了一个出栈该路由的请求。如果该路由能够在内部处理这个请求（例如因为它拥有自己的内部状态栈），就返回 false；否则返回 true（通过返回调用 `super.didPop` 的值）。返回 false 会阻止 [NavigatorState.pop] 的默认行为。

当此函数返回 true 时，navigator 会把该路由从历史记录中移除，但尚不会调用 [dispose]。相反，调用 [NavigatorState.finalizeRoute] 是该路由自身的职责，[NavigatorState.finalizeRoute] 会转而在该路由上调用 [dispose]。这个顺序让路由可以在出栈之后、被销毁之前执行退出动画（或其他某种视觉效果）。

此方法应该调用 [didComplete] 来解决 [popped] future（默认实现也仅做了这件事）；路由不应该在此之前等待其退出动画完成。

关于 `result` 参数的讨论，请参阅 [popped]、[didComplete] 和 [currentResult]。

### didPopNext

```dart
void didPopNext(Route<dynamic> nextRoute)
```

位于此路由上方的给定路由已从 navigator 出栈。

此路由现在成为当前路由（[isCurrent] 现在为 true），并且不存在下一个路由。

### didPush

```dart
TickerFuture didPush()
```

在 [install] 之后、路由被压入 navigator 时调用。

返回值会在压入过渡完成时被 resolve。

当路由不带任何压入过渡直接出现在屏幕上时，会调用 [didAdd] 方法而不是 [didPush]。

[didChangeNext] 和 [didChangePrevious] 方法通常会在此方法被调用后立即被调用。

### didReplace

```dart
void didReplace(Route<dynamic>? oldRoute)
```

在 [install] 之后、路由在 navigator 中替换了另一个路由时调用。

[didChangeNext] 和 [didChangePrevious] 方法通常会在此方法被调用后立即被调用。

### dispose

```dart
void dispose()
```

释放该对象使用的所有资源。

此方法不应该把它的 [overlayEntries] 从 [Overlay] 中移除，这是该对象所有者的职责。

调用此方法之后，该对象就不再处于可用状态，应当被丢弃。

此方法只应由该对象的所有者调用；通常 [Navigator] 拥有某个路由，因此会在该路由被移除时调用此方法，之后该路由就不再被 navigator 引用。

### install

```dart
void install()
```

在路由被插入 navigator 时调用。

用此方法填充 [overlayEntries]。[install] 被调用之后，此列表中必须至少有一个条目。[Navigator] 会负责把它们添加到 [Overlay] 中，或者通过调用 [OverlayEntry.remove] 将它们移除。

### onPopInvoked

```dart
void onPopInvoked(bool didPop)
```

在路由的出栈操作被处理之后调用。

即使出栈被取消（例如被某个 [PopScope] 组件取消），此方法仍然会被调用。`didPop` 参数表明返回导航是否真正成功发生。

### onPopInvokedWithResult

```dart
void onPopInvokedWithResult(bool didPop, T? result)
```

{@template flutter.widgets.navigator.onPopInvokedWithResult}
在路由的出栈操作被处理之后调用。

即使出栈被取消（例如被某个 [PopScope] 组件取消），此方法仍然会被调用。`didPop` 参数表明返回导航是否真正成功发生。
{@endtemplate}

### willPop

```dart
Future<RoutePopDisposition> willPop()
```

返回当此 [Route] 是当前路由（[isCurrent]）时，调用 [Navigator.maybePop] 是否应该产生任何行为。

通常会用 [Navigator.maybePop] 而不是 [Navigator.pop] 来处理系统返回按钮。

默认情况下，如果某个 [Route] 是历史记录中的第一个路由（即 [isFirst] 为 true），它会报告出栈应该被向上冒泡（[RoutePopDisposition.bubble]）。这种行为可以防止用户把第一个路由从历史记录中出栈后被困在一片空白屏幕上；取而代之的是，更大范围的作用域会被出栈（例如应用退出，让用户回到上一个应用）。

在其他情况下，默认行为是接受出栈（[RoutePopDisposition.pop]）。

第三种可能的值是 [RoutePopDisposition.doNotPop]，它会导致出栈请求被完全忽略。

另请参阅：

- [Form]，它提供了一个使用此机制的 [Form.onWillPop] 回调。
- [WillPopScope]，另一个提供拦截返回按钮方式的组件。
