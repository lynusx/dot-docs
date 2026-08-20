---
title: StreamSubscription
slug: StreamSubscription-class
---

对来自某个 [Stream] 的事件的一个订阅。

当你使用 [Stream.listen] 监听某个 [Stream] 时，会返回一个 [StreamSubscription] 对象。

该订阅将事件提供给监听者，并持有用于处理这些事件的回调。该订阅还可用于取消对事件的订阅，或临时暂停来自该流的事件。

示例：

```dart
final stream = Stream.periodic(const Duration(seconds: 1), (i) => i * i)
    .take(10);

final subscription = stream.listen(print); // A StreamSubscription<int>.
```

要暂停该订阅，使用 [pause]。

```dart continued
// 执行一些操作。
subscription.pause();
print(subscription.isPaused); // true
```

要在暂停后恢复，使用 [resume]。

```dart continued
// 执行一些操作。
subscription.resume();
print(subscription.isPaused); // false
```

要取消该订阅，使用 [cancel]。

```dart continued
// 执行一些操作。
subscription.cancel();
```

## 实例属性

### isPaused

no setter
此 [StreamSubscription] 当前是否处于暂停状态。

如果该流订阅上调用 [pause] 的次数多于调用 [resume] 的次数，该订阅即处于暂停状态，此 getter 返回 `true`。

如果该流当前可以发出事件，或该订阅已完成或已被取消，则返回 `false`。

## 实例方法

### asFuture

```dart
Future<E> asFuture([E? futureValue])
```

返回一个处理 [onDone] 和 [onError] 回调的 future。

此方法会用新的回调*覆盖*现有的 [onDone] 和 [onError] 回调，新回调会使返回的 future 完成。

如果发生错误，该订阅会自动取消（即便监听时 `cancelOnError` 被设为 `false`）。

如果发生 `done` 事件，该 future 会以给定的 [futureValue] 完成。

如果省略 [futureValue]，则默认使用值 `null as E`。如果 `E` 不可为空，调用 [asFuture] 时会立即抛出异常。

### cancel

```dart
Future<void> cancel()
```

取消此订阅。

调用此方法后，该订阅将不再接收任何事件。

该流可能需要关闭事件源，并在订阅取消后进行清理。

返回一个 future，它会在流完成清理后完成。

清理通常发生在流需要释放资源时。例如，某个流可能需要关闭一个已打开的文件（这是一个异步操作）。如果监听者想在取消订阅后删除该文件，就必须等待该清理 future 完成。

如果清理过程抛出异常（这本不应该发生），返回的 future 会以该错误完成。

### onData

```dart
void onData(void handleData(T data)?)
```

替换此订阅的数据事件处理器。

调用此函数之后，[handleData] 函数会在该流每次产生数据事件时被调用。如果 [handleData] 为 `null`，数据事件将被忽略。

此方法会替换由调用 [Stream.listen] 设置的当前处理器，或替换此前调用 [onData] 所设置的处理器。

### onDone

```dart
void onDone(void handleDone()?)
```

替换此订阅的完成事件处理器。

[handleDone] 函数会在该流关闭时被调用。此值可以为 `null`，此时不会调用任何函数。

此方法会替换由调用 [Stream.listen]、调用 [asFuture]，或此前调用 [onDone] 所设置的当前处理器。

### onError

```dart
void onError(Function? handleError)
```

替换此订阅的错误事件处理器。

[handleError] 函数必须能够以一个位置参数被调用，或以两个位置参数被调用（此时第二个参数始终是一个 [StackTrace]）。

[handleError] 参数可以为 `null`，此时后续的错误事件将被视为*未处理*，并会被报告给 [Zone.handleUncaughtError]。

提供的函数会针对该流订阅产生的所有错误事件被调用。

此方法会替换由调用 [Stream.listen]、调用 [asFuture]，或此前调用 [onError] 所设置的当前处理器。

### pause

```dart
void pause([Future<void>? resumeSignal])
```

请求该流暂停事件投递，直到进一步通知。

暂停期间，该订阅不会触发任何事件。如果它从事件源接收到事件，这些事件会被缓冲，直到该订阅恢复。对于非广播流，底层事件源通常会被告知已暂停，从而可以停止生成事件，直到该订阅恢复。

如果不希望在广播流上缓冲事件，且中间的事件并不重要，更好的做法是取消此订阅，并在需要事件时重新开始监听。

如果提供了 [resumeSignal]，该流订阅会在该 future 完成时撤销暂停，效果如同调用了 [resume]。如果该 future 以错误完成，流仍会恢复，但该错误会被视为未处理，并传递给 [Zone.handleUncaughtError]。

调用 [resume] 同样也会撤销一次暂停。

如果该订阅被暂停了多次，就必须进行相同次数的恢复才能使流重新开始。调用 [resume] 与某个 [resumeSignal] 完成，这两者是可以互换的——通过 `resumeSignal` 参数发起的 [pause] 可以通过调用 [resume] 来结束，反之，完成 [resumeSignal] 也可以结束另一次通过普通方式发起的 [pause]。

即使订阅并未处于暂停状态，调用 [resume] 或完成一个 [resumeSignal] 也是安全的，此时该恢复操作不会产生任何效果。

### resume

```dart
void resume()
```

在暂停后恢复。

此方法会撤销此前一次对 [pause] 的调用。当此前所有对 [pause] 的调用（可能是通过传给 [pause] 的 `resumeSignal` 完成的）都已被相应次数的 [resume] 抵消后，该流订阅才会再次发出事件。

即使订阅并未处于暂停状态，调用 [resume] 也是安全的，此时该恢复操作不会产生任何效果。
