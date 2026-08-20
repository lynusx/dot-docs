---
title: Stream
slug: Stream-class
---

异步数据事件的来源。

Stream 提供了一种接收事件序列的方式。每个事件要么是数据事件（也称为流的 _元素_），要么是错误事件（用于通知发生了某种失败）。当流发出了所有事件后，一个单独的 "done" 事件会通知监听器：流已经结束。

调用一个 `async*` 函数即可产生一个流，该函数会返回一个流。消费该流会促使函数不断发出事件，直到函数结束、流随之关闭。你可以使用 `await for` 循环来消费流（该循环只能用在 `async` 或 `async*` 函数内部），也可以在 `async*` 函数内部使用 `yield*` 直接转发其事件。示例：

```dart
Stream<T> optionalMap<T>(
    Stream<T> source , [T Function(T)? convert]) async* {
  if (convert == null) {
    yield* source;
  } else {
    await for (var event in source) {
      yield convert(event);
    }
  }
}
```

调用该函数会立即返回一个 `Stream<T>` 对象。此后不会发生任何其他动作，直到有人尝试消费这个流。届时，`async*` 函数体才会开始运行。如果省略了 `convert` 函数，`yield*` 会监听 `source` 流，并将其所有事件（包括数据和错误）转发到返回的流上。当 `source` 流关闭时，`yield*` 结束，`optionalMap` 函数体也随之结束，这会关闭返回的流。如果 _确实_ 提供了 `convert`，函数则会改为监听源流，并进入一个 `await for` 循环，反复等待下一个数据事件。每当出现数据事件，函数就会用该值调用 `convert`，并将结果发送到返回的流上。如果 `source` 流没有发出任何错误事件，循环会在 `source` 流结束时一并结束，随后 `optionalMap` 函数体完成，返回的流也随之关闭。如果 `source` 流发出了错误事件，`await for` 会重新抛出该错误，从而跳出循环。由于该错误未被捕获，它会一直传播到 `optionalMap` 函数体的末尾，导致该错误被发送到返回的流上，随后流关闭。

`Stream` 类还提供了一些功能，让你可以手动监听流中的事件，或者将一个流转换为另一个流，或转换为一个 Future。

[forEach] 函数对应于 `await for` 循环，正如 [Iterable.forEach] 对应于普通的 `for`/`in` 循环一样。与循环类似，它会为每个数据事件调用一个函数，并在出现错误时中断。

更底层的 [listen] 方法是其他所有方法的基础。在流上调用 `listen`，就是告诉它你想要接收事件，并注册用来接收这些事件的回调函数。调用 `listen` 后，你会得到一个 [StreamSubscription] 对象，它是提供事件的活动对象，既可用于停止监听，也可用于临时暂停该订阅的事件。

流分为两种："单订阅"流和"广播"流。

_单订阅流_ 在整个生命周期中只允许有一个监听器。它在拥有监听器之前不会开始产生事件，并且在监听器取消订阅后就会停止发送事件，即便事件源仍然可以继续提供更多事件。`async*` 函数创建的流就是单订阅流，但每次调用该函数都会创建一个新的此类流。

不允许对单订阅流监听两次，即使第一个订阅已经被取消也不行。

单订阅流通常用于流式传输较大连续数据的分块，例如文件 I/O。

_广播流_ 允许任意数量的监听器，并且无论是否存在监听器，只要事件准备就绪就会触发。

广播流用于独立的事件/观察者场景。

如果多个监听器想要监听同一个单订阅流，可以使用 [asBroadcastStream] 在这个非广播流之上创建一个广播流。

无论哪种流，诸如 [where] 和 [skip] 这类流转换方法，除非另有说明，都会返回与调用该方法的流相同类型的流。

当一个事件被触发时，此时存在的监听器都会收到该事件。如果在事件触发过程中向广播流添加了一个监听器，该监听器不会收到当前正在触发的这个事件。如果某个监听器被取消，它会立即停止接收事件。监听广播流可以看作是监听一个新的流，这个新流只包含调用 [listen] 时尚未发出的那些事件。例如，[first] 获取器会监听该流，然后返回该监听器收到的第一个事件——这不一定是流发出的第一个事件，而是广播流 _剩余_ 事件中的第一个。

当 "done" 事件被触发时，订阅者会先被取消订阅，然后才收到该事件。事件发送完毕后，流将不再拥有任何订阅者。此时仍然允许向广播流添加新的订阅者，但它们只会尽快收到一个新的 "done" 事件。

流的订阅始终会遵从"暂停"请求。如有必要，它们需要缓冲自己的输入；但通常情况下，更理想的做法是让它们直接请求把自己的输入也一并暂停。

[isBroadcast] 的默认实现返回 `false`。继承自 [Stream] 的广播流如果想表明自己具有广播流的行为，必须重写 [isBroadcast]，使其返回 `true`。

## 构造函数

### empty

```dart
const Stream.empty({@Since("3.2") bool broadcast})
```

创建一个空的广播流。

这个流除了在被监听时发送一个 done 事件之外，不做任何其他事情。

示例：

```dart
const stream = Stream.empty();
stream.listen(
  (value) {
    throw "Unreachable";
  },
  onDone: () {
    print('Done');
  },
);
```

该流默认是广播流，这一点可以通过 [isBroadcast] 反映出来。可以通过给 [broadcast] 参数传入 `false` 来更改这一行为，该参数默认为 `true`。

无论该流是否报告自己为广播流，都可以被多次监听。

### error

```dart
Stream.error(Object error, [StackTrace? stackTrace])
```

创建一个流，它会先发出一个错误事件，然后完成。

该流会发出一个包含 [error] 和 [stackTrace] 的单个错误事件，然后以一个 done 事件结束。

示例：

```dart
Future<void> tryThings(Stream<int> data) async {
  try {
    await for (var x in data) {
      print('Data: $x');
    }
  } catch (e) {
    print(e);
  }
}
tryThings(Stream<int>.error('Error')); // 打印 "Error"。
```

返回的流实际上等价于用 `Future<T>.error(error, stackTrace).asStream()`，或者用 `(() async* { throw error; } ())` 创建的流，区别在于你还可以控制堆栈跟踪信息。

### eventTransformed

```dart
Stream.eventTransformed(
  Stream<dynamic> source,
  EventSink<dynamic> mapSink(EventSink<T> sink),
)
```

创建一个流，其中已有流的所有事件都会通过一次 sink 转换进行传递。

当返回的流被监听时，会调用给定的 [mapSink] 闭包。来自 [source] 的所有事件都会被添加到该闭包调用后返回的事件 sink 中。转换过程会把所有转换后的事件放入 [mapSink] 闭包在调用时收到的那个 sink 中。从概念上讲，[mapSink] 创建了一条转换管道：输入端是返回的 [EventSink]，输出端则是它接收到的那个 sink。

这个构造函数常用于构建转换器（transformer）。

用于构建"复制"转换器的示例：

```dart
class DuplicationSink implements EventSink<String> {
  final EventSink<String> _outputSink;
  DuplicationSink(this._outputSink);

  void add(String data) {
    _outputSink.add(data);
    _outputSink.add(data);
  }

  void addError(e, [st]) { _outputSink.addError(e, st); }
  void close() { _outputSink.close(); }
}

class DuplicationTransformer extends StreamTransformerBase<String, String> {
  // 为简洁起见，省略了部分泛型类型。
  Stream bind(Stream stream) => Stream<String>.eventTransformed(
      stream,
      (EventSink sink) => DuplicationSink(sink));
}

stringStream.transform(DuplicationTransformer());
```

如果 [source] 是广播流，那么结果流也会是广播流。

### fromFuture

```dart
Stream.fromFuture(Future<T> future)
```

根据给定的 future 创建一个新的单订阅流。

当该 future 完成时，流会触发一个事件（数据事件或错误事件），然后以一个 done 事件关闭。

示例：

```dart
Future<String> futureTask() async {
  await Future.delayed(const Duration(seconds: 5));
  return 'Future complete';
}

final stream = Stream<String>.fromFuture(futureTask());
stream.listen(print,
    onDone: () => print('Done'), onError: print);

// 输出：
// 'futureTask' 完成后输出 "Future complete"。
// 流完成时输出 "Done"。
```

### fromFutures

```dart
Stream.fromFutures(Iterable<Future<T>> futures)
```

根据一组 future 创建一个单订阅流。

该流会按照各个 future 完成的顺序，在流上报告它们的结果。每个 future 会根据自身的完成方式，提供一个数据事件或一个错误事件。

如果调用 `Stream.fromFutures` 时部分 future 已经完成，它们的结果会以不确定的顺序发出。

当所有 future 都完成后，流就会关闭。

如果 [futures] 为空，流会尽快关闭。

示例：

```dart
Future<int> waitTask() async {
  await Future.delayed(const Duration(seconds: 2));
  return 10;
}

Future<String> doneTask() async {
  await Future.delayed(const Duration(seconds: 5));
  return 'Future complete';
}

final stream = Stream<Object>.fromFutures([doneTask(), waitTask()]);
stream.listen(print, onDone: () => print('Done'), onError: print);

// 输出：
// 'waitTask' 完成后输出 10。
// 'doneTask' 完成后输出 "Future complete"。
// 流完成时输出 "Done"。
```

### fromIterable

```dart
Stream.fromIterable(Iterable<T> elements)
```

创建一个流，其数据来自 [elements]。

当流拥有监听器时，会开始遍历这个可迭代对象；如果监听器取消了订阅，或者 [Iterator.moveNext] 方法返回 `false` 或抛出异常，遍历就会停止。当流的订阅被暂停时，遍历也会随之暂停。

如果在 `elements.iterator` 上调用 [Iterator.moveNext] 抛出异常，流会发出该错误，然后关闭。如果在 `elements.iterator` 上读取 [Iterator.current] 抛出异常，流会发出该错误，但会继续遍历。

可以被多次监听，每个监听器都会独立地遍历 [elements]。

示例：

```dart
final numbers = [1, 2, 3, 5, 6, 7];
final stream = Stream.fromIterable(numbers);
```

### multi

```dart
Stream.multi(
  void Function(MultiStreamController<T>) onListen, {
  bool isBroadcast = false,
})
```

创建一个多订阅流。

每当创建出的流被监听时，都会用一个新的 [MultiStreamController] 调用 [onListen] 回调，该控制器会将事件转发给那次 [listen] 调用所返回的 [StreamSubscription]。

这样就可以把每个监听器都当作一个独立的流来处理。

[MultiStreamController] 不支持读取其 [StreamController.stream]。设置它的 [StreamController.onListen] 不会产生任何效果，因为实际调用的是 [onListen] 回调，[StreamController.onListen] 之后也不会被调用。该控制器的行为类似于异步控制器，但额外提供了一些用于同步发送事件的方法。

如果将 [isBroadcast] 设为 `true`，返回流的 [Stream.isBroadcast] 就会是 `true`。这不会影响流的实际行为，如果它声称自己是广播流，那么表现得像广播流就要由 [onListen] 函数自己来实现。

多订阅流可以表现得像任何其他类型的流。如果 [onListen] 回调在第一次调用之后的每次调用都会抛出异常，该流就表现得像单订阅流。如果流向所有当前监听器发出相同的事件，它就表现得像广播流。

它也可以选择向不同的监听器发出不同的事件。例如，一个会向新监听器重复发送最近一次非 `null` 事件的流，可以像下面这样实现：

```dart
extension StreamRepeatLatestExtension<T extends Object> on Stream<T> {
  Stream<T> repeatLatest() {
    var done = false;
    T? latest = null;
    var currentListeners = <MultiStreamController<T>>{};
    this.listen((event) {
      latest = event;
      for (var listener in [...currentListeners]) listener.addSync(event);
    }, onError: (Object error, StackTrace stack) {
      for (var listener in [...currentListeners]) listener.addErrorSync(error, stack);
    }, onDone: () {
      done = true;
      latest = null;
      for (var listener in currentListeners) listener.closeSync();
      currentListeners.clear();
    });
    return Stream.multi((controller) {
      if (done) {
        controller.close();
        return;
      }
      currentListeners.add(controller);
      var latestValue = latest;
      if (latestValue != null) controller.add(latestValue);
      controller.onCancel = () {
        currentListeners.remove(controller);
      };
    });
  }
}
```

### periodic

```dart
Stream.periodic(Duration period, [T computation(int computationCount)?])
```

创建一个流，它会以 [period] 为间隔反复发出事件。

事件的值通过调用 [computation] 计算得出。该回调的参数是一个整数，从 0 开始，每发出一个事件就递增一次。

[period] 必须是一个非负的 [Duration]。

如果省略 [computation]，事件的值都会是 `null`。

如果事件类型 [T] 不允许取值为 `null`，则不能省略 [computation]。

示例：

```dart
final stream =
    Stream<int>.periodic(const Duration(
        seconds: 1), (count) => count * count).take(5);

stream.forEach(print); // 输出事件值 0、1、4、9、16。
```

### value

```dart
Stream.value(T value)
```

创建一个流，它会先发出一个数据事件，然后关闭。

该流会发出一个值为 [value] 的数据事件，然后以一个 done 事件关闭。

示例：

```dart
Future<void> printThings(Stream<String> data) async {
  await for (var x in data) {
    print(x);
  }
}
printThings(Stream<String>.value('ok')); // 打印 "ok"。
```

返回的流实际上等价于用 `(() async* { yield value; } ())` 或 `Future<T>.value(value).asStream()` 创建的流。

## 静态方法

### castFrom

```dart
Stream<T> castFrom(Stream<S> source)
```

将 [source] 适配为一个 `Stream<T>`。

这使得 [source] 可以按新类型使用，但在运行时它必须同时满足新类型和原始类型的要求。

源流产生的数据事件也必须是 [T] 的实例。

## 实例属性

### first

no setter
此流的第一个元素。

在收到第一个元素后，停止监听此流。

该方法内部会在收到第一个元素后取消其订阅。这意味着，单订阅（非广播）流在调用此获取器后就会关闭，无法再被复用。

如果在第一个数据事件之前发生了错误事件，返回的 future 会以该错误完成。

如果此流为空（done 事件先于第一个数据事件发生），返回的 future 会以一个错误完成。

除了错误的类型不同之外，此方法等价于 `this.elementAt(0)`。

### isBroadcast

no setter
此流是否为广播流。

### isEmpty

no setter
此流是否包含任何元素。

等待此流的第一个元素，然后以 `false` 完成返回的 future。如果此流结束时未发出任何元素，返回的 future 会以 `true` 完成。

如果第一个事件是错误，返回的 future 会以该错误完成。

此操作会监听此流；非广播流在检查是否为空之后就无法再被复用。

### last

no setter
此流的最后一个元素。

如果此流发出错误事件，返回的 future 会以该错误完成，处理随之停止。

如果此流为空（done 事件是第一个事件），返回的 future 会以一个错误完成。

### length

no setter
此流中的元素数量。

等待此流的所有元素。当此流结束时，返回的 future 会以元素数量完成。

如果此流发出错误，返回的 future 会以该错误完成，处理随之停止。

此操作会监听此流；非广播流在求出其长度之后就无法再被复用。

### single

no setter
此流中唯一的元素。

如果此流发出错误事件，返回的 future 会以该错误完成，处理随之停止。

如果此 [Stream] 为空或包含多个元素，返回的 future 会以一个错误完成。

## 实例方法

### any

```dart
Future<bool> any(bool test(T element))
```

检查 [test] 是否接受此流提供的任意一个元素。

对此流的每个元素调用 [test]。如果调用返回 `true`，返回的 future 就会以 `true` 完成，处理随之停止。

如果此流结束时仍未找到 [test] 接受的元素，返回的 future 会以 `false` 完成。

如果此流发出错误，或者调用 [test] 抛出异常，返回的 future 会以该错误完成，处理随之停止。

示例：

```dart
final result =
    await Stream.periodic(const Duration(seconds: 1), (count) => count)
        .take(15)
        .any((element) => element >= 5);

print(result); // true
```

### asBroadcastStream

```dart
Stream<T> asBroadcastStream({
  void onListen(StreamSubscription<T> subscription)?,
  void onCancel(StreamSubscription<T> subscription)?,
})
```

返回一个多订阅流，它产生与此流相同的事件。

当返回流的第一个订阅者被添加时，它就会订阅此流，并一直保持订阅状态，直到此流结束，或某个回调取消了该订阅。

如果提供了 [onListen]，调用它时会传入一个类似订阅的对象，代表对此流的底层订阅。在调用 [onListen] 期间，可以暂停、恢复或取消该订阅，但无法更改事件处理程序，包括使用 [StreamSubscription.asFuture]。

如果提供了 [onCancel]，当返回流不再拥有监听器时，它会以与 [onListen] 类似的方式被调用。如果之后又有了新的监听器，[onListen] 函数会再次被调用。

例如，可以利用这些回调，在没有订阅者时暂停底层订阅以避免丢失事件，或者在没有监听器时取消该订阅。

取消操作应当在没有当前订阅者时使用。如果传递给 `onListen` 或 `onCancel` 的订阅被取消，那么返回的广播流上现有的订阅将不会再收到任何后续事件，连 done 事件也不会收到。

示例：

```dart
final stream =
    Stream<int>.periodic(const Duration(seconds: 1), (count) => count)
        .take(10);

final broadcastStream = stream.asBroadcastStream(
  onCancel: (controller) {
    print('Stream paused');
    controller.pause();
  },
  onListen: (controller) async {
    if (controller.isPaused) {
      print('Stream resumed');
      controller.resume();
    }
  },
);

final oddNumberStream = broadcastStream.where((event) => event.isOdd);
final oddNumberListener = oddNumberStream.listen(
      (event) {
    print('Odd: $event');
  },
  onDone: () => print('Done'),
);

final evenNumberStream = broadcastStream.where((event) => event.isEven);
final evenNumberListener = evenNumberStream.listen((event) {
  print('Even: $event');
}, onDone: () => print('Done'));

await Future.delayed(const Duration(milliseconds: 3500)); // 3.5 秒
// 输出：
// Even: 0
// Odd: 1
// Even: 2
oddNumberListener.cancel(); // 不会打印任何内容。
evenNumberListener.cancel(); // "Stream paused"
await Future.delayed(const Duration(seconds: 2));
print(await broadcastStream.first); // "Stream resumed"
// 输出：
// 3
```

### asyncExpand

```dart
Stream<E> asyncExpand(Stream<E>? convert(T event))
```

将每个元素转换为一系列异步事件。

返回一个新的流，并针对此流的每个事件执行以下操作：

- 如果该事件是错误事件或 done 事件，返回的流会直接发出该事件。
- 否则该事件就是一个元素。此时会以该元素为参数调用 [convert] 函数，为该元素生成一个转换流（convert-stream）。
- 如果该调用抛出异常，错误会在返回的流上发出。
- 如果调用返回 `null`，则不再对该元素进行任何进一步操作。
- 否则，此流会被暂停，并开始监听转换流。转换流产生的每个数据事件和错误事件都会按产生的顺序在返回的流上发出。当转换流结束时，此流会恢复。

如果此流是广播流，返回的流也会是广播流。

### asyncMap

```dart
Stream<E> asyncMap(FutureOr<E> convert(T event))
```

创建一个新的流，此流的每个数据事件都会被异步映射为一个新的事件。

此方法的行为类似于 [map]：[convert] 函数会针对每个数据事件调用一次，不同之处在于这里的 [convert] 可以是异步的，并返回一个 [Future]。如果发生这种情况，此流会等待该 future 完成后才继续处理后续事件。

如果此流是广播流，返回的流也会是广播流。

### cast

```dart
Stream<R> cast()
```

将此流适配为一个 `Stream<R>`。

此流会被包装成一个 `Stream<R>`，它会在运行时检查此流发出的每个数据事件是否也是 [R] 的实例。

### contains

```dart
Future<bool> contains(Object? needle)
```

返回 [needle] 是否出现在此流提供的元素中。

使用 [Object.==] 将此流的每个元素与 [needle] 进行比较。如果找到相等的元素，返回的 future 会以 `true` 完成。如果此流结束时仍未找到匹配项，该 future 会以 `false` 完成。

如果此流发出错误，或者调用 [Object.==] 抛出异常，返回的 future 会以该错误完成，处理随之停止。

示例：

```dart
final result = await Stream.fromIterable(['Year', 2021, 12, 24, 'Dart'])
    .contains('Dart');
print(result); // true
```

### distinct

```dart
Stream<T> distinct([bool equals(T previous, T next)?])
```

如果数据事件与前一个数据事件相等，则跳过该事件。

返回的流提供与此流相同的事件，只是它绝不会连续提供两个相等的数据事件。也就是说，错误会被原样传递到返回的流上，而数据事件只有在与最近发出的数据事件不同时才会被传递。

相等性由提供的 [equals] 方法决定；如果省略该方法，则使用上一个提供的数据元素的 "==" 运算符来判断。

如果 [equals] 抛出异常，该数据事件会被替换为一个包含所抛出错误的错误事件。这种行为等价于原始流发出了该错误事件，并且不会改变"最近发出的数据事件"这一记录。

如果此流是广播流，返回的流也会是广播流。如果一个广播流被多次监听，每个订阅都会独立执行一次 `equals` 测试。

示例：

```dart
final stream = Stream.fromIterable([2, 6, 6, 8, 12, 8, 8, 2]).distinct();
stream.forEach(print); // 输出事件：2、6、8、12、8、2。
```

### drain

```dart
Future<E> drain([E? futureValue])
```

丢弃此流上的所有数据，但会在流结束或发生错误时发出信号。

使用 [drain] 订阅时，`cancelOnError` 会为 `true`。这意味着 future 会以此流上的第一个错误完成，然后取消该订阅。

如果此流发出错误，返回的 future 会以该错误完成，处理随之停止。

如果发生 `done` 事件，future 会以给定的 [futureValue] 完成。

如果 `null` 不能赋值给 [E]，则不能省略 [futureValue]。

示例：

```dart
final result = await Stream.fromIterable([1, 2, 3]).drain(100);
print(result); // 输出：100。
```

### elementAt

```dart
Future<T> elementAt(int index)
```

返回此流第 [index] 个数据事件的值。

在收到第 [index] 个数据事件后，停止监听此流。

该方法内部会在收到这些元素之后取消其订阅。这意味着，单订阅（非广播）流在调用此方法后就会关闭，无法再被复用。

如果在找到该值之前发生了错误事件，future 会以该错误完成。

如果在找到该值之前发生了 done 事件，future 会以一个 [RangeError] 完成。

### every

```dart
Future<bool> every(bool test(T element))
```

检查 [test] 是否接受此流提供的所有元素。

对此流的每个元素调用 [test]。如果调用返回 `false`，返回的 future 就会以 `false` 完成，处理随之停止。

如果此流结束时仍未找到 [test] 拒绝的元素，返回的 future 会以 `true` 完成。

如果此流发出错误，或者调用 [test] 抛出异常，返回的 future 会以该错误完成，处理随之停止。

示例：

```dart
final result =
    await Stream.periodic(const Duration(seconds: 1), (count) => count)
        .take(15)
        .every((x) => x <= 5);
print(result); // false
```

### expand

```dart
Stream<S> expand(Iterable<S> convert(T element))
```

将此流的每个元素转换为一系列元素。

返回一个新的流，此流的每个元素都会被替换为零个或多个数据事件。事件的值以 [Iterable]（可迭代对象）的形式提供，具体做法是以该元素为参数调用 [convert]，并按迭代顺序发出该可迭代对象中的元素。如果调用 [convert] 抛出异常，或者对返回值进行迭代时抛出异常，错误会在返回的流上发出，并且此流中该元素的迭代随之结束。

此流的错误事件和 done 事件会被直接转发到返回的流上。

如果此流是广播流，返回的流也会是广播流。如果一个广播流被多次监听，每个订阅都会各自调用 `convert` 并展开事件。

### firstWhere

```dart
Future<T> firstWhere(bool test(T element), {T orElse()?})
```

查找此流中第一个匹配 [test] 的元素。

返回一个 future，它会以此流中第一个使 [test] 返回 `true` 的元素完成。

{@template stream_where_or_else}
如果在此流结束之前没有找到这样的元素，并且提供了 [orElse] 函数，那么调用 [orElse] 的结果就会成为该 future 的值。如果 [orElse] 抛出异常，返回的 future 会以该错误完成。
{@endtemplate}

如果此流在第一个匹配元素之前发出错误，返回的 future 会以该错误完成，处理随之停止。

在收到第一个匹配元素或错误后，停止监听此流。

该方法内部会在收到第一个匹配谓词的元素后取消其订阅。这意味着，单订阅（非广播）流在调用此方法后就会关闭，无法再被复用。

如果发生错误，或者此流结束时仍未找到匹配项且未提供 [orElse] 函数，返回的 future 会以一个错误完成。

示例：

```dart
var result = await Stream.fromIterable([1, 3, 4, 9, 12])
    .firstWhere((element) => element % 6 == 0, orElse: () => -1);
print(result); // 12

result = await Stream.fromIterable([1, 2, 3, 4, 5])
    .firstWhere((element) => element % 6 == 0, orElse: () => -1);
print(result); // -1
```

### fold

```dart
Future<S> fold(S initialValue, S combine(S previous, T element))
```

通过反复应用 [combine] 来合并一系列值。

与 [Iterable.fold] 类似，此函数会维护一个值：初始值为 [initialValue]，并针对此流的每个元素进行更新。对于每个元素，该值都会更新为用之前的值和该元素调用 [combine] 的结果。

当此流结束时，返回的 future 会以那时的值完成。对于空流，该 future 会以 [initialValue] 完成。

如果此流发出错误，或者调用 [combine] 抛出异常，返回的 future 会以该错误完成，处理随之停止。

示例：

```dart
final result = await Stream.fromIterable([2, 6, 10, 8, 2])
    .fold<int>(10, (previous, element) => previous + element);
print(result); // 38
```

### forEach

```dart
Future<void> forEach(void action(T element))
```

对此流的每个元素执行 [action]。

当此流的所有元素都处理完毕后，完成返回的 [Future]。

如果此流发出错误，或者调用 [action] 抛出异常，返回的 future 会以该错误完成，处理随之停止。

### handleError

```dart
Stream<T> handleError(Function onError, {bool test(error)?})
```

创建一个包装流，用于拦截此流产生的部分错误。

如果此流发送的错误与 [test] 匹配，就会被 [onError] 函数拦截。

[onError] 回调的类型必须是 `void Function(Object error)` 或 `void Function(Object error, StackTrace)`，函数类型决定了调用 [onError] 时是否传入堆栈跟踪参数。如果此流收到的错误没有堆栈跟踪信息，堆栈跟踪参数可能是 [StackTrace.empty]。

如果 `test(error)` 返回 `true`，就说明测试函数匹配到了异步错误 `error`。如果省略 [test]，则认为所有错误都匹配。

错误被拦截后，[onError] 函数可以决定如何处理它：如果想要抛出一个新的（或相同的）错误，可以直接抛出；如果想让此流"忘记"这个错误，直接返回即可。如果 [onError] 函数把收到的 `error` 值重新抛出，其效果就像 `rethrow` 一样——它会连同其原始堆栈跟踪一起被发出，而不是 [onError] 内部 `throw` 语句所在处的堆栈跟踪。

如果你需要把一个错误转换成数据事件，可以使用更通用的 [Stream.transform]，通过向输出 sink 写入一个数据事件来处理该事件。

如果此流是广播流，返回的流也会是广播流。如果一个广播流被多次监听，每个订阅都会独立执行 `test` 并处理错误。

示例：

```dart
Stream.periodic(const Duration(seconds: 1), (count) {
  if (count == 2) {
    throw Exception('Exceptional event');
  }
  return count;
}).take(4).handleError(print).forEach(print);

// 输出：
// 0
// 1
// Exception: Exceptional event
// 3
// 4
```

### join

```dart
Future<String> join([String separator = ""])
```

将各元素的字符串表示合并为一个字符串。

每个元素都会通过其 [Object.toString] 方法转换为字符串。如果提供了 [separator]，它会被插入到各元素字符串表示之间。

当此流结束时，返回的 future 会以合并后的字符串完成。

如果此流发出错误，或者调用 [Object.toString] 抛出异常，返回的 future 会以该错误完成，处理随之停止。

示例：

```dart
final result = await Stream.fromIterable(['Mars', 'Venus', 'Earth'])
    .join('--');
print(result); // 'Mars--Venus--Earth'
```

### lastWhere

```dart
Future<T> lastWhere(bool test(T element), {T orElse()?})
```

查找此流中最后一个匹配 [test] 的元素。

返回一个 future，它会以此流中最后一个使 [test] 返回 `true` 的元素完成。

{@macro stream_where_or_else}

如果此流在任意时刻发出错误，返回的 future 会以该错误完成，该订阅也会被取消。

在此流结束之前，无法提供非错误结果。

与 [firstWhere] 类似，区别在于这里查找的是最后一个匹配元素，而不是第一个。

示例：

```dart
var result = await Stream.fromIterable([1, 3, 4, 7, 12, 24, 32])
    .lastWhere((element) => element % 6 == 0, orElse: () => -1);
print(result); // 24

result = await Stream.fromIterable([1, 3, 4, 7, 12, 24, 32])
    .lastWhere((element) => element % 10 == 0, orElse: () => -1);
print(result); // -1
```

### listen

```dart
StreamSubscription<T> listen(
  void onData(T event)?, {
  Function? onError,
  void onDone()?,
  bool? cancelOnError,
})
```

为此流添加一个订阅。

返回一个 [StreamSubscription]，它使用提供的 [onData]、[onError] 和 [onDone] 处理程序来处理此流的事件。这些处理程序可以在订阅上更改，但初始时就是所提供的函数。

此流每发出一个数据事件，就会调用订阅者的 [onData] 处理程序。如果 [onData] 为 `null`，则不会发生任何事情。

此流发生错误时，会用错误对象（可能还有堆栈跟踪）调用 [onError] 处理程序。

[onError] 回调的类型必须是 `void Function(Object error)` 或 `void Function(Object error, StackTrace)`，函数类型决定了调用 [onError] 时是否传入堆栈跟踪参数。如果此流收到的错误没有堆栈跟踪信息，堆栈跟踪参数可能是 [StackTrace.empty]。

否则，调用时只会传入错误对象。如果省略 [onError]，此流上的任何错误都会被视为未处理，并会传递给当前 [Zone] 的错误处理程序。默认情况下，未处理的异步错误会被当作未捕获的顶层错误处理。

如果此流关闭并发送了 done 事件，就会调用 [onDone] 处理程序。如果 [onDone] 为 `null`，则不会发生任何事情。

如果 [cancelOnError] 为 `true`，在第一个错误事件被传递时，该订阅会被自动取消。默认值为 `false`。

当订阅处于暂停状态，或已被取消时，该订阅不会收到任何事件，各个事件处理函数也都不会被调用。

### map

```dart
Stream<S> map(S convert(T event))
```

将此流的每个元素转换为一个新的流事件。

创建一个新的流，它使用 [convert] 函数将此流的每个元素转换为新值，并发出转换结果。

对于此流中的每个数据事件 `o`，返回的流都会提供一个值为 `convert(o)` 的数据事件。如果 [convert] 抛出异常，返回的流会改为将其报告为一个错误事件。

错误事件和 done 事件会原样传递到返回的流上。

如果此流是广播流，返回的流也会是广播流。[convert] 函数会针对每个监听器的每个数据事件调用一次。如果一个广播流被多次监听，每个订阅都会针对每个数据事件各自调用 [convert]。

与 [transform] 不同，此方法不会把流当作单个值的分块来处理，而是独立地转换每个事件，与前后事件无关，这种做法并不总是正确的。例如，如果代理对（surrogate pair）或多字节 UTF-8 编码被拆分到不同的事件中，并且这些事件被独立地尝试编码或解码，UTF-8 编码或解码就会得到错误的结果。

示例：

```dart
final stream =
    Stream<int>.periodic(const Duration(seconds: 1), (count) => count)
        .take(5);

final calculationStream =
    stream.map<String>((event) => 'Square: ${event * event}');
calculationStream.forEach(print);
// Square: 0
// Square: 1
// Square: 4
// Square: 9
// Square: 16
```

### pipe

```dart
Future pipe(StreamConsumer<T> streamConsumer)
```

将此流的事件传输（pipe）到 [streamConsumer] 中。

此流的所有事件都会通过 [StreamConsumer.addStream] 添加到 `streamConsumer` 中。当此流成功添加到 `streamConsumer`——即 `addStream` 返回的 future 无错误完成时——`streamConsumer` 就会被关闭。

返回一个 future，它会在此流被消费完毕且该消费者已关闭时完成。

返回的 future 会以与 [StreamConsumer.close] 返回的 future 相同的结果完成。如果调用 [StreamConsumer.addStream] 以某种方式失败，此方法也会以同样的方式失败。

### reduce

```dart
Future<T> reduce(T combine(T previous, T element))
```

通过反复应用 [combine] 来合并一系列值。

与 [Iterable.reduce] 类似，此函数会维护一个值：初始值为此流的第一个元素，并针对此流后续的每个元素进行更新。对于第一个元素之后的每个元素，该值都会更新为用之前的值和该元素调用 [combine] 的结果。

当此流结束时，返回的 future 会以那时的值完成。

如果此流为空，返回的 future 会以一个错误完成。如果此流发出错误，或者调用 [combine] 抛出异常，返回的 future 会以该错误完成，处理随之停止。

示例：

```dart
final result = await Stream.fromIterable([2, 6, 10, 8, 2])
    .reduce((previous, element) => previous + element);
print(result); // 28
```

### singleWhere

```dart
Future<T> singleWhere(bool test(T element), {T orElse()?})
```

查找此流中唯一一个匹配 [test] 的元素。

返回一个 future，它会以此流中唯一一个使 [test] 返回 `true` 的元素完成。

{@macro stream_where_or_else}

只能有一个元素匹配。如果找到多个匹配的元素，无论是否传入了 [orElse]，都会抛出错误。

如果此流在任意时刻发出错误，返回的 future 会以该错误完成，该订阅也会被取消。

在此流结束之前，无法提供非错误结果。

与 [lastWhere] 类似，区别在于如果此流中出现多个匹配元素，则视为错误。

示例：

```dart
var result = await Stream.fromIterable([1, 2, 3, 6, 9, 12])
    .singleWhere((element) => element % 4 == 0, orElse: () => -1);
print(result); // 12

result = await Stream.fromIterable([2, 6, 8, 12, 24, 32])
    .singleWhere((element) => element % 9 == 0, orElse: () => -1);
print(result); // -1

result = await Stream.fromIterable([2, 6, 8, 12, 24, 32])
    .singleWhere((element) => element % 6 == 0, orElse: () => -1);
// 抛出异常。
```

### skip

```dart
Stream<T> skip(int count)
```

跳过此流的前 [count] 个数据事件。

返回一个流，它发出的事件与在同一时间监听此流所发出的事件相同，只是不会发出前 [count] 个数据事件。当此流结束时，返回的流也随之结束。

如果此流在结束之前发出的数据事件少于 [count] 个，返回的流就不会发出任何数据事件。

如果此流是广播流，返回的流也会是广播流。对于广播流而言，只会从返回流被监听的那一刻起才开始计数事件。

示例：

```dart
final stream =
    Stream<int>.periodic(const Duration(seconds: 1), (i) => i).skip(7);
stream.forEach(print); // 跳过事件 0, ..., 6。输出事件：7, ...
```

### skipWhile

```dart
Stream<T> skipWhile(bool test(T element))
```

跳过此流中匹配 [test] 的数据事件。

返回一个流，它发出的事件与此流相同，只是在某个数据事件未通过 `test` 之前，不会发出任何数据事件。当用某个数据事件调用 `test` 时，如果返回非 `true` 的值，或者调用 `test` 抛出异常，就视为未通过测试。如果调用抛出异常，错误会作为一个错误事件在返回的流上发出，取代原本的数据事件；否则，使 `test` 返回非 `true` 的那个事件会作为第一个数据事件被发出。

错误事件和 done 事件会由返回的流原样提供。

如果此流是广播流，返回的流也会是广播流。对于广播流而言，只会从返回流被监听的那一刻起才开始测试事件。

示例：

```dart
final stream = Stream<int>.periodic(const Duration(seconds: 1), (i) => i)
    .take(10)
    .skipWhile((x) => x < 5);
stream.forEach(print); // 输出事件：5, ..., 9。
```

### take

```dart
Stream<T> take(int count)
```

最多提供此流的前 [count] 个数据事件。

返回一个流，它发出的事件与在同一时间监听此流所发出的事件相同，直到此流结束，或者已经发出了 [count] 个数据事件为止——届时返回的流就会结束。

如果此流在结束之前产生的数据事件少于 [count] 个，返回的流同样也会如此。

当返回的流被监听时，就会开始监听此流；当收到前 [count] 个数据事件后，就会停止监听。

这意味着，如果此流是单订阅（非广播）流，那么在返回的流被监听之后，它就无法再被复用。

如果此流是广播流，返回的流也是广播流。在这种情况下，只会从返回流被监听的那一刻起才开始计数事件。

示例：

```dart
final stream =
    Stream<int>.periodic(const Duration(seconds: 1), (i) => i)
        .take(60);
stream.forEach(print); // 输出事件：0, ... 59。
```

### takeWhile

```dart
Stream<T> takeWhile(bool test(T element))
```

在 [test] 通过期间转发数据事件。

返回一个流，它提供与此流相同的事件，直到某个数据事件未通过 [test] 为止。当此流结束，或者此流首次发出一个未通过 [test] 的数据事件时，返回的流就会结束。

如果 `test` 调用返回非 `true` 的值，或者抛出异常，就视为未通过。如果 `test` 调用抛出异常，该错误会作为返回流上的最后一个事件被发出。

在处理完被接受的元素后，停止监听此流。

该方法内部会在处理完这些元素之后取消其订阅。这意味着，单订阅（非广播）流在调用此方法后就会关闭，无法再被复用。

如果此流是广播流，返回的流也会是广播流。对于广播流而言，只会从返回流被监听的那一刻起才开始测试事件。

示例：

```dart
final stream = Stream<int>.periodic(const Duration(seconds: 1), (i) => i)
    .takeWhile((event) => event < 6);
stream.forEach(print); // 输出事件：0, ..., 5。
```

### timeout

```dart
Stream<T> timeout(
  Duration timeLimit, {
  void onTimeout(EventSink<T> sink)?,
})
```

创建一个新的流，其事件与此流相同。

当有人正在监听返回的流，并且此流超过 [timeLimit] 都没有发出任何事件时，就会调用 [onTimeout] 函数，该函数随后可以在返回的流上继续发出更多事件。

倒计时从返回的流被监听时开始，每当此流发出一个事件，或者返回流的监听被暂停后又恢复时，倒计时都会重新开始。当返回流的监听被暂停或取消时，倒计时会停止。当一次倒计时结束并调用了 [onTimeout] 函数后，即使又发出了事件，也不会开始新的倒计时。如果此流两次事件之间的间隔是 [timeLimit] 的数倍，两个事件之间最多也只会发生一次超时。

调用 [onTimeout] 函数时会传入一个参数：一个 [EventSink]，用于向返回的流中放入事件。这个 `EventSink` 仅在 [onTimeout] 调用期间有效。对传给 [onTimeout] 的这个 sink 调用 [EventSink.close] 会关闭返回的流，此后不会再处理任何事件。

如果省略 [onTimeout]，发生超时就会向返回流的错误通道发出一个 [TimeoutException]。如果调用 [onTimeout] 抛出异常，该错误会作为一个错误事件在返回的流上发出。

如果此流是广播流，返回的流也会是广播流。如果一个广播流被多次监听，每个订阅都会拥有各自独立的计时器，在监听时开始计时，并且各订阅的计时器可以分别暂停。

示例：

```dart
Future<String> waitTask() async {
  return await Future.delayed(
      const Duration(seconds: 4), () => 'Complete');
}
final stream = Stream<String>.fromFuture(waitTask())
    .timeout(const Duration(seconds: 2), onTimeout: (controller) {
  print('TimeOut occurred');
  controller.close();
});

stream.listen(print, onDone: () => print('Done'));

// 输出：
// TimeOut occurred
// Done
```

### toList

```dart
Future<List<T>> toList()
```

将此流的所有元素收集到一个 [List] 中。

创建一个 `List<T>`，并按元素到达的顺序将此流的所有元素添加到该列表中。当此流结束时，返回的 future 会以这个列表完成。

如果此流发出错误，返回的 future 会以该错误完成，处理随之停止。

### toSet

```dart
Future<Set<T>> toSet()
```

将此流的数据收集到一个 [Set] 中。

创建一个 `Set<T>`，并按元素到达的顺序将此流的所有元素添加到该集合中。当此流结束时，返回的 future 会以这个集合完成。

返回的集合与 `<T>{}` 创建出的类型相同。如果需要其他类型的集合，可以使用 [forEach] 将每个元素添加到该集合中，或者使用 `toList().then((list) => new SomeOtherSet.from(list))` 来创建该集合。

如果此流发出错误，返回的 future 会以该错误完成，处理随之停止。

### transform

```dart
Stream<S> transform(StreamTransformer<T, S> streamTransformer)
```

将 [streamTransformer] 应用于此流。

返回转换后的流，即 `streamTransformer.bind(this)` 的结果。此方法只是让你能够以链式调用的方式来编写对 `streamTransformer.bind` 的调用，例如

```dart
stream.map(mapping).transform(transformation).toList()
```

这比直接调用 `bind` 更加方便。

[streamTransformer] 可以返回任意类型的流。返回的流是否为广播流，以及它将包含哪些元素，完全取决于该转换本身。

此方法应当始终用于以下这类转换：将整个流视为代表单个值，该值可能为了传输而被拆分成了若干部分，例如从磁盘读取或通过网络获取的文件。这种转换会生成一个新的流，以增量方式转换该流的值（可能会用到 [Converter.startChunkedConversion]）。生成的流同样可能是结果的分块，但不必与源字符串中的特定事件一一对应。

### where

```dart
Stream<T> where(bool test(T event))
```

根据此流创建一个新的流，该流会丢弃部分元素。

新流发送与此流相同的错误事件和 done 事件，但只发送满足 [test] 的数据事件。

如果 [test] 函数抛出异常，该数据事件会被丢弃，转而在返回的流上发出该错误。

如果此流是广播流，返回的流也会是广播流。如果一个广播流被多次监听，每个订阅都会独立执行 `test`。

示例：

```dart
final stream =
    Stream<int>.periodic(const Duration(seconds: 1), (count) => count)
        .take(10);

final customStream = stream.where((event) => event > 3 && event <= 6);
customStream.listen(print); // 输出事件值：4、5、6。
```
