---
title: Notification
slug: Notification-class
---

一种可以在组件树中向上冒泡的通知。

可以使用 `is` 运算符检查通知的 [runtimeType]，从而判断该通知的具体类型。

要监听子树中的通知，请使用 [NotificationListener]。

要发送通知，请对想要发送的通知调用 [dispatch]。该通知会被投递给给定 [BuildContext] 的所有祖先节点中、具有相应类型参数的 [NotificationListener] 组件。

{@tool dartpad}
该示例展示了一个监听 [ScrollNotification] 通知的 [NotificationListener] 组件。当 [NestedScrollView] 中发生滚动事件时，该组件会收到通知。这些事件可能是 [ScrollStartNotification] 或 [ScrollEndNotification]。

** 参见 examples/api/lib/widgets/notification_listener/notification.0.dart 中的代码 **
{@end-tool}

另请参阅：

- [ScrollNotification]：描述了该通知的生命周期。
- [ScrollStartNotification]：返回滚动的起始位置。
- [ScrollEndNotification]：返回滚动的结束位置。
- [NestedScrollView]：用于创建嵌套滚动视图。

## 构造函数

### new

```dart
const Notification()
```

抽象常量构造函数。该构造函数使子类得以提供常量构造函数，从而可以在常量表达式中使用。

## 实例方法

### debugFillDescription

```dart
void debugFillDescription(List<String> description)
```

向给定的描述中添加额外信息，供 [toString] 使用。

该方法让子类之间更容易协调，从而提供高质量的 [toString] 实现。[Notification] 基类的 [toString] 实现会调用 [debugFillDescription]，从子类收集有用信息并纳入其返回值中。

该方法的实现应以调用父类方法开始，即 `super.debugFillDescription(description)`。

### dispatch

```dart
void dispatch(BuildContext? target)
```

在给定的构建上下文处，开始让该通知冒泡。

该通知会被投递给给定 [BuildContext] 的所有祖先节点中、具有相应类型参数的 [NotificationListener] 组件。如果 [BuildContext] 为 null，则不会发送该通知。
