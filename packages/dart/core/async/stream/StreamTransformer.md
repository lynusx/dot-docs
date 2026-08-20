---
title: StreamTransformer
slug: StreamTransformer-class
---

转换一个流。

当在某个流上调用 [Stream.transform] 方法并传入一个 [StreamTransformer] 时，该流会调用所提供转换器的 [bind] 方法。得到的结果流随后由 [Stream.transform] 方法返回。

从概念上讲，转换器就是一个从 [Stream] 到 [Stream] 的函数，只是被封装到了一个类中。

编写可以多次使用的转换器是一种良好实践。

[Stream] 上其他所有转换方法，例如 [Stream.map]、[Stream.where] 或 [Stream.expand]，都可以基于 [Stream.transform] 实现。因此 [StreamTransformer] 非常强大，但使用起来往往也更复杂一些。

[StreamTransformer.fromHandlers] 构造函数允许分别传入回调，以响应事件、错误以及流的结束。[StreamTransformer.fromBind] 构造函数创建一个 `StreamTransformer`，其 [bind] 方法通过调用传给该构造函数的函数来实现。

## 构造函数

### new

```dart
const StreamTransformer(
  StreamSubscription<T> onListen(Stream<S> stream, bool cancelOnError),
)
```

基于给定的 [onListen] 回调创建一个 [StreamTransformer]。

返回的流转换器会在转换后的流被监听时使用提供的 [onListen] 回调。此时，该回调会接收到输入流（即传给 [bind] 的那个流），以及一个布尔标志 `cancelOnError`，用于创建一个 [StreamSubscription]。

如果转换后的流是广播流，此转换器的 [StreamTransformer.bind] 方法返回的流也会是广播流。

如果转换后的流被多次监听，每次新的 [Stream.listen] 调用都会再次调用 [onListen] 回调。无论该流是否为广播流，都会发生这种情况，但对于非广播流，该调用通常会失败。

[onListen] 回调*不会*接收到传给 [Stream.listen] 的处理器。这些处理器会在 [onListen] 回调调用之后自动设置（通过 [StreamSubscription.onData]、[StreamSubscription.onError] 和 [StreamSubscription.onDone]）。

最常见的做法是，[onListen] 回调首先在提供的流上调用 [Stream.listen]（带上相应的 `cancelOnError` 标志），然后返回一个新的 [StreamSubscription]。

创建 StreamSubscription 有两种常见方式：

1. 分配一个 [StreamController]，并返回监听其流所得到的结果。重要的是要转发暂停、恢复和取消事件（除非转换器有意要改变这一行为）。2. 创建一个实现 [StreamSubscription] 的新类。请注意，该订阅应在流被监听时所处的 [Zone] 中运行回调（参见 [Zone] 和 [Zone.bindCallback]）。

示例：

```dart
/// 开始监听 [input]，并将所有非错误事件复制一份。
StreamSubscription<int> _onListen(Stream<int> input, bool cancelOnError) {
  // 创建结果控制器。
  // 此处使用 `sync` 是正确的，因为只转发异步事件。
  var controller = StreamController<int>(sync: true);
  controller.onListen = () {
    var subscription = input.listen((data) {
      // 复制该数据。
      controller.add(data);
      controller.add(data);
    },
        onError: controller.addError,
        onDone: controller.close,
        cancelOnError: cancelOnError);
    // 控制器转发暂停、恢复和取消事件。
    controller
      ..onPause = subscription.pause
      ..onResume = subscription.resume
      ..onCancel = subscription.cancel;
  };
  // 通过监听控制器的流，返回一个新的 [StreamSubscription]。
  return controller.stream.listen(null);
}

// 实例化一个转换器：
var duplicator = const StreamTransformer<int, int>(_onListen);

// 使用方式如下：
intStream.transform(duplicator);
```

### fromBind

```dart
StreamTransformer.fromBind(Stream<T> Function(Stream<S>) bind)
```

基于一个 [bind] 回调创建一个 [StreamTransformer]。

返回的流转换器使用 [bind] 参数来实现 [StreamTransformer.bind] API，适用于转换逻辑可以表达为一个“流到流”函数的场景。

```dart import:convert
final splitDecoded = StreamTransformer<List<int>, String>.fromBind(
    (stream) => stream.transform(utf8.decoder).transform(LineSplitter()));
```

### fromHandlers

```dart
StreamTransformer.fromHandlers({
  void handleData(S data, EventSink<T> sink)?,
  void handleError(Object error, StackTrace stackTrace, EventSink<T> sink)?,
  void handleDone(EventSink<T> sink)?,
})
```

创建一个把事件委托给给定函数的 [StreamTransformer]。

一个复制型转换器的使用示例：

```dart
stringStream.transform(StreamTransformer<String, String>.fromHandlers(
    handleData: (String value, EventSink<String> sink) {
      sink.add(value);
      sink.add(value);  // 复制传入的事件。
    }));
```

当监听调用 [bind] 所返回的转换后的流时，会监听源流，并针对源流的每个事件调用一个处理器函数。

调用处理器时会传入事件数据，以及一个可用于在转换后的流上发出事件的 sink。

[handleData] 处理器会针对源流上的数据事件被调用。如果省略了 [handleData]，数据事件会被直接添加到创建出的流中，效果就像用该事件的值调用了 sink 上的 [EventSink.add] 一样。如果省略了 [handleData]，源流的事件类型 [S] 必须是转换后流的事件类型 [T] 的子类型。

[handleError] 处理器会针对源流上的每个错误被调用。如果省略了 [handleError]，错误会被直接转发到转换后的流中，效果就像用该错误和堆栈跟踪调用了 [EventSink.addError] 一样。

[handleDone] 处理器会在源流关闭（通过发送完成事件表示）时被调用。该完成处理器不接收事件值，但在调用 [EventSink.close] 之前仍可以发送其他事件。如果省略了 [handleDone]，源流上的完成事件会直接关闭转换后的流。

如果任一处理器在提供的 sink 上调用了 [EventSink.close]，转换后的 sink 会随之关闭，源流的订阅也会被取消。此后该处理器无法再向该 sink 添加任何事件，源流也不会再产生任何事件。

提供给事件处理器的 sink 只能在该处理器被调用期间使用，不得保存下来供之后使用。

以这种方式创建的转换器应当是*无状态*的。它们不应在多次处理器调用之间保留状态，因为同一个转换器（因而也是同一组处理器）可能被用于多个流，或者用于可被多次监听的流。_如果需要为每个流创建独立的处理器，可以使用 [StreamTransformer.fromBind]，为每个要转换的流创建一个新的 [StreamTransformer.fromHandlers]。_

```dart
var controller = StreamController<String>.broadcast();
controller.onListen = () {
  scheduleMicrotask(() {
    controller.addError("Bad");
    controller.addError("Worse");
    controller.addError("Worst");
  });
};
var sharedState = 0;
var transformedStream = controller.stream.transform(
    StreamTransformer<String>.fromHandlers(
        handleError: (error, stackTrace, sink) {
  sharedState++; // 递增共享的错误计数器。
  sink.add("Error $sharedState: $error");
}));

transformedStream.listen(print);
transformedStream.listen(print); // 监听两次。
// 对同一个流监听两次，会使转换器共享同一份状态。这个程序不会输出
// "Error 1: Bad"、"Error 2: Worse"、"Error 3: Worst"（每条各输出两次，
// 分别对应两个独立的订阅），而是会输出：
// Error 1: Bad
// Error 2: Bad
// Error 3: Worse
// Error 4: Worse
// Error 5: Worst
// Error 6: Worst
```

## 静态方法

### castFrom

```dart
StreamTransformer<TS, TT> castFrom(StreamTransformer<SS, ST> source)
```

将 [source] 适配为一个 `StreamTransformer<TS, TT>`。

这使得 [source] 可以在新的类型下使用，但在运行时，它必须同时满足新类型和其原始类型的要求。

传入返回转换器的数据事件也必须是 [SS] 的实例，[source] 针对这些事件产生的数据事件也必须是 [TT] 的实例。

## 实例方法

### bind

```dart
Stream<T> bind(Stream<S> stream)
```

转换提供的 [stream]。

返回一个新流，其事件是根据提供的 [stream] 的事件计算得出的。

[StreamTransformer] 接口是完全泛化的，因此无法说明子类具体会做什么。每个 [StreamTransformer] 都应（在用于访问该转换器的类或变量上）清楚地说明它是如何转换流的，以及与下述典型行为的任何差异：

- 当返回的流被监听时，它开始监听输入流 [stream]。
- 返回的流的订阅会（在合理的时间内）把对 [StreamSubscription.pause] 的调用转发给输入流 [stream] 的订阅。
- 类似地，取消返回的流的订阅最终（在合理的时间内）会取消输入流 [stream] 的订阅。

“合理的时间”取决于具体的转换器和流。有些转换器，例如“超时”转换器，可能会让这些操作依赖于某个持续时间；另一些转换器可能完全不延迟，或只延迟一个微任务的时间。

转换器可以自由选择如何处理错误。转换器的实现可以选择传播错误，将其转换为其他事件，或者完全忽略错误，但如果选择忽略错误，应当明确地在文档中说明。

### cast

```dart
StreamTransformer<RS, RT> cast()
```

提供此流转换器的一个 `StreamTransformer<RS, RT>` 视图。

得到的转换器会在运行时检查它所转换的流的所有数据事件是否确实是 [S] 的实例，并检查此转换器产生的所有数据事件是否确实是 [RT] 的实例。
