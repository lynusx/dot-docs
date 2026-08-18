---
title: StreamSubscription
slug: StreamSubscription-class
---

A subscription on events from a [Stream].

When you listen on a [Stream] using [Stream.listen], a [StreamSubscription] object is returned.

The subscription provides events to the listener, and holds the callbacks used to handle the events. The subscription can also be used to unsubscribe from the events, or to temporarily pause the events from the stream.

Example:

```dart
final stream = Stream.periodic(const Duration(seconds: 1), (i) => i * i)
    .take(10);

final subscription = stream.listen(print); // A StreamSubscription<int>.
```

To pause the subscription, use [pause].

```dart continued
// Do some work.
subscription.pause();
print(subscription.isPaused); // true
```

To resume after the pause, use [resume].

```dart continued
// Do some work.
subscription.resume();
print(subscription.isPaused); // false
```

To cancel the subscription, use [cancel].

```dart continued
// Do some work.
subscription.cancel();
```

## 实例属性

### isPaused

no setter
Whether the [StreamSubscription] is currently paused.

If there have been more calls to [pause] than to [resume] on this stream subscription, the subscription is paused, and this getter returns `true`.

Returns `false` if the stream can currently emit events, or if the subscription has completed or been cancelled.

## 实例方法

### asFuture

```dart
Future<E> asFuture([E? futureValue])
```

Returns a future that handles the [onDone] and [onError] callbacks.

This method _overwrites_ the existing [onDone] and [onError] callbacks with new ones that complete the returned future.

In case of an error the subscription will automatically cancel (even when it was listening with `cancelOnError` set to `false`).

In case of a `done` event the future completes with the given [futureValue].

If [futureValue] is omitted, the value `null as E` is used as a default. If `E` is not nullable, this will throw immediately when [asFuture] is called.

### cancel

```dart
Future<void> cancel()
```

Cancels this subscription.

After this call, the subscription no longer receives events.

The stream may need to shut down the source of events and clean up after the subscription is canceled.

Returns a future that is completed once the stream has finished its cleanup.

Typically, cleanup happens when the stream needs to release resources. For example, a stream might need to close an open file (as an asynchronous operation). If the listener wants to delete the file after having canceled the subscription, it must wait for the cleanup future to complete.

If the cleanup throws, which it really shouldn't, the returned future completes with that error.

### onData

```dart
void onData(void handleData(T data)?)
```

Replaces the data event handler of this subscription.

The [handleData] function is called for each data event of the stream after this function is called. If [handleData] is `null`, data events are ignored.

This method replaces the current handler set by the invocation of [Stream.listen] or by a previous call to [onData].

### onDone

```dart
void onDone(void handleDone()?)
```

Replaces the done event handler of this subscription.

The [handleDone] function is called when the stream closes. The value may be `null`, in which case no function is called.

This method replaces the current handler set by the invocation of [Stream.listen], by calling [asFuture], or by a previous call to [onDone].

### onError

```dart
void onError(Function? handleError)
```

Replaces the error event handler of this subscription.

The [handleError] function must be able to be called with either one positional argument, or with two positional arguments where the seconds is always a [StackTrace].

The [handleError] argument may be `null`, in which case further error events are considered _unhandled_, and will be reported to [Zone.handleUncaughtError].

The provided function is called for all error events from the stream subscription.

This method replaces the current handler set by the invocation of [Stream.listen], by calling [asFuture], or by a previous call to [onError].

### pause

```dart
void pause([Future<void>? resumeSignal])
```

Requests that the stream pauses events until further notice.

While paused, the subscription will not fire any events. If it receives events from its source, they will be buffered until the subscription is resumed. For non-broadcast streams, the underlying source is usually informed about the pause, so it can stop generating events until the subscription is resumed.

To avoid buffering events on a broadcast stream, it is better to cancel this subscription, and start to listen again when events are needed, if the intermediate events are not important.

If [resumeSignal] is provided, the stream subscription will undo the pause when the future completes, as if by a call to [resume]. If the future completes with an error, the stream will still resume, but the error will be considered unhandled and is passed to [Zone.handleUncaughtError].

A call to [resume] will also undo a pause.

If the subscription is paused more than once, an equal number of resumes must be performed to resume the stream. Calls to [resume] and the completion of a [resumeSignal] are interchangeable - the [pause] which was passed a [resumeSignal] may be ended by a call to [resume], and completing the [resumeSignal] may end a different [pause].

It is safe to [resume] or complete a [resumeSignal] even when the subscription is not paused, and the resume will have no effect.

### resume

```dart
void resume()
```

Resumes after a pause.

This undoes one previous call to [pause]. When all previously calls to [pause] have been matched by a calls to [resume], possibly through a `resumeSignal` passed to [pause], the stream subscription may emit events again.

It is safe to [resume] even when the subscription is not paused, and the resume will have no effect.
