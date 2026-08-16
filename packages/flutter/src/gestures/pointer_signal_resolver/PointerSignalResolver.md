---
title: PointerSignalResolver
slug: PointerSignalResolver-class
---

当多个监听器都希望处理指针信号事件时，用于调解应由哪个监听器来处理这些事件的争议。

指针信号（例如 [PointerScrollEvent]）是即时发生的，因此与参与手势竞技场（gesture arena）的事件不同，指针信号总是在事件分发结束时才被解析。然而，如果有意处理这些信号事件的对象直接处理它们，就会导致诸如组件树中多个 [Scrollable] 组件都响应同一个鼠标滚轮事件之类的问题。使用此类后，这些事件只会分发给第一个注册的处理器，而这个处理器对应的正是组件树中层级最深的那个组件。

要使用此类，对象应像下面这样注册其事件处理器：

```dart
void handleSignalEvent(PointerSignalEvent event) {
  GestureBinding.instance.pointerSignalResolver.register(event, (PointerSignalEvent event) {
    // handle the event...
  });
}
```

{@tool dartpad}
下面这个示例展示了使用与不使用该解析器的效果差异。

当此示例设置为 _不_ 使用该解析器时，在外层方框上触发鼠标滚轮只会使外层方框改变颜色，但在内层方框上触发鼠标滚轮会使外层和内层方框 _同时_ 改变颜色（因为它们都接收到了该事件）。

当此示例设置为 _使用_ 该解析器时，触发鼠标滚轮时只有光标正下方的方框会改变颜色。

** See code in examples/api/lib/gestures/pointer_signal_resolver/pointer_signal_resolver.0.dart **
{@end-tool}

## 实例方法

### register

```dart
void register(
  PointerSignalEvent event,
  PointerSignalResolvedCallback callback,
)
```

注册对处理 [event] 的意向。

在事件跨组件树分发的过程中，此方法可能会针对同一个 `event` 被多次调用（通常来自组件树的不同部分），每次调用带有不同的 `callback`。分发完成后，[GestureBinding] 会调用 [resolve]，并调用第一个注册的回调。

调用 `callback` 时会传入一个参数，即 `event`。

针对某个特定 `event` 调用了 [register] 方法后，在 [resolve] 被调用之前，不得为其他 `event` 调用此方法。同一时刻只能有一次事件消歧在进行中。在正常使用中，这是通过仅在事件正被主动分发时（例如在 [Listener.onPointerSignal] 中）才为其注册回调来实现的。

有关此方法的用法示例，请参阅 [PointerSignalResolver] 类的文档。

### resolve

```dart
void resolve(PointerSignalEvent event)
```

解析该事件，如果存在已注册的回调，则调用第一个注册的回调。

框架完成指针信号事件的分发后，[GestureBinding] 会调用此方法。
