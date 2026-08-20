---
title: Future
slug: Future-class
---

某次异步计算的结果。

*异步计算*不能在启动时立即提供结果，这一点与同步计算不同——同步计算要么返回一个值，要么抛出异常，会立即计算出结果。异步计算可能需要等待程序外部的某些东西（读取文件、查询数据库、获取网页），而这需要花费时间。异步计算不会阻塞所有计算直到结果可用，而是立即返回一个 `Future`，该 `Future` 最终会以结果"完成"（complete）。

### 异步编程

要执行一次异步计算，你需要使用 `async` 函数，它总是会产生一个 future。在这样的异步函数内部，你可以使用 `await` 操作来延迟执行，直到另一个异步计算得到结果为止。在等待函数的执行被延迟期间，程序并不会被阻塞，可以继续做其他事情。

示例：

```dart
import "dart:io";
Future<bool> fileContains(String path, String needle) async {
   var haystack = await File(path).readAsString();
   return haystack.contains(needle);
}
```

这里，来自 `dart:io` 的 `File.readAsString` 方法是一个异步函数，返回 `Future<String>`。`fileContains` 函数在其函数体前标记了 `async`，这意味着可以在其内部使用 `await`，并且它必须返回一个 future。对 `File(path).readAsString()` 的调用会启动将文件内容读取为字符串的操作，并产生一个 `Future<String>`，该 future 最终会包含结果。随后 `await` 会等待该 future 以某个字符串完成（如果读取文件失败，则以错误完成）。在等待期间，程序可以做其他事情。当该 future 以某个字符串完成时，`fileContains` 函数会计算出一个布尔值并返回，这样就完成了它最初被调用时返回的那个原始 future。

如果某个 future 以*错误*完成，那么等待（await）该 future 将会（重新）抛出该错误。在这个示例中，我们可以加入错误检查：

```dart
import "dart:io";
Future<bool> fileContains(String path, String needle) async {
  try {
    var haystack = await File(path).readAsString();
    return haystack.contains(needle);
  } on FileSystemException catch (exception, stack) {
    _myLog.logError(exception, stack);
    return false;
  }
}
```

你可以使用普通的 `try`/`catch` 来捕获被等待的异步计算失败时产生的错误。

一般来说，编写异步代码时，你应该在某个 future 一产生时就立即等待它，而不是等到经过另一个异步延迟之后才去等待。这样可以确保你随时准备好接收该 future 可能产生的任何错误，这一点很重要，因为没有任何人在等待的异步错误属于*未捕获*错误，可能会导致正在运行的程序终止。

### 使用 `Future` API 编程

`Future` 类还提供了更直接、更底层的功能，用于访问它所完成的结果。`async` 和 `await` 语言特性正是构建在这套功能之上的，有时直接使用这套底层功能是有意义的。有些事情是仅靠逐个 `await` 单个 future 无法做到的。

使用 [Future]，你可以手动注册回调，以便在值或错误可用时处理它们。例如：

```dart
Future<int> future = getFuture();
future.then((value) => handleValue(value))
      .catchError((error) => handleError(error));
```

由于 [Future] 可以通过两种方式完成——要么以一个值完成（如果异步计算成功），要么以一个错误完成（如果计算失败）——你可以为其中一种或两种情况都安装回调。

在某些场景下，我们会说一个 future 是以*另一个 future*完成的。这是一种简短的说法，表示该 future 会在另一个 future 自身完成后，以相同的方式（相同的值或错误）完成。平台库中大多数用于完成 future 的函数（例如 [Completer.complete] 或 [Future.value]）也接受另一个 future 作为参数，并会自动处理将结果转发给被完成的 future。

注册回调所得到的结果本身也是一个 `Future`，它会以调用相应回调（传入原始 future 的结果）所得到的结果完成。如果被调用的回调抛出异常，则新的 future 会以该错误完成。例如：

```dart
Future<int> successor = future.then((int value) {
    // 当该 future 以某个值完成时调用。
    return 42;  // 后继 future 以值 42 完成。
  },
  onError: (e) {
    // 当该 future 以某个错误完成时调用。
    if (canHandle(e)) {
      return 499;  // 后继 future 以值 499 完成。
    } else {
      throw e;  // 后继 future 以错误 e 完成。
    }
  });
```

如果某个 future 在以错误完成时没有安装任何回调，它会将该错误转发给"未捕获错误处理程序"。这一行为确保不会有任何错误被静默丢弃。但这也意味着应该尽早安装错误处理程序，以便它们在 future 以错误完成的那一刻就已经就位。以下示例演示了这一潜在的漏洞：

```dart
var future = getFuture();
Timer(const Duration(milliseconds: 5), () {
  // 错误处理程序直到该 future 被接收 5 毫秒之后
  // 才被附加上去。如果该 future 在此之前失败，
  // 错误就会被转发给全局错误处理程序，尽管下面
  // 确实有代码原本打算用来处理该错误。
  future.then((value) { useValue(value); },
              onError: (e) { handleError(e); });
});
```

注册回调时，通常更易读的做法是分别注册这两个回调：先用只带一个参数（值处理程序）的 [then]，再用第二个 [catchError] 来处理错误。这两者都会把自己不处理的结果转发给各自的后继 future，两者结合起来就能同时处理值结果和错误结果。这样做还有一个额外的好处：[catchError] 同样会处理 [then] 的值回调中抛出的错误。使用串行的处理程序而不是并行的处理程序，通常能让代码更容易理解。这也使得异步代码与同步代码非常相似：

```dart
// 同步代码。
try {
  int value = foo();
  return bar(value);
} catch (e) {
  return 499;
}
```

等效的基于 future 的异步代码：

```dart
Future<int> asyncValue = Future(foo);  // foo() 的结果，以 future 形式表示。
asyncValue.then((int value) {
  return bar(value);
}).catchError((e) {
  return 499;
});
```

与同步代码类似，通过 [catchError] 注册的错误处理程序会处理 `foo` 或 `bar` 抛出的任何错误。如果该错误处理程序是作为 `then` 调用的 `onError` 参数注册的，它就不会捕获来自 `bar` 调用的错误。

一个 future 可以注册多组回调。每个后继 future 都是独立处理的，就好像它是唯一的后继 future 一样。各个后继 future 完成的先后顺序是不确定的。

一个 future 也可能永远不会完成。在这种情况下，不会调用任何回调。这种情况通常应尽量避免，除非有非常明确的文档说明。

## 构造函数

### new

```dart
Future(FutureOr<T> computation())
```

创建一个 future，其中包含使用 [Timer.run] 异步调用 [computation] 的结果。

如果执行 [computation] 时抛出异常，返回的 future 会以该错误完成。

如果返回值本身是一个 [Future]，则新创建的 future 会等到返回的那个 future 完成后，再以相同的结果完成。

如果返回的是一个非 future 值，则返回的 future 会以该值完成。

### delayed

```dart
Future.delayed(Duration duration, [FutureOr<T> Function()? computation])
```

创建一个在延迟之后才运行其计算的 future。

[computation] 将在指定的 [duration] 过去之后执行，此 future 会以该计算的结果完成。

如果 [computation] 返回一个 future，则此构造函数返回的 future 会以该 future 的值或错误完成，而这个结果可能要等到更晚才可用。

如果 duration 为 0 或更小，此 future 最早也要等到下一次事件循环迭代（在所有微任务都运行完之后）才会完成。（等待延迟的过程使用的是在当前 zone 中创建的 [Timer]。）

不能省略 computation，也不能传入 null。如果你只是想等待一段时间，请改用 [Future.pause]。在这一点尚未体现到方法签名之前，如果省略了 [computation]，那么 [T] 必须是可空的。此时该计算会被当作 `() => null` 处理，此 future 最终会以 `null` 值完成。

如果调用 [computation] 时抛出异常，新创建的 future 会以该错误完成。

另请参阅 [Completer]，它提供了另一种方式，用于在稍后某个不一定是已知固定时长之后创建并完成一个 future。

示例：

```dart
var now = DateTime.now();
var later = await Future.delayed(const Duration(seconds: 1), () {
  return DateTime.timestamp();
});
print(now.difference(later)); // 至少一秒。
```

### error

```dart
Future.error(Object error, [StackTrace? stackTrace])
```

创建一个以错误完成的 future。

新创建的 future 会在之后的某个微任务中以错误完成。这样可以留出足够的时间，让程序有机会为该 future 添加错误处理程序。如果在该 future 完成之前没有添加错误处理程序，该错误将被视为未处理。

使用 [Completer] 可以先创建一个 future，之后再完成它。

示例：

```dart
Future<int> getFuture() {
 return Future.error(Exception('Issue'));
}

final error = await getFuture(); // 抛出异常。
```

### microtask

```dart
Future.microtask(FutureOr<T> computation())
```

创建一个 future，其中包含使用 [scheduleMicrotask] 异步调用 [computation] 的结果。

如果执行 [computation] 时抛出异常，返回的 future 会以所抛出的错误完成。

如果调用 [computation] 返回一个 [Future]，则新创建的 future 会等到返回的那个 future 完成后，再以相同的结果完成。

如果调用 [computation] 返回一个非 future 值，则返回的 future 会以该值完成。

### sync

```dart
Future.sync(FutureOr<T> computation())
```

以 future 形式表示调用 [computation] 的结果。

主要用于处理返回 `FutureOr<T>` 的函数，或者在非 `async` 的异步函数中处理非异步函数，此时你希望把可能出现的任何错误都捕获到一个 future 中。

如果调用 [computation] 时抛出异常，返回的 future 会以该错误完成。

如果调用 [computation] 返回一个 `Future<T>`，则直接返回该 future。

如果调用 [computation] 返回一个非 `Future<T>` 的值，则会创建一个已以该值完成的 future。

示例：

```dart
Future<int> asyncAdd(
  FutureOr<int> Function() a,
  FutureOr<int> Function() b,
) =>
  (Future.sync(a), Future.sync(b)).wait.then((ab) => ab.$1 + ab.$2);
```

如果要创建一个值已知的 future，请改用 [Future.syncValue]，例如 `Future.syncValue(12)`。

### syncValue

```dart
Future.syncValue(T value)
```

创建一个以 [value] 完成的 future。

此 future 保证不会带有错误。

如果某个同步计算可能抛出异常，与其使用 `Future.syncValue(computation())` 并将其包裹在 `try`/`catch` 中，不如使用 [Future.sync]，它会将错误捕获到其返回的 future 中，写法是 `Future.sync(() => computation())`。

### value

```dart
Future.value([FutureOr<T>? value])
```

创建一个以 [value] 完成的 future。

如果 [value] 是一个 future，则新创建的 future 会等待 [value] 这个 future 完成，然后以相同的结果完成。由于 [value] future 可能以错误完成，所以尽管名字带有"value"（值），[Future.value] 创建出的 future 同样可能以错误完成。

如果 [value] 不是 [Future]，则新创建的 future 会以 [value] 这个值完成，等效于 `new Future<T>.sync(() => value)`。

如果省略 [value] 或传入 `null`，它会通过 `value as FutureOr<T>` 被转换为 `FutureOr<T>`。如果 `T` 不可为空，则必须提供一个非 `null` 的 [value]，否则构造过程会抛出异常。

使用 [Completer] 可以先创建一个 future，之后再完成它。

示例：

```dart
Future<int> getFuture() {
 return Future<int>.value(2021);
}

final result = await getFuture();
```

## 静态方法

### any

```dart
Future<T> any(Iterable<Future<T>> futures)
```

返回 [futures] 中最先完成的那个 future 的结果。

返回的 future 会以 [futures] 中最先报告完成的那个 future 的结果完成，无论该结果是值还是错误。其余所有 future 的结果都会被丢弃。

如果 [futures] 为空，或者其中没有任何一个 future 完成，则返回的 future 永远不会完成。

示例：

```dart
void main() async {
  final result =
      await Future.any([slowInt(), delayedString(), fastInt()]);
  // fastInt 的 future 最先完成，其他的都被忽略。
  print(result); // 3
}
Future<int> slowInt() async {
  await Future.delayed(const Duration(seconds: 2));
  return 2;
}

Future<String> delayedString() async {
  await Future.delayed(const Duration(seconds: 2));
  throw TimeoutException('Time has passed');
}

Future<int> fastInt() async {
  await Future.delayed(const Duration(seconds: 1));
  return 3;
}
```

### doWhile

```dart
Future<void> doWhile(FutureOr<bool> action())
```

反复执行某个操作，直到它返回 `false` 为止。

该操作 [action] 既可以是同步的，也可以是异步的。

只要该操作返回 [bool] 值 `true`，或者返回一个以值 `true` 完成的 `Future<bool>`，该操作就会被反复调用。

如果对 [action] 的某次调用返回 `false`，或者返回一个以 `false` 完成的 [Future]，迭代就会结束，[doWhile] 返回的 future 会以 `null` 值完成。

如果对 [action] 的某次调用抛出异常，或者 [action] 返回的 future 以错误完成，迭代就会结束，[doWhile] 返回的 future 会以相同的错误完成。

对 [action] 的调用可能在任意时刻发生，包括在调用 `doWhile` 之后立即发生。唯一的限制是：只有在上一次调用返回之后（如果它返回的是 `Future<bool>`，则要等到该 future 完成之后），才会发起新一次对 [action] 的调用。

示例：

```dart
void main() async {
  var value = 0;
  await Future.doWhile(() async {
    value++;
    await Future.delayed(const Duration(seconds: 1));
    if (value == 3) {
      print('Finished with $value');
      return false;
    }
    return true;
  });
}
// 输出：'Finished with 3'
```

### forEach

```dart
Future<void> forEach(
  Iterable<T> elements,
  FutureOr action(T element),
)
```

依次对可迭代对象中的每个元素执行某个操作。

该操作 [action] 既可以是同步的，也可以是异步的。

按顺序对 [elements] 中的每个元素调用 [action]。如果调用 [action] 返回一个 `Future<T>`，则迭代会等待该 future 完成后，再继续处理下一个元素。

返回一个 [Future]，当所有元素都处理完毕后，以 `null` 完成。

非 [Future] 的返回值，以及所返回 [Future] 的完成值，都会被丢弃。

[action] 抛出的任何错误（无论是同步还是异步）都会终止迭代，并在返回的 [Future] 中报告。

### pause

```dart
Future<void> pause([Duration duration = Duration.zero])
```

创建一个 [Future]，在 [duration] 过去之后不带任何结果地完成。

类似于 [Future.delayed]，但不执行任何操作，也不会以错误完成。

### wait

```dart
Future<List<T>> wait(
  Iterable<Future<T>> futures, {
  bool eagerError = false,
  void cleanUp(T successValue)?,
})
```

等待多个 future 完成，并收集它们的结果。

返回一个 future，当所有提供的 future 都完成后（无论是以各自的结果完成，还是因为其中任意一个提供的 future 失败而以错误完成），该 future 就会完成。

返回的 future 的值会是一个列表，包含所有 future 产生的值，顺序与遍历 [futures] 时得到的顺序一致。

如果有任意一个 future 以错误完成，则返回的 future 会以该错误完成。如果之后还有其他 future 也以错误完成，那些错误会被丢弃。

如果 `eagerError` 为 true，则一旦其中某个 future 出现第一个错误，返回的 future 就会立即以错误完成。否则，必须等到所有 future 都完成后，返回的 future 才会完成（结果仍然是第一个错误；其余的错误会被静默丢弃）。

在出现错误的情况下，会对所有成功完成的 future 中每个非 `null` 的结果调用 [cleanUp]（如果提供了该参数）。这样便可以对那些原本会丢失的资源进行 `cleanUp`（清理），因为返回的 future 并不会提供访问这些值的途径。如果没有发生错误，则不会用到 [cleanUp] 函数。

对 [cleanUp] 的调用不应抛出异常。如果确实抛出了异常，该错误将成为一个未捕获的异步错误。

示例：

```dart
void main() async {
  var value = await Future.wait([delayedNumber(), delayedString()]);
  print(value); // [2, result]
}

Future<int> delayedNumber() async {
  await Future.delayed(const Duration(seconds: 2));
  return 2;
}

Future<String> delayedString() async {
  await Future.delayed(const Duration(seconds: 2));
  return 'result';
}
```

## 实例方法

### asStream

```dart
Stream<T> asStream()
```

创建一个 [Stream]，其中包含此 future 的结果。

此流会产生一个数据事件或错误事件，其中包含此 future 的完成结果，然后以一个 done 事件关闭。

如果此 future 永远不完成，此流将不会产生任何事件。

### catchError

```dart
Future<T> catchError(Function onError, {bool test(Object error)?})
```

处理此 [Future] 发出的错误。

这是"catch"代码块的异步等价形式。

返回一个新的 [Future]，它会以此 future 的结果、或调用 `onError` 回调的结果完成。

如果此 future 以某个值完成，则返回的 future 会以相同的值完成。

如果此 future 以错误完成，则会先用该错误值调用 [test]。

如果 `test` 返回 false，则该异常不会被此次 `catchError` 处理，返回的 future 会以与此 future 相同的错误和堆栈跟踪完成。

如果 `test` 返回 `true`，则会用该错误（以及可能的堆栈跟踪）调用 [onError]，返回的 future 会以此次调用的结果完成，其处理方式与 [then] 的 `onError` 完全相同。

如果省略了 `test`，则默认使用一个始终返回 true 的函数。`test` 函数不应抛出异常，但如果确实抛出了，会被当作 `onError` 函数抛出异常一样处理。

请注意，future 不会将错误的报告推迟到添加监听者之后才进行。如果第一次调用 `catchError`（或 `then`）发生在此 future 已经以错误完成之后，那么该错误就会被报告为未处理错误。详见 [Future] 的说明。

示例：

```dart
Future.delayed(
  const Duration(seconds: 1),
  () => throw 401,
).then((value) {
  throw 'Unreachable';
}).catchError((err) {
  print('Error: $err'); // 输出 401。
}, test: (error) {
  return error is int && error >= 400;
});
```

### then

```dart
Future<R> then(FutureOr<R> onValue(T value), {Function? onError})
```

注册在此 future 完成时要调用的回调。

当此 future 以某个值完成时，会用该值调用 [onValue] 回调。如果此 future 已经完成，该回调不会立即被调用，而是会安排在之后的某个微任务中执行。

如果提供了 [onError]，并且此 future 以错误完成，则会用该错误及其堆栈跟踪调用 `onError` 回调。`onError` 回调必须接受一个参数，或者接受两个参数（其中第二个是 [StackTrace]）。如果 `onError` 接受两个参数，调用时会同时传入错误和堆栈跟踪；否则只传入错误对象。`onError` 回调必须返回一个值或 future，用于完成返回的 future，因此其返回值必须是可以赋值给 `FutureOr<R>` 的内容。

返回一个新的 [Future]，它会以调用 `onValue`（如果此 future 以某个值完成）或调用 `onError`（如果此 future 以错误完成）所得到的结果完成。

如果被调用的回调抛出异常，则返回的 future 会以所抛出的错误及其堆栈跟踪完成。对于 `onError` 而言，如果抛出的异常与传给 `onError` 的错误参数是同一个对象（`identical`），且是*同步*抛出的，则该抛出会被视为一次"重新抛出"（rethrow），此时会使用原始的堆栈跟踪。要在异步回调中以相同的堆栈跟踪重新抛出，请使用 [Error.throwWithStackTrace]。

如果该回调返回一个 [Future]，则 `then` 返回的 future 会以该回调所返回 future 的相同结果完成。

如果没有提供 [onError]，并且此 future 以错误完成，则该错误会被直接转发给返回的 future。

在大多数情况下，单独使用 [catchError]（可能配合 `test` 参数）比在一次 [then] 调用中同时处理值和错误更易读。

请注意，future 不会将错误的报告推迟到添加监听者之后才进行。如果第一次调用 `then` 或 `catchError` 发生在此 future 已经以错误完成之后，那么该错误就会被报告为未处理错误。详见 [Future] 的说明。

### timeout

```dart
Future<T> timeout(Duration timeLimit, {FutureOr<T> onTimeout()?})
```

在经过 [timeLimit] 之后，停止等待此 future。

创建一个新的*超时 future*，如果*源 future*（即此 future）能及时完成，则该超时 future 会以与源 future 相同的结果完成。

如果源 future 在经过 [timeLimit] 之前没有完成，则会执行 [onTimeout] 操作，其结果（无论是返回值还是抛出异常）都会被用作该超时 future 的结果。[onTimeout] 函数必须返回一个 [T] 或 `Future<T>`。如果 [onTimeout] 返回一个 future（即*替代结果 future*），那么即便源 future 在该替代结果 future 之前完成，该超时 future 最终也会以这个替代结果 future 的结果完成。这里唯一重要的是：源 future 没有及时完成。

如果省略了 `onTimeout`，超时发生时会使返回的 future 以 [TimeoutException] 完成。

无论哪种情况，源 future 之后仍然可以正常完成。只是除非它在时限内完成，否则其结果不会被用作超时 future 的结果。即使源 future 最终以错误完成，只要这个错误是在 [timeLimit] 过去之后才发生的，该错误也会像正常的值结果一样被忽略。

示例：

```dart
void main() async {
  var result =
      await waitTask("completed").timeout(const Duration(seconds: 10));
  print(result); // 5 秒后打印 "completed"。

  result = await waitTask("completed")
      .timeout(const Duration(seconds: 1), onTimeout: () => "timeout");
  print(result); // 1 秒后打印 "timeout"。

  result = await waitTask("first").timeout(const Duration(seconds: 2),
      onTimeout: () => waitTask("second"));
  print(result); // 7 秒后打印 "second"。

  try {
    await waitTask("completed").timeout(const Duration(seconds: 2));
  } on TimeoutException {
    print("throws"); // 2 秒后打印 "throws"。
  }

  var printFuture = waitPrint();
  await printFuture.timeout(const Duration(seconds: 2), onTimeout: () {
    print("timeout"); // 2 秒后打印 "timeout"。
  });
  await printFuture; // 再过 3 秒后打印 "printed"。

  try {
    await waitThrow("error").timeout(const Duration(seconds: 2));
  } on TimeoutException {
    print("throws"); // 2 秒后打印 "throws"。
  }
  // StateError 会被忽略。
}

/// 五秒后返回 [string]。
Future<String> waitTask(String string) async {
  await Future.delayed(const Duration(seconds: 5));
  return string;
}

/// 五秒后打印 "printed"。
Future<void> waitPrint() async {
  await Future.delayed(const Duration(seconds: 5));
  print("printed");
}
/// 五秒后抛出带有 [message] 的 [StateError]。
Future<void> waitThrow(String message) async {
  await Future.delayed(const Duration(seconds: 5));
  throw Exception(message);
}
```

### whenComplete

```dart
Future<T> whenComplete(FutureOr<void> action())
```

注册一个函数，在此 future 完成时调用。

当此 future 完成时——无论是以值完成还是以错误完成——都会调用 [action] 函数。

这是"finally"代码块的异步等价形式。

此调用返回的 future（记作 `f`）会以与此 future 相同的方式完成，除非在调用 [action] 的过程中，或者在 [action] 调用所返回的 [Future] 中发生了错误。如果对 [action] 的调用没有返回 future，其返回值会被忽略。

如果对 [action] 的调用抛出异常，则 `f` 会以所抛出的错误完成。

如果对 [action] 的调用返回一个 [Future]（记作 `f2`），则 `f` 的完成会被延迟，直到 `f2` 完成为止。如果 `f2` 以错误完成，那么这个错误也会成为 `f` 的结果。`f2` 的值始终会被忽略。

此方法等价于：

```dart
Future<T> whenComplete(action()) {
  return this.then((v) {
    var f2 = action();
    if (f2 is Future) return f2.then((_) => v);
    return v;
  }, onError: (e) {
    var f2 = action();
    if (f2 is Future) return f2.then((_) { throw e; });
    throw e;
  });
}
```

示例：

```dart
void main() async {
  var value =
      await waitTask().whenComplete(() => print('do something here'));
  // waitTask() 完成后打印 "do something here"。
  print(value); // 打印 "done"
}

Future<String> waitTask() {
  Future.delayed(const Duration(seconds: 5));
  return Future.value('done');
}
// 输出：waitTask 完成后 'do some work here'。
```
