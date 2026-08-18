---
title: FutureExtensions
slug: FutureExtensions-extension
---

Convenience methods on futures.

Adds functionality to futures which makes it easier to write well-typed asynchronous code.

## 实例方法

### ignore

```dart
void ignore()
```

Completely ignores this future and its result.

Not all futures are important, not even if they contain errors, for example if a request was made, but the response is no longer needed. Simply ignoring a future can result in uncaught asynchronous errors. This method instead handles (and ignores) any values or errors coming from this future, making it safe to otherwise ignore the future.

Use `ignore` to signal that the result of the future is no longer important to the program, not even if it's an error. If you merely want to silence the ["unawaited futures" lint](https://dart.dev/lints/unawaited_futures), use the [unawaited] function instead. That will ensure that an unexpected error is still reported.

### onError

```dart
Future<T> onError(
  FutureOr<T> handleError(E error, StackTrace stackTrace), {
  bool test(E error)?,
})
```

Handles errors on this future.

Catches errors of type [E] that this future complete with. If [test] is supplied, only catches errors of type [E] where [test] returns `true`. If [E] is [Object], then all errors are potentially caught, depending only on a supplied [test].

If the error is caught, the returned future completes with the result of calling [handleError] with the error and stack trace. This result must be a value of the same type that this future could otherwise complete with. For example, if this future cannot complete with `null`, then [handleError] also cannot return `null`. Example:

```dart
Future<T> retryOperation<T>(Future<T> operation(), T onFailure()) =>
    operation().onError<RetryException>((e, s) {
      if (e.canRetry) {
        return retryOperation(operation, onFailure);
      }
      return onFailure();
    });
```

If [handleError] throws, the returned future completes with the thrown error and stack trace, except that if it throws the _same_ error object again, then it is considered a "rethrow" and the original stack trace is retained. This can be used as an alternative to skipping the error in [test]. Example:

```dart
// Unwraps an exceptions cause, if it has one.
someFuture.onError<SomeException>((e, _) {
  throw e.cause ?? e;
});
// vs.
someFuture.onError<SomeException>((e, _) {
  throw e.cause!;
}, test: (e) => e.cause != null);
```

If the error is not caught, the returned future completes with the same result, value or error, as this future.

This method is effectively a more precisely typed version of [Future.catchError]. It makes it easy to catch specific error types, and requires a correctly typed error handler function, rather than just [Function]. Because of this, the error handlers must accept the stack trace argument.
