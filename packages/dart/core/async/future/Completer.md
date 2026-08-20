---
title: Completer
slug: Completer-class
---

一种用于生成 Future 对象，并在稍后用某个值或错误将其完成（complete）的方式。

大多数情况下，创建 Future 最简单的方式就是使用某个 [Future] 构造函数来捕获单次异步计算的结果：

```dart
Future(() { doSomething(); return result; });
```

或者，如果该 Future 表示一系列异步计算的结果，则可以使用 [Future.then] 或 [Future] 上的类似函数将它们串联起来：

```dart
Future doStuff(){
  return someAsyncOperation().then((result) {
    return someOtherAsyncOperation(result);
  });
}
```

如果你确实需要从零开始创建一个 Future——例如，将基于回调的 API 转换为基于 Future 的 API 时——可以按如下方式使用 Completer：

```dart
class AsyncOperation {
  final Completer _completer = new Completer();

  Future<T> doOperation() {
    _startOperation();
    return _completer.future; // 将 Future 对象返回给客户端。
  }

  // 值就绪时，会有代码调用此方法。
  void _finishOperation(T result) {
    _completer.complete(result);
  }

  // 如果出现问题，调用此方法。
  void _errorHappened(error) {
    _completer.completeError(error);
  }
}
```

## 构造函数

### new

```dart
Completer()
```

创建一个新的 completer。

创建一个新 Future 的通用流程是：1）创建一个新的 completer；2）将它的 future 交出去；3）在稍后某个时刻调用 [complete] 或 [completeError]。

此 completer 会异步完成该 future。也就是说，调用 [complete] 或 [completeError] 时，注册在该 future 上的回调不会立即被调用，而是会延迟到之后的某个微任务中执行。

示例：

```dart
var completer = new Completer();
handOut(completer.future);
later: {
  completer.complete('completion value');
}
```

### sync

```dart
Completer.sync()
```

同步完成该 future。

除非已知该 future 的完成结果就是另一个异步操作的最终结果，否则应避免使用此构造函数。如果拿不准，请使用默认的 [Completer] 构造函数。

使用普通的异步 completer 永远不会产生错误的行为，但错误地使用同步 completer 可能会导致原本正确的程序出问题。

同步 completer 仅用于优化事件传播——当一个异步事件会立即触发另一个异步事件时使用。除非能保证对 [complete] 和 [completeError] 的调用发生在不会破坏 `Future` 不变式（invariants）的位置，否则不应使用它。

同步完成意味着：在同步 completer 上调用 [complete] 或 [completeError] 方法时，该 completer 的 future 会立即被完成，同时也会立即调用注册在该 future 上的所有回调。

同步完成绝不能违反这样一条规则：在某个 future 上添加回调后，该回调必须等到添加它的代码执行完毕之后才能被调用。因此，同步完成只能发生在另一个同步事件的最末尾（即"尾部位置"），因为只有在那个位置，立即完成该 future 才等效于返回事件循环、并在下一个微任务中完成该 future。

示例：

```dart
var completer = Completer.sync();
// 此处的完成是异步 onDone 事件的结果。
// 完成之后没有再执行其他操作，因此可以安全地
// 使用 Completer.sync 构造函数。
stream.listen(print, onDone: () { completer.complete("done"); });
```

反面示例。请勿使用这段代码，仅用于说明：

```dart
var completer = Completer.sync();
completer.future.then((_) { bar(); });
// 此处的完成是异步 onDone 事件的结果。
// 但完成之后仍然执行了其他代码，因此这种
// 操作*不*安全。
stream.listen(print, onDone: () {
  completer.complete("done");
  foo();  // 这种情况下，foo() 会在 bar() 之后运行。
});
```

## 实例属性

### future

no setter
此 completer 所完成的 future。

当调用 [complete] 或 [completeError] 时，该 future 就会被完成。

### isCompleted

no setter
[future] 是否已被完成。

反映的是 [complete] 或 [completeError] 是否已被调用。值为 `true` 并不一定意味着此 future 的监听者已经被调用，这可能是因为该 completer 通常要等到之后的某个微任务才会传播结果，也可能是因为调用 [complete] 时传入的 future 本身尚未完成。

当此值为 `true` 时，不得再次调用 [complete] 或 [completeError]。

## 实例方法

### complete

```dart
void complete([FutureOr<T>? value])
```

用提供的值完成 [future]。

该值必须是类型 [T] 的值，或者是类型为 `Future<T>` 的 future。如果省略该值或传入 `null`，且 `T` 不可为空，则调用 `complete` 会抛出异常。

如果该值本身是一个 future，则此 completer 会等待该 future 完成，并以相同的结果（无论是成功还是错误）完成自身。

[complete] 或 [completeError] 至多只能被调用一次。

此 future 的所有监听者都会收到该值的通知。

### completeError

```dart
void completeError(Object error, [StackTrace? stackTrace])
```

用一个错误完成 [future]。

[complete] 或 [completeError] 至多只能被调用一次。

以错误完成一个 future，表示在尝试生成某个值的过程中抛出了异常。

如果 [error] 是一个 [Future]，则该 future 本身会被用作错误值。如果你想以该 future 的结果来完成，可以使用：

```dart
thisCompleter.complete(theFuture)
```

或者，如果你只想处理来自该 future 的错误，可以使用：

```dart
theFuture.catchError(thisCompleter.completeError);
```

在调用 [completeError] 之前，[future] 必须已经安装了错误处理程序，否则 [error] 会被视为未捕获的错误。

```dart
void doStuff() {
  // 输出类似如下的消息：
  // Uncaught Error: Assertion failed: "future not consumed"
  Completer().completeError(AssertionError('future not consumed'));
}
```

你可以通过 [Future.catchError]、[Future.then] 或 `await` 操作来安装错误处理程序。

```dart
void doStuff() {
  final c = Completer();
  c.future.catchError((e) {
    // 处理该错误。
  });
  c.completeError(AssertionError('future not consumed'));
}
```

关于未捕获错误的详细信息，请参阅 [Zones article](https://dart.dev/articles/archive/zones#handling-uncaught-errors)（Zone 文章）。
