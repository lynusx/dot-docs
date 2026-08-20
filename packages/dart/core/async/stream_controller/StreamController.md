---
title: StreamController
slug: StreamController-class
---

一个控制器，连同它所控制的流。

此控制器允许在其 [stream] 上发送数据、错误和完成事件。

此类可用于创建一个简单的流，供他人监听，并向该流推送事件。

可以检查该流是否处于暂停状态，以及是否有订阅者，还可以在这两者发生变化时获取回调通知。

示例：

```dart
final streamController = StreamController(
  onPause: () => print('Paused'),
  onResume: () => print('Resumed'),
  onCancel: () => print('Cancelled'),
  onListen: () => print('Listens'),
);

streamController.stream.listen(
  (event) => print('Event: $event'),
  onDone: () => print('Done'),
  onError: (error) => print(error),
);
```

要检查该流是否有订阅者，使用 [hasListener]。

```dart continued
var hasListener = streamController.hasListener; // true
```

要向流发送数据事件，使用 [add] 或 [addStream]。

```dart continued
streamController.add(999);
final stream = Stream<int>.periodic(
    const Duration(milliseconds: 200), (count) => count * count).take(4);
await streamController.addStream(stream);
```

要向流发送错误事件，使用 [addError] 或 [addStream]。

```dart continued
streamController.addError(Exception('Issue 101'));
await streamController.addStream(Stream.error(Exception('Issue 404')));
```

要检查该流是否已关闭，使用 [isClosed]。

```dart continued
var isClosed = streamController.isClosed; // false
```

要关闭该流，使用 [close]。

```dart continued
await streamController.close();
isClosed = streamController.isClosed; // true
```

## 构造函数

### new

```dart
StreamController({
  void onListen()?,
  void onPause()?,
  void onResume()?,
  FutureOr<void> onCancel()?,
  bool sync = false,
})
```

一个控制器，其 [stream] 只支持单个订阅者。

如果 [sync] 为 true，返回的流控制器就是一个 [SynchronousStreamController]，使用时必须格外小心谨慎，以免破坏 [Stream] 的约定。如有疑虑，请使用非同步版本。

使用异步控制器不会产生错误行为，但错误地使用同步控制器可能会导致原本正确的程序出现问题。

同步控制器仅用于优化事件传播——即某个异步事件立即触发另一个事件的场景。除非能保证对 [add] 或 [addError] 的调用发生在不会破坏 `Stream` 不变式的位置，否则不应使用同步控制器。

仅在需要转发（可能经过转换的）来自另一个流或另一个 future 的事件时才使用同步控制器。

在有订阅者开始监听之前（通过 [onListen] 回调开始产生事件），流应处于空闲状态。当没有用户监听该流时，流不应泄漏资源（例如 WebSocket 连接）。

在有订阅者注册之前，控制器会缓冲所有传入的事件，但此特性只应在极少数情况下使用。

流暂停时会调用 [onPause] 函数；流恢复时会调用 [onResume]。

流收到监听者时会调用 [onListen] 回调；监听者结束订阅时会调用 [onCancel]。如果 [onCancel] 需要执行异步操作，它应返回一个 future，该 future 会在取消操作完成时完成。

如果流在控制器需要数据之前就被取消，[onResume] 调用可能不会被执行。

### broadcast

```dart
StreamController.broadcast({
  void onListen()?,
  void onCancel()?,
  bool sync = false,
})
```

一个控制器，其 [stream] 可以被多次监听。

由 [stream] 返回的 [Stream] 是一个广播流，可以被多次监听。

在有订阅者开始监听之前（通过 [onListen] 回调开始产生事件），流应处于空闲状态。当没有用户监听该流时，流不应泄漏资源（例如 WebSocket 连接）。

广播流在没有监听者时不会缓冲事件。

当调用 [add]、[addError] 或 [close] 时，控制器会把事件分发给所有当前已订阅的监听者。在前一次调用尚未返回之前，不允许再次调用 `add`、`addError` 或 `close`。该控制器没有任何内部事件队列，如果添加事件或错误时没有任何监听者，事件将直接被丢弃。

每个监听者的订阅都是独立处理的：如果某个订阅暂停，只有该暂停中的监听者会受到影响。暂停中的监听者会在内部缓冲事件，直到恢复或被取消。

如果 [sync] 为 true，在 [add]、[addError] 或 [close] 调用期间，事件可能会由该流的订阅直接触发。返回的流控制器是一个 [SynchronousStreamController]，使用时必须格外小心谨慎，以免破坏 [Stream] 的约定。关于何时可以使用同步分发，可参见 [Completer.sync] 中的相关说明。如有疑虑，请让控制器保持非同步。

如果 [sync] 为 false，事件总是会在稍后的时间点触发，即添加事件的代码执行完毕之后。在这种情况下，对于多个监听者何时收到事件不做任何保证，只保证每个监听者都会按正确顺序收到所有事件。每个订阅是单独处理事件的。如果在有两个监听者的异步控制器上发送两个事件，其中一个监听者可能会在另一个监听者收到任何事件之前就先收到这两个事件。监听者必须在事件发起时（即调用 [add] 时）以及事件随后投递时都处于订阅状态，才能收到该事件。

第一个监听者订阅时会调用 [onListen] 回调；当不再有任何活跃的监听者时会调用 [onCancel]。如果在 [onCancel] 被调用之后又添加了新的监听者，[onListen] 会再次被调用。

## 实例属性

### done

no setter
一个 future，它会在流控制器完成事件发送后完成。

这种情况发生在完成事件已发送时，或者单订阅流上的订阅者被取消时。

在发送完成事件时存在的所有监听者都停止监听之前，流控制器不会完成返回的 future。监听者在被取消，或已处理完完成事件后，才算停止监听。暂停中的监听者不会处理完成事件，直到它恢复为止，因此返回的 Future 的完成会被延迟，直到所有暂停中的监听者都已恢复或被取消。

如果非广播流上没有监听者，或者监听者暂停后从未恢复，完成事件将不会被发送，此 future 也永远不会完成。

### hasListener

no setter
该 [Stream] 上是否有订阅者。

### isClosed

no setter
该流控制器是否已关闭、不再接受添加更多事件。

调用 [close] 方法会使控制器变为已关闭状态。已关闭的控制器无法再通过调用 [add] 或 [addError] 添加新事件。

如果控制器已关闭，“完成”事件可能尚未投递，但已经被安排投递，此时再添加更多事件为时已晚。

### isPaused

no setter
该订阅是否需要缓冲事件。

如果控制器的流有一个监听者且该监听者已暂停，或者该流尚未收到任何监听者，就属于这种情况。在这种情况下，控制器同样被视为处于暂停状态。

广播流控制器永远不会被视为处于暂停状态。它总是把事件转发给所有未取消的订阅（如果存在的话），并让各个订阅自行处理暂停和缓冲。

### onCancel

流被取消时调用的回调。

可以设为 `null`，此时不会触发任何回调。

### onListen

流被监听时调用的回调。

可以设为 `null`，此时不会触发任何回调。

### onPause

流暂停时调用的回调。

可以设为 `null`，此时不会触发任何回调。

广播流控制器不支持与暂停相关的回调。

### onResume

流恢复时调用的回调。

可以设为 `null`，此时不会触发任何回调。

广播流控制器不支持与暂停相关的回调。

### sink

no setter
返回此对象的一个视图，该视图只暴露 [StreamSink] 接口。

### stream

no setter
此控制器所控制的流。

## 实例方法

### add

```dart
void add(T event)
```

发送一个数据事件 [event]。

监听者会在稍后的微任务中收到此事件。

请注意，同步控制器（通过向 `StreamController` 构造函数的 `sync` 参数传入 true 创建）会立即投递事件。由于这一行为违反了此处所述的约定，同步控制器只应按照文档中所描述的方式使用，以确保投递的事件在*表现上*始终如同是在单独的微任务中投递的一样。

### addError

```dart
void addError(Object error, [StackTrace? stackTrace])
```

发送或排入一个错误事件。

监听者会在稍后的微任务中收到此事件。使用 `sync` 控制器可以改变这一行为。但请注意，同步控制器必须满足构造函数文档中所述的前提条件。

### addStream

```dart
Future addStream(Stream<T> source, {bool? cancelOnError})
```

从 [source] 接收事件，并将其放入此控制器的流中。

返回一个 future，它会在源流结束时完成。

在返回的 future 完成之前，不得直接通过 [add]、[addError]、[close] 或 [addStream] 向此控制器添加事件。

数据事件和错误事件都会被转发到此控制器的流中。源流上的完成事件会结束此次 `addStream` 操作，并使返回的 future 完成。

如果 [cancelOnError] 为 `true`，则只有 [source] 上的第一个错误会被转发到控制器的流中，此次 `addStream` 会随之结束。如果 [cancelOnError] 为 false，则所有错误都会被转发，只有完成事件才会结束此次 `addStream`。如果省略 [cancelOnError] 或将其设为 `null`，默认值为 `false`。

### close

```dart
Future close()
```

关闭该流。

无法再向已关闭的流添加更多事件。

返回的 future 与 [done] 所提供的是同一个 future。它会在该流的监听者完成事件发送后完成，这种情况发生在完成事件已发送时，或者单订阅流上的订阅者被取消时。

在发送完成事件时存在的所有监听者都停止监听之前，流控制器不会完成返回的 future。监听者在被取消，或已处理完完成事件后，才算停止监听。暂停中的监听者不会处理完成事件，直到它恢复为止，因此返回的 Future 的完成会被延迟，直到所有暂停中的监听者都已恢复或被取消。

如果没有人监听非广播流，或者监听者暂停后从未恢复，完成事件将不会被发送，此 future 也永远不会完成。
