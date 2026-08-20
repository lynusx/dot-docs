---
title: EventSink
slug: EventSink-class
---

支持添加错误的 [Sink]。

这使得它适合用于捕获异步计算的结果，这类结果既可能以一个值完成，也可能以一个错误完成。

[EventSink] 专为处理来自 [Stream] 的异步事件而设计。例如，参见 [Stream.eventTransformed]，它使用 `EventSink` 来转换事件。

## 实例方法

### add

```dart
void add(T event)
```

向该 sink 添加一个数据事件 [event]。

不得在已关闭的 sink 上调用。

### addError

```dart
void addError(Object error, [StackTrace? stackTrace])
```

向该 sink 添加一个错误 [error]。

不得在已关闭的 sink 上调用。

### close

```dart
void close()
```

关闭该 sink。

允许多次调用此方法，但多余的调用不会产生任何效果。

在调用此方法之后，不得再调用 [add] 或 [addError]。
