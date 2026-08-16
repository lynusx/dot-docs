---
title: BackButtonDispatcher
slug: BackButtonDispatcher-class
---

在支持返回按钮的平台（例如 Android）上，当用户点击返回按钮时向 [Router] 报告。

当 [Router] 组件嵌套时，可以考虑使用 [ChildBackButtonDispatcher]，并把父级 [BackButtonDispatcher] 传给它，这样返回按钮请求就会被分发到合适的 [Router]。要让这套机制正常工作，关键在于：每当某个 [Router] 认为自己应该接收返回按钮消息时（例如用户在其内部点击之后），都要在它的 [BackButtonDispatcher]（或 [ChildBackButtonDispatcher]）实例上调用 [takePriority]。

该类接受一个回调，该回调必须返回 [Future<bool>]。回调的语义与 [WidgetsBindingObserver.didPopRoute] 一致：如果能够处理该弹出请求，回调应返回一个最终完成为 true 的 future；否则返回完成为 false 的 future。

## 实例方法

### createChildBackButtonDispatcher

```dart
ChildBackButtonDispatcher createChildBackButtonDispatcher()
```

创建一个作为此返回按钮分发器直接子级的 [ChildBackButtonDispatcher]。

要参与处理弹出路由请求，需要在通过此方法创建的 [ChildBackButtonDispatcher] 上调用 [takePriority]。

当此返回按钮分发器处理弹出路由请求时，会把请求传播给已调用过 [takePriority] 方法的直接子级。如果存在多个候选者，最近一个调用 [takePriority] 的子级将赢得处理该请求的权利。如果这个最新的子级没有处理该请求（即在 [ChildBackButtonDispatcher.notifiedByParent] 中返回了 false 的 future），那么第二新的子级将获得处理权。此分发器会持续寻找下一个候选者，直到没有更多候选者为止，最终自行处理该请求。

### deferTo

```dart
void deferTo(ChildBackButtonDispatcher child)
```

将指定子级标记为优先于此对象和其他子级。

这会使 [invokeCallback] 转而委托给指定子级处理，而不是调用此对象自身的回调。

子级会存放在一个列表中，因此如果使用 [forget] 移除当前子级，之前的子级会重新取代它的位置。调用 [takePriority] 时，该列表会被清空。

如果在未先调用 [forget] 的情况下再次调用此方法，会把该子级移回列表头部。

[BackButtonDispatcher] 必须先注册监听器，才能被告知要委托给某个子级处理。

### forget

```dart
void forget(ChildBackButtonDispatcher child)
```

使指定子级从此对象可能委托的子级列表中移除，效果如同从未对该子级调用过 [deferTo]。

对每个子级，此方法只应调用一次，即便 [deferTo] 曾针对该子级被多次调用。

如果列表中不再有子级，此对象将停止向其子级委托。（这与调用 [takePriority] 不同：如果此对象本身是一个 [ChildBackButtonDispatcher]，[takePriority] 还会额外尝试从其父级夺取优先权，而移除最后一个子级不会这样做。）

### invokeCallback

```dart
Future<bool> invokeCallback(Future<bool> defaultValue)
```

override
处理弹出路由请求。

此方法按逆序遍历子级列表，并对它们调用 [ChildBackButtonDispatcher.notifiedByParent]。如果其中任意一个处理了该请求（即返回了值为 true 的 future），此方法就会返回该 future 并退出。否则会继续尝试下一个子级，直到某个子级处理了该请求。如果所有子级都没有处理该请求，此返回按钮分发器将尝试自行处理。它的处理方式是通知路由器（router），路由器随即调用 [RouterDelegate.popRoute] 并返回其结果。

要决定此返回按钮分发器是否处理弹出路由请求，可以重写传给路由器（配合此分发器使用）的路由委托的 [RouterDelegate.popRoute]，使其返回值为 true 或 false 的 future。

### takePriority

```dart
void takePriority()
```

让此 [BackButtonDispatcher] 在其同级中获得优先权。

如果一个 [BackButtonDispatcher] 既没有父级也没有子级，调用此方法不会产生任何效果。但如果一个 [BackButtonDispatcher] 确实有父级或子级，此方法会使该对象成为父级原本会通知其回调时，实际负责分发通知的对象。

[BackButtonDispatcher] 必须先注册监听器，才能被告知要获得优先权。
