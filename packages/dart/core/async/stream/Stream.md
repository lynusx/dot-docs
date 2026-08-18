---
title: Stream
slug: Stream-class
---

A source of asynchronous data events.

A Stream provides a way to receive a sequence of events. Each event is either a data event, also called an _element_ of the stream, or an error event, which is a notification that something has failed. When a stream has emitted all its events, a single "done" event notifies the listener that the end has been reached.

You produce a stream by calling an `async*` function, which then returns a stream. Consuming that stream will lead the function to emit events until it ends, and the stream closes. You consume a stream either using an `await for` loop, which is available inside an `async` or `async*` function, or by forwarding its events directly using `yield*` inside an `async*` function. Example:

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

When this function is called, it immediately returns a `Stream<T>` object. Then nothing further happens until someone tries to consume that stream. At that point, the body of the `async*` function starts running. If the `convert` function was omitted, the `yield*` will listen to the `source` stream and forward all events, date and errors, to the returned stream. When the `source` stream closes, the `yield*` is done, and the `optionalMap` function body ends too. This closes the returned stream. If a `convert` _is_ supplied, the function instead listens on the source stream and enters an `await for` loop which repeatedly waits for the next data event. On a data event, it calls `convert` with the value and emits the result on the returned stream. If no error events are emitted by the `source` stream, the loop ends when the `source` stream does, then the `optionalMap` function body completes, which closes the returned stream. On an error event from the `source` stream, the `await for` re-throws that error, which breaks the loop. The error then reaches the end of the `optionalMap` function body, since it's not caught. That makes the error be emitted on the returned stream, which then closes.

The `Stream` class also provides functionality which allows you to manually listen for events from a stream, or to convert a stream into another stream or into a future.

The [forEach] function corresponds to the `await for` loop, just as [Iterable.forEach] corresponds to a normal `for`/`in` loop. Like the loop, it will call a function for each data event and break on an error.

The more low-level [listen] method is what every other method is based on. You call `listen` on a stream to tell it that you want to receive events, and to register the callbacks which will receive those events. When you call `listen`, you receive a [StreamSubscription] object which is the active object providing the events, and which can be used to stop listening again, or to temporarily pause events from the subscription.

There are two kinds of streams: "Single-subscription" streams and "broadcast" streams.

_A single-subscription stream_ allows only a single listener during the whole lifetime of the stream. It doesn't start generating events until it has a listener, and it stops sending events when the listener is unsubscribed, even if the source of events could still provide more. The stream created by an `async*` function is a single-subscription stream, but each call to the function creates a new such stream.

Listening twice on a single-subscription stream is not allowed, even after the first subscription has been canceled.

Single-subscription streams are generally used for streaming chunks of larger contiguous data, like file I/O.

_A broadcast stream_ allows any number of listeners, and it fires its events when they are ready, whether there are listeners or not.

Broadcast streams are used for independent events/observers.

If several listeners want to listen to a single-subscription stream, use [asBroadcastStream] to create a broadcast stream on top of the non-broadcast stream.

On either kind of stream, stream transformations, such as [where] and [skip], return the same type of stream as the one the method was called on, unless otherwise noted.

When an event is fired, the listener(s) at that time will receive the event. If a listener is added to a broadcast stream while an event is being fired, that listener will not receive the event currently being fired. If a listener is canceled, it immediately stops receiving events. Listening on a broadcast stream can be treated as listening on a new stream containing only the events that have not yet been emitted when the [listen] call occurs. For example the [first] getter listens to the stream, then returns the first event that listener receives. This is not necessarily the first even emitted by the stream, but the first of the _remaining_ events of the broadcast stream.

When the "done" event is fired, subscribers are unsubscribed before receiving the event. After the event has been sent, the stream has no subscribers. Adding new subscribers to a broadcast stream after this point is allowed, but they will just receive a new "done" event as soon as possible.

Stream subscriptions always respect "pause" requests. If necessary they need to buffer their input, but often, and preferably they can simply request their input to pause too.

The default implementation of [isBroadcast] returns false. A broadcast stream inheriting from [Stream] must override [isBroadcast] to return `true` if it wants to signal that it behaves like a broadcast stream.

## 构造函数

### empty

```dart
const Stream.empty({@Since("3.2") bool broadcast})
```

Creates an empty broadcast stream.

This is a stream which does nothing except sending a done event when it's listened to.

Example:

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

The stream defaults to being a broadcast stream, as reported by [isBroadcast]. This value can be changed by passing `false` as the [broadcast] parameter, which defaults to `true`.

The stream can be listened to more than once, whether it reports itself as broadcast or not.

### error

```dart
Stream.error(Object error, [StackTrace? stackTrace])
```

Creates a stream which emits a single error event before completing.

This stream emits a single error event of [error] and [stackTrace] and then completes with a done event.

Example:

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
tryThings(Stream<int>.error('Error')); // prints "Error".
```

The returned stream is effectively equivalent to one created by `Future<T>.error(error, stackTrace).asStream()`, by or `(() async* { throw error; } ())`, except that you can control the stack trace as well.

### eventTransformed

```dart
Stream.eventTransformed(
  Stream<dynamic> source,
  EventSink<dynamic> mapSink(EventSink<T> sink),
)
```

Creates a stream where all events of an existing stream are piped through a sink-transformation.

The given [mapSink] closure is invoked when the returned stream is listened to. All events from the [source] are added into the event sink that is returned from the invocation. The transformation puts all transformed events into the sink the [mapSink] closure received during its invocation. Conceptually the [mapSink] creates a transformation pipe with the input sink being the returned [EventSink] and the output sink being the sink it received.

This constructor is frequently used to build transformers.

Example use for a duplicating transformer:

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
  // Some generic types omitted for brevity.
  Stream bind(Stream stream) => Stream<String>.eventTransformed(
      stream,
      (EventSink sink) => DuplicationSink(sink));
}

stringStream.transform(DuplicationTransformer());
```

The resulting stream is a broadcast stream if [source] is.

### fromFuture

```dart
Stream.fromFuture(Future<T> future)
```

Creates a new single-subscription stream from the future.

When the future completes, the stream will fire one event, either data or error, and then close with a done-event.

Example:

```dart
Future<String> futureTask() async {
  await Future.delayed(const Duration(seconds: 5));
  return 'Future complete';
}

final stream = Stream<String>.fromFuture(futureTask());
stream.listen(print,
    onDone: () => print('Done'), onError: print);

// Outputs:
// "Future complete" after 'futureTask' finished.
// "Done" when stream completed.
```

### fromFutures

```dart
Stream.fromFutures(Iterable<Future<T>> futures)
```

Create a single-subscription stream from a group of futures.

The stream reports the results of the futures on the stream in the order in which the futures complete. Each future provides either a data event or an error event, depending on how the future completes.

If some futures have already completed when `Stream.fromFutures` is called, their results will be emitted in some unspecified order.

When all futures have completed, the stream is closed.

If [futures] is empty, the stream closes as soon as possible.

Example:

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

// Outputs:
// 10 after 'waitTask' finished.
// "Future complete" after 'doneTask' finished.
// "Done" when stream completed.
```

### fromIterable

```dart
Stream.fromIterable(Iterable<T> elements)
```

Creates a stream that gets its data from [elements].

The iterable is iterated when the stream receives a listener, and stops iterating if the listener cancels the subscription, or if the [Iterator.moveNext] method returns `false` or throws. Iteration is suspended while the stream subscription is paused.

If calling [Iterator.moveNext] on `elements.iterator` throws, the stream emits that error and then it closes. If reading [Iterator.current] on `elements.iterator` throws, the stream emits that error, but keeps iterating.

Can be listened to more than once. Each listener iterates [elements] independently.

Example:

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

Creates a multi-subscription stream.

Each time the created stream is listened to, the [onListen] callback is invoked with a new [MultiStreamController], which forwards events to the [StreamSubscription] returned by that [listen] call.

This allows each listener to be treated as an individual stream.

The [MultiStreamController] does not support reading its [StreamController.stream]. Setting its [StreamController.onListen] has no effect since the [onListen] callback is called instead, and the [StreamController.onListen] won't be called later. The controller acts like an asynchronous controller, but provides extra methods for delivering events synchronously.

If [isBroadcast] is set to `true`, the returned stream's [Stream.isBroadcast] will be `true`. This has no effect on the stream behavior, it is up to the [onListen] function to act like a broadcast stream if it claims to be one.

A multi-subscription stream can behave like any other stream. If the [onListen] callback throws on every call after the first, the stream behaves like a single-subscription stream. If the stream emits the same events to all current listeners, it behaves like a broadcast stream.

It can also choose to emit different events to different listeners. For example, a stream which repeats the most recent non-`null` event to new listeners, could be implemented as this example:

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

Creates a stream that repeatedly emits events at [period] intervals.

The event values are computed by invoking [computation]. The argument to this callback is an integer that starts with 0 and is incremented for every event.

The [period] must be a non-negative [Duration].

If [computation] is omitted, the event values will all be `null`.

The [computation] must not be omitted if the event type [T] does not allow `null` as a value.

Example:

```dart
final stream =
    Stream<int>.periodic(const Duration(
        seconds: 1), (count) => count * count).take(5);

stream.forEach(print); // Outputs event values 0,1,4,9,16.
```

### value

```dart
Stream.value(T value)
```

Creates a stream which emits a single data event before closing.

This stream emits a single data event of [value] and then closes with a done event.

Example:

```dart
Future<void> printThings(Stream<String> data) async {
  await for (var x in data) {
    print(x);
  }
}
printThings(Stream<String>.value('ok')); // prints "ok".
```

The returned stream is effectively equivalent to one created by `(() async* { yield value; } ())` or `Future<T>.value(value).asStream()`.

## 静态方法

### castFrom

```dart
Stream<T> castFrom(Stream<S> source)
```

Adapts [source] to be a `Stream<T>`.

This allows [source] to be used at the new type, but at run-time it must satisfy the requirements of both the new type and its original type.

Data events created by the source stream must also be instances of [T].

## 实例属性

### first

no setter
The first element of this stream.

Stops listening to this stream after the first element has been received.

Internally the method cancels its subscription after the first element. This means that single-subscription (non-broadcast) streams are closed and cannot be reused after a call to this getter.

If an error event occurs before the first data event, the returned future is completed with that error.

If this stream is empty (a done event occurs before the first data event), the returned future completes with an error.

Except for the type of the error, this method is equivalent to `this.elementAt(0)`.

### isBroadcast

no setter
Whether this stream is a broadcast stream.

### isEmpty

no setter
Whether this stream contains any elements.

Waits for the first element of this stream, then completes the returned future with `false`. If this stream ends without emitting any elements, the returned future is completed with `true`.

If the first event is an error, the returned future is completed with that error.

This operation listens to this stream, and a non-broadcast stream cannot be reused after checking whether it is empty.

### last

no setter
The last element of this stream.

If this stream emits an error event, the returned future is completed with that error and processing stops.

If this stream is empty (the done event is the first event), the returned future completes with an error.

### length

no setter
The number of elements in this stream.

Waits for all elements of this stream. When this stream ends, the returned future is completed with the number of elements.

If this stream emits an error, the returned future is completed with that error, and processing stops.

This operation listens to this stream, and a non-broadcast stream cannot be reused after finding its length.

### single

no setter
The single element of this stream.

If this stream emits an error event, the returned future is completed with that error and processing stops.

If this [Stream] is empty or has more than one element, the returned future completes with an error.

## 实例方法

### any

```dart
Future<bool> any(bool test(T element))
```

Checks whether [test] accepts any element provided by this stream.

Calls [test] on each element of this stream. If the call returns `true`, the returned future is completed with `true` and processing stops.

If this stream ends without finding an element that [test] accepts, the returned future is completed with `false`.

If this stream emits an error, or if the call to [test] throws, the returned future is completed with that error, and processing stops.

Example:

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

Returns a multi-subscription stream that produces the same events as this.

The returned stream will subscribe to this stream when its first subscriber is added, and will stay subscribed until this stream ends, or a callback cancels the subscription.

If [onListen] is provided, it is called with a subscription-like object that represents the underlying subscription to this stream. It is possible to pause, resume or cancel the subscription during the call to [onListen]. It is not possible to change the event handlers, including using [StreamSubscription.asFuture].

If [onCancel] is provided, it is called in a similar way to [onListen] when the returned stream stops having listeners. If it later gets a new listener, the [onListen] function is called again.

Use the callbacks, for example, for pausing the underlying subscription while having no subscribers to prevent losing events, or canceling the subscription when there are no listeners.

Cancelling is intended to be used when there are no current subscribers. If the subscription passed to `onListen` or `onCancel` is cancelled, then no further events are ever emitted by current subscriptions on the returned broadcast stream, not even a done event.

Example:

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

await Future.delayed(const Duration(milliseconds: 3500)); // 3.5 second
// Outputs:
// Even: 0
// Odd: 1
// Even: 2
oddNumberListener.cancel(); // Nothing printed.
evenNumberListener.cancel(); // "Stream paused"
await Future.delayed(const Duration(seconds: 2));
print(await broadcastStream.first); // "Stream resumed"
// Outputs:
// 3
```

### asyncExpand

```dart
Stream<E> asyncExpand(Stream<E>? convert(T event))
```

Transforms each element into a sequence of asynchronous events.

Returns a new stream and for each event of this stream, do the following:

- If the event is an error event or a done event, it is emitted directly by the returned stream.
- Otherwise it is an element. Then the [convert] function is called with the element as argument to produce a convert-stream for the element.
- If that call throws, the error is emitted on the returned stream.
- If the call returns `null`, no further action is taken for the elements.
- Otherwise, this stream is paused and convert-stream is listened to. Every data and error event of the convert-stream is emitted on the returned stream in the order it is produced. When the convert-stream ends, this stream is resumed.

The returned stream is a broadcast stream if this stream is.

### asyncMap

```dart
Stream<E> asyncMap(FutureOr<E> convert(T event))
```

Creates a new stream with each data event of this stream asynchronously mapped to a new event.

This acts like [map], in that [convert] function is called once per data event, but here [convert] may be asynchronous and return a [Future]. If that happens, this stream waits for that future to complete before continuing with further events.

The returned stream is a broadcast stream if this stream is.

### cast

```dart
Stream<R> cast()
```

Adapt this stream to be a `Stream<R>`.

This stream is wrapped as a `Stream<R>` which checks at run-time that each data event emitted by this stream is also an instance of [R].

### contains

```dart
Future<bool> contains(Object? needle)
```

Returns whether [needle] occurs in the elements provided by this stream.

Compares each element of this stream to [needle] using [Object.==]. If an equal element is found, the returned future is completed with `true`. If this stream ends without finding a match, the future is completed with `false`.

If this stream emits an error, or the call to [Object.==] throws, the returned future is completed with that error, and processing stops.

Example:

```dart
final result = await Stream.fromIterable(['Year', 2021, 12, 24, 'Dart'])
    .contains('Dart');
print(result); // true
```

### distinct

```dart
Stream<T> distinct([bool equals(T previous, T next)?])
```

Skips data events if they are equal to the previous data event.

The returned stream provides the same events as this stream, except that it never provides two consecutive data events that are equal. That is, errors are passed through to the returned stream, and data events are passed through if they are distinct from the most recently emitted data event.

Equality is determined by the provided [equals] method. If that is omitted, the '==' operator on the last provided data element is used.

If [equals] throws, the data event is replaced by an error event containing the thrown error. The behavior is equivalent to the original stream emitting the error event, and it doesn't change what the most recently emitted data event is.

The returned stream is a broadcast stream if this stream is. If a broadcast stream is listened to more than once, each subscription will individually perform the `equals` test.

Example:

```dart
final stream = Stream.fromIterable([2, 6, 6, 8, 12, 8, 8, 2]).distinct();
stream.forEach(print); // Outputs events: 2,6,8,12,8,2.
```

### drain

```dart
Future<E> drain([E? futureValue])
```

Discards all data on this stream, but signals when it is done or an error occurred.

When subscribing using [drain], cancelOnError will be true. This means that the future will complete with the first error on this stream and then cancel the subscription.

If this stream emits an error, the returned future is completed with that error, and processing is stopped.

In case of a `done` event the future completes with the given [futureValue].

The [futureValue] must not be omitted if `null` is not assignable to [E].

Example:

```dart
final result = await Stream.fromIterable([1, 2, 3]).drain(100);
print(result); // Outputs: 100.
```

### elementAt

```dart
Future<T> elementAt(int index)
```

Returns the value of the [index]th data event of this stream.

Stops listening to this stream after the [index]th data event has been received.

Internally the method cancels its subscription after these elements. This means that single-subscription (non-broadcast) streams are closed and cannot be reused after a call to this method.

If an error event occurs before the value is found, the future completes with this error.

If a done event occurs before the value is found, the future completes with a [RangeError].

### every

```dart
Future<bool> every(bool test(T element))
```

Checks whether [test] accepts all elements provided by this stream.

Calls [test] on each element of this stream. If the call returns `false`, the returned future is completed with `false` and processing stops.

If this stream ends without finding an element that [test] rejects, the returned future is completed with `true`.

If this stream emits an error, or if the call to [test] throws, the returned future is completed with that error, and processing stops.

Example:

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

Transforms each element of this stream into a sequence of elements.

Returns a new stream where each element of this stream is replaced by zero or more data events. The event values are provided as an [Iterable] by a call to [convert] with the element as argument, and the elements of that iterable is emitted in iteration order. If calling [convert] throws, or if the iteration of the returned values throws, the error is emitted on the returned stream and iteration ends for that element of this stream.

Error events and the done event of this stream are forwarded directly to the returned stream.

The returned stream is a broadcast stream if this stream is. If a broadcast stream is listened to more than once, each subscription will individually call `convert` and expand the events.

### firstWhere

```dart
Future<T> firstWhere(bool test(T element), {T orElse()?})
```

Finds the first element of this stream matching [test].

Returns a future that is completed with the first element of this stream for which [test] returns `true`.

{@template stream_where_or_else}
If no such element is found before this stream is done, and an [orElse] function is provided, the result of calling [orElse] becomes the value of the future. If [orElse] throws, the returned future is completed with that error.
{@endtemplate}

If this stream emits an error before the first matching element, the returned future is completed with that error, and processing stops.

Stops listening to this stream after the first matching element or error has been received.

Internally the method cancels its subscription after the first element that matches the predicate. This means that single-subscription (non-broadcast) streams are closed and cannot be reused after a call to this method.

If an error occurs, or if this stream ends without finding a match and with no [orElse] function provided, the returned future is completed with an error.

Example:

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

Combines a sequence of values by repeatedly applying [combine].

Similar to [Iterable.fold], this function maintains a value, starting with [initialValue] and updated for each element of this stream. For each element, the value is updated to the result of calling [combine] with the previous value and the element.

When this stream is done, the returned future is completed with the value at that time. For an empty stream, the future is completed with [initialValue].

If this stream emits an error, or the call to [combine] throws, the returned future is completed with that error, and processing is stopped.

Example:

```dart
final result = await Stream.fromIterable([2, 6, 10, 8, 2])
    .fold<int>(10, (previous, element) => previous + element);
print(result); // 38
```

### forEach

```dart
Future<void> forEach(void action(T element))
```

Executes [action] on each element of this stream.

Completes the returned [Future] when all elements of this stream have been processed.

If this stream emits an error, or if the call to [action] throws, the returned future completes with that error, and processing stops.

### handleError

```dart
Stream<T> handleError(Function onError, {bool test(error)?})
```

Creates a wrapper Stream that intercepts some errors from this stream.

If this stream sends an error that matches [test], then it is intercepted by the [onError] function.

The [onError] callback must be of type `void Function(Object error)` or `void Function(Object error, StackTrace)`. The function type determines whether [onError] is invoked with a stack trace argument. The stack trace argument may be [StackTrace.empty] if this stream received an error without a stack trace.

An asynchronous error `error` is matched by a test function if `test(error)` returns true. If [test] is omitted, every error is considered matching.

If the error is intercepted, the [onError] function can decide what to do with it. It can throw if it wants to raise a new (or the same) error, or simply return to make this stream forget the error. If the received `error` value is thrown again by the [onError] function, it acts like a `rethrow` and it is emitted along with its original stack trace, not the stack trace of the `throw` inside [onError].

If you need to transform an error into a data event, use the more generic [Stream.transform] to handle the event by writing a data event to the output sink.

The returned stream is a broadcast stream if this stream is. If a broadcast stream is listened to more than once, each subscription will individually perform the `test` and handle the error.

Example:

```dart
Stream.periodic(const Duration(seconds: 1), (count) {
  if (count == 2) {
    throw Exception('Exceptional event');
  }
  return count;
}).take(4).handleError(print).forEach(print);

// Outputs:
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

Combines the string representation of elements into a single string.

Each element is converted to a string using its [Object.toString] method. If [separator] is provided, it is inserted between element string representations.

The returned future is completed with the combined string when this stream is done.

If this stream emits an error, or the call to [Object.toString] throws, the returned future is completed with that error, and processing stops.

Example:

```dart
final result = await Stream.fromIterable(['Mars', 'Venus', 'Earth'])
    .join('--');
print(result); // 'Mars--Venus--Earth'
```

### lastWhere

```dart
Future<T> lastWhere(bool test(T element), {T orElse()?})
```

Finds the last element in this stream matching [test].

Returns a future that is completed with the last element of this stream for which [test] returns `true`.

{@macro stream_where_or_else}

If this stream emits an error at any point, the returned future is completed with that error, and the subscription is canceled.

A non-error result cannot be provided before this stream is done.

Similar too [firstWhere], except that the last matching element is found instead of the first.

Example:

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

Adds a subscription to this stream.

Returns a [StreamSubscription] which handles events from this stream using the provided [onData], [onError] and [onDone] handlers. The handlers can be changed on the subscription, but they start out as the provided functions.

On each data event from this stream, the subscriber's [onData] handler is called. If [onData] is `null`, nothing happens.

On errors from this stream, the [onError] handler is called with the error object and possibly a stack trace.

The [onError] callback must be of type `void Function(Object error)` or `void Function(Object error, StackTrace)`. The function type determines whether [onError] is invoked with a stack trace argument. The stack trace argument may be [StackTrace.empty] if this stream received an error without a stack trace.

Otherwise it is called with just the error object. If [onError] is omitted, any errors on this stream are considered unhandled, and will be passed to the current [Zone]'s error handler. By default unhandled async errors are treated as if they were uncaught top-level errors.

If this stream closes and sends a done event, the [onDone] handler is called. If [onDone] is `null`, nothing happens.

If [cancelOnError] is `true`, the subscription is automatically canceled when the first error event is delivered. The default is `false`.

While a subscription is paused, or when it has been canceled, the subscription doesn't receive events and none of the event handler functions are called.

### map

```dart
Stream<S> map(S convert(T event))
```

Transforms each element of this stream into a new stream event.

Creates a new stream that converts each element of this stream to a new value using the [convert] function, and emits the result.

For each data event, `o`, in this stream, the returned stream provides a data event with the value `convert(o)`. If [convert] throws, the returned stream reports it as an error event instead.

Error and done events are passed through unchanged to the returned stream.

The returned stream is a broadcast stream if this stream is. The [convert] function is called once per data event per listener. If a broadcast stream is listened to more than once, each subscription will individually call [convert] on each data event.

Unlike [transform], this method does not treat the stream as chunks of a single value. Instead each event is converted independently of the previous and following events, which may not always be correct. For example, UTF-8 encoding, or decoding, will give wrong results if a surrogate pair, or a multibyte UTF-8 encoding, is split into separate events, and those events are attempted encoded or decoded independently.

Example:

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

Pipes the events of this stream into [streamConsumer].

All events of this stream are added to `streamConsumer` using [StreamConsumer.addStream]. The `streamConsumer` is closed when this stream has been successfully added to it - when the future returned by `addStream` completes without an error.

Returns a future which completes when this stream has been consumed and the consumer has been closed.

The returned future completes with the same result as the future returned by [StreamConsumer.close]. If the call to [StreamConsumer.addStream] fails in some way, this method fails in the same way.

### reduce

```dart
Future<T> reduce(T combine(T previous, T element))
```

Combines a sequence of values by repeatedly applying [combine].

Similar to [Iterable.reduce], this function maintains a value, starting with the first element of this stream and updated for each further element of this stream. For each element after the first, the value is updated to the result of calling [combine] with the previous value and the element.

When this stream is done, the returned future is completed with the value at that time.

If this stream is empty, the returned future is completed with an error. If this stream emits an error, or the call to [combine] throws, the returned future is completed with that error, and processing is stopped.

Example:

```dart
final result = await Stream.fromIterable([2, 6, 10, 8, 2])
    .reduce((previous, element) => previous + element);
print(result); // 28
```

### singleWhere

```dart
Future<T> singleWhere(bool test(T element), {T orElse()?})
```

Finds the single element in this stream matching [test].

Returns a future that is completed with the single element of this stream for which [test] returns `true`.

{@macro stream_where_or_else}

Only one element may match. If more than one matching element is found an error is thrown, regardless of whether [orElse] was passed.

If this stream emits an error at any point, the returned future is completed with that error, and the subscription is canceled.

A non-error result cannot be provided before this stream is done.

Similar to [lastWhere], except that it is an error if more than one matching element occurs in this stream.

Example:

```dart
var result = await Stream.fromIterable([1, 2, 3, 6, 9, 12])
    .singleWhere((element) => element % 4 == 0, orElse: () => -1);
print(result); // 12

result = await Stream.fromIterable([2, 6, 8, 12, 24, 32])
    .singleWhere((element) => element % 9 == 0, orElse: () => -1);
print(result); // -1

result = await Stream.fromIterable([2, 6, 8, 12, 24, 32])
    .singleWhere((element) => element % 6 == 0, orElse: () => -1);
// Throws.
```

### skip

```dart
Stream<T> skip(int count)
```

Skips the first [count] data events from this stream.

Returns a stream that emits the same events as this stream would if listened to at the same time, except that the first [count] data events are not emitted. The returned stream is done when this stream is.

If this stream emits fewer than [count] data events before being done, the returned stream emits no data events.

The returned stream is a broadcast stream if this stream is. For a broadcast stream, the events are only counted from the time the returned stream is listened to.

Example:

```dart
final stream =
    Stream<int>.periodic(const Duration(seconds: 1), (i) => i).skip(7);
stream.forEach(print); // Skips events 0, ..., 6. Outputs events: 7, ...
```

### skipWhile

```dart
Stream<T> skipWhile(bool test(T element))
```

Skip data events from this stream while they are matched by [test].

Returns a stream that emits the same events as this stream, except that data events are not emitted until a data event fails `test`. The test fails when called with a data event if it returns a non-`true` value or if the call to `test` throws. If the call throws, the error is emitted as an error event on the returned stream instead of the data event, otherwise the event that made `test` return non-true is emitted as the first data event.

Error and done events are provided by the returned stream unmodified.

The returned stream is a broadcast stream if this stream is. For a broadcast stream, the events are only tested from the time the returned stream is listened to.

Example:

```dart
final stream = Stream<int>.periodic(const Duration(seconds: 1), (i) => i)
    .take(10)
    .skipWhile((x) => x < 5);
stream.forEach(print); // Outputs events: 5, ..., 9.
```

### take

```dart
Stream<T> take(int count)
```

Provides at most the first [count] data events of this stream.

Returns a stream that emits the same events that this stream would if listened to at the same time, until either this stream ends or it has emitted [count] data events, at which point the returned stream is done.

If this stream produces fewer than [count] data events before it's done, so will the returned stream.

Starts listening to this stream when the returned stream is listened to and stops listening when the first [count] data events have been received.

This means that if this is a single-subscription (non-broadcast) streams it cannot be reused after the returned stream has been listened to.

If this is a broadcast stream, the returned stream is a broadcast stream. In that case, the events are only counted from the time the returned stream is listened to.

Example:

```dart
final stream =
    Stream<int>.periodic(const Duration(seconds: 1), (i) => i)
        .take(60);
stream.forEach(print); // Outputs events: 0, ... 59.
```

### takeWhile

```dart
Stream<T> takeWhile(bool test(T element))
```

Forwards data events while [test] is successful.

Returns a stream that provides the same events as this stream until [test] fails for a data event. The returned stream is done when either this stream is done, or when this stream first emits a data event that fails [test].

The `test` call is considered failing if it returns a non-`true` value or if it throws. If the `test` call throws, the error is emitted as the last event on the returned streams.

Stops listening to this stream after the accepted elements.

Internally the method cancels its subscription after these elements. This means that single-subscription (non-broadcast) streams are closed and cannot be reused after a call to this method.

The returned stream is a broadcast stream if this stream is. For a broadcast stream, the events are only tested from the time the returned stream is listened to.

Example:

```dart
final stream = Stream<int>.periodic(const Duration(seconds: 1), (i) => i)
    .takeWhile((event) => event < 6);
stream.forEach(print); // Outputs events: 0, ..., 5.
```

### timeout

```dart
Stream<T> timeout(
  Duration timeLimit, {
  void onTimeout(EventSink<T> sink)?,
})
```

Creates a new stream with the same events as this stream.

When someone is listening on the returned stream and more than [timeLimit] passes without any event being emitted by this stream, the [onTimeout] function is called, which can then emit further events on the returned stream.

The countdown starts when the returned stream is listened to, and is restarted when an event from this stream is emitted, or when listening on the returned stream is paused and resumed. The countdown is stopped when listening on the returned stream is paused or cancelled. No new countdown is started when a countdown completes and the [onTimeout] function is called, even if events are emitted. If the delay between events of this stream is multiple times [timeLimit], at most one timeout will happen between events.

The [onTimeout] function is called with one argument: an [EventSink] that allows putting events into the returned stream. This `EventSink` is only valid during the call to [onTimeout]. Calling [EventSink.close] on the sink passed to [onTimeout] closes the returned stream, and no further events are processed.

If [onTimeout] is omitted, a timeout will emit a [TimeoutException] into the error channel of the returned stream. If the call to [onTimeout] throws, the error is emitted as an error on the returned stream.

The returned stream is a broadcast stream if this stream is. If a broadcast stream is listened to more than once, each subscription will have its individually timer that starts counting on listen, and the subscriptions' timers can be paused individually.

Example:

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

// Outputs:
// TimeOut occurred
// Done
```

### toList

```dart
Future<List<T>> toList()
```

Collects all elements of this stream in a [List].

Creates a `List<T>` and adds all elements of this stream to the list in the order they arrive. When this stream ends, the returned future is completed with that list.

If this stream emits an error, the returned future is completed with that error, and processing stops.

### toSet

```dart
Future<Set<T>> toSet()
```

Collects the data of this stream in a [Set].

Creates a `Set<T>` and adds all elements of this stream to the set. in the order they arrive. When this stream ends, the returned future is completed with that set.

The returned set is the same type as created by `<T>{}`. If another type of set is needed, either use [forEach] to add each element to the set, or use `toList().then((list) => new SomeOtherSet.from(list))` to create the set.

If this stream emits an error, the returned future is completed with that error, and processing stops.

### transform

```dart
Stream<S> transform(StreamTransformer<T, S> streamTransformer)
```

Applies [streamTransformer] to this stream.

Returns the transformed stream, that is, the result of `streamTransformer.bind(this)`. This method simply allows writing the call to `streamTransformer.bind` in a chained fashion, like

```dart
stream.map(mapping).transform(transformation).toList()
```

which can be more convenient than calling `bind` directly.

The [streamTransformer] can return any stream. Whether the returned stream is a broadcast stream or not, and which elements it will contain, is entirely up to the transformation.

This method should always be used for transformations which treat the entire stream as representing a single value which has perhaps been split into several parts for transport, like a file being read from disk or being fetched over a network. The transformation will then produce a new stream which transforms the stream's value incrementally (perhaps using [Converter.startChunkedConversion]). The resulting stream may again be chunks of the result, but does not have to correspond to specific events from the source string.

### where

```dart
Stream<T> where(bool test(T event))
```

Creates a new stream from this stream that discards some elements.

The new stream sends the same error and done events as this stream, but it only sends the data events that satisfy the [test].

If the [test] function throws, the data event is dropped and the error is emitted on the returned stream instead.

The returned stream is a broadcast stream if this stream is. If a broadcast stream is listened to more than once, each subscription will individually perform the `test`.

Example:

```dart
final stream =
    Stream<int>.periodic(const Duration(seconds: 1), (count) => count)
        .take(10);

final customStream = stream.where((event) => event > 3 && event <= 6);
customStream.listen(print); // Outputs event values: 4,5,6.
```
