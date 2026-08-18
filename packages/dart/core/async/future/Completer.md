---
title: Completer
slug: Completer-class
---

A way to produce Future objects and to complete them later with a value or error.

Most of the time, the simplest way to create a future is to just use one of the [Future] constructors to capture the result of a single asynchronous computation:

```dart
Future(() { doSomething(); return result; });
```

or, if the future represents the result of a sequence of asynchronous computations, they can be chained using [Future.then] or similar functions on [Future]:

```dart
Future doStuff(){
  return someAsyncOperation().then((result) {
    return someOtherAsyncOperation(result);
  });
}
```

If you do need to create a Future from scratch — for example, when you're converting a callback-based API into a Future-based one — you can use a Completer as follows:

```dart
class AsyncOperation {
  final Completer _completer = new Completer();

  Future<T> doOperation() {
    _startOperation();
    return _completer.future; // Send future object back to client.
  }

  // Something calls this when the value is ready.
  void _finishOperation(T result) {
    _completer.complete(result);
  }

  // If something goes wrong, call this.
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

Creates a new completer.

The general workflow for creating a new future is to 1) create a new completer, 2) hand out its future, and, at a later point, 3) invoke either [complete] or [completeError].

The completer completes the future asynchronously. That means that callbacks registered on the future are not called immediately when [complete] or [completeError] is called. Instead the callbacks are delayed until a later microtask.

Example:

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

Completes the future synchronously.

This constructor should be avoided unless the completion of the future is known to be the final result of another asynchronous operation. If in doubt use the default [Completer] constructor.

Using an normal, asynchronous, completer will never give the wrong behavior, but using a synchronous completer incorrectly can cause otherwise correct programs to break.

A synchronous completer is only intended for optimizing event propagation when one asynchronous event immediately triggers another. It should not be used unless the calls to [complete] and [completeError] are guaranteed to occur in places where it won't break `Future` invariants.

Completing synchronously means that the completer's future will be completed immediately when calling the [complete] or [completeError] method on a synchronous completer, which also calls any callbacks registered on that future.

Completing synchronously must not break the rule that when you add a callback on a future, that callback must not be called until the code that added the callback has completed. For that reason, a synchronous completion must only occur at the very end (in "tail position") of another synchronous event, because at that point, completing the future immediately is be equivalent to returning to the event loop and completing the future in the next microtask.

Example:

```dart
var completer = Completer.sync();
// The completion is the result of the asynchronous onDone event.
// No other operation is performed after the completion. It is safe
// to use the Completer.sync constructor.
stream.listen(print, onDone: () { completer.complete("done"); });
```

Bad example. Do not use this code. Only for illustrative purposes:

```dart
var completer = Completer.sync();
completer.future.then((_) { bar(); });
// The completion is the result of the asynchronous onDone event.
// However, there is still code executed after the completion. This
// operation is *not* safe.
stream.listen(print, onDone: () {
  completer.complete("done");
  foo();  // In this case, foo() runs after bar().
});
```

## 实例属性

### future

no setter
The future that is completed by this completer.

The future that is completed when [complete] or [completeError] is called.

### isCompleted

no setter
Whether the [future] has been completed.

Reflects whether [complete] or [completeError] has been called. A `true` value doesn't necessarily mean that listeners of this future have been invoked yet, either because the completer usually waits until a later microtask to propagate the result, or because [complete] was called with a future that hasn't completed yet.

When this value is `true`, [complete] and [completeError] must not be called again.

## 实例方法

### complete

```dart
void complete([FutureOr<T>? value])
```

Completes [future] with the supplied values.

The value must be either a value of type [T] or a future of type `Future<T>`. If the value is omitted or `null`, and `T` is not nullable, the call to `complete` throws.

If the value is itself a future, the completer will wait for that future to complete, and complete with the same result, whether it is a success or an error.

Calling [complete] or [completeError] must be done at most once.

All listeners on the future are informed about the value.

### completeError

```dart
void completeError(Object error, [StackTrace? stackTrace])
```

Complete [future] with an error.

Calling [complete] or [completeError] must be done at most once.

Completing a future with an error indicates that an exception was thrown while trying to produce a value.

If [error] is a [Future], the future itself is used as the error value. If you want to complete with the result of the future, you can use:

```dart
thisCompleter.complete(theFuture)
```

or if you only want to handle an error from the future:

```dart
theFuture.catchError(thisCompleter.completeError);
```

The [future] must have an error handler installed before the call to [completeError]) or [error] will be considered an uncaught error.

```dart
void doStuff() {
  // Outputs a message like:
  // Uncaught Error: Assertion failed: "future not consumed"
  Completer().completeError(AssertionError('future not consumed'));
}
```

You can install an error handler through [Future.catchError], [Future.then] or the `await` operation.

```dart
void doStuff() {
  final c = Completer();
  c.future.catchError((e) {
    // Handle the error.
  });
  c.completeError(AssertionError('future not consumed'));
}
```

See the [Zones article](https://dart.dev/articles/archive/zones#handling-uncaught-errors) for details on uncaught errors.
