---
title: ScrollNotificationObserver
slug: ScrollNotificationObserver-class
---

当后代滚动时，通知其监听器。

要为一个 [ScrollNotificationObserver] 祖先添加监听器：

```dart
ScrollNotificationObserver.of(context).addListener(_listener);
```

要从一个 [ScrollNotificationObserver] 祖先移除监听器：

```dart
ScrollNotificationObserver.of(context).removeListener(_listener);
```

共享同一个祖先 [ScrollNotificationObserver] 的有状态组件，通常会在 [State.didChangeDependencies] 中添加监听器（如有需要先移除旧的），并在其 [State.dispose] 方法中移除监听器。

任何符合 [ScrollNotificationCallback] 签名的函数都可以充当监听器：

```dart
// (e.g. in a stateful widget)
void _listener(ScrollNotification notification) {
  // Do something, maybe setState()
}
```

该组件与 [NotificationListener] 类似。它支持一个监听器列表，而不仅仅是单个监听器，并且其监听器的运行是无条件的，不需要通过布尔返回值来控制是否继续冒泡。

{@tool dartpad}
此示例展示了一个“滚动到顶部”按钮，它使用 [ScrollNotificationObserver] 监听来自 [ListView] 的滚动通知。该按钮仅在用户向下滚动后才可见。按下该按钮时，会以动画方式将 [ListView] 的滚动位置带回顶部。

** See code in examples/api/lib/widgets/scroll_notification_observer/scroll_notification_observer.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const ScrollNotificationObserver({Key? key, required Widget child})
```

创建一个 [ScrollNotificationObserver]。

## 静态方法

### maybeOf

```dart
ScrollNotificationObserverState? maybeOf(BuildContext context)
```

包含给定上下文的、该类的最近实例。

如果没有包含它的 [ScrollNotificationObserver] 组件，则返回 null。

调用此方法会在 [context] 中最近的 [ScrollNotificationObserver]（如果存在的话）上建立一个依赖关系。

另请参阅：

- [ScrollNotificationObserver.of]，与此方法类似，但在找不到 [ScrollNotificationObserver] 祖先时会触发断言。

### of

```dart
ScrollNotificationObserverState of(BuildContext context)
```

包含给定上下文的、该类的最近实例。

如果找不到祖先，该方法在调试模式下会触发断言，在发布模式下会抛出异常。

调用此方法会在 [context] 中最近的 [ScrollNotificationObserver] 上建立一个依赖关系。

另请参阅：

- [ScrollNotificationObserver.maybeOf]，与此方法类似，但在找不到 [ScrollNotificationObserver] 祖先时会返回 null。

## 实例属性

### child

该组件下方的子树。
