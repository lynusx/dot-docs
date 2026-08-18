---
title: ParallelWaitError
slug: ParallelWaitError-class
---

Error thrown when waiting for multiple futures, when some have errors.

The [V] and [E] types will have the same basic shape as the original collection of futures that was waited on.

For example, if the original awaited futures were a record `(Future<T1>, ..., Future<Tn>)`, the type `V` will be `(T1?, ..., Tn?)` which allows keeping the values of futures that completed with a value, and `E` will be `(AsyncError?, ..., AsyncError?)`, also with _n_ fields, which can contain the errors for the futures which completed with an error.

Waiting for a list or iterable of futures should provide a list of nullable values and errors of the same length.

## 构造函数

### new

```dart
ParallelWaitError(
  V values,
  E errors, {
  int? _errorCount,
  AsyncError? _defaultError,
})
```

Creates error with the provided [values] and [errors].

If [_defaultError] is provided, its [AsyncError.error] is used in the [toString] of this parallel error, and its [AsyncError.stackTrace] is returned by [stackTrace].

If [_errorCount] is provided, and it's greater than one, the number is reported in the [toString].

## 实例属性

### errors

Errors of failing futures.

Has the same shape as the original collection of futures, with errors, typically [AsyncError], for each failing future and `null` values for each successful future.

### values

Values of successful futures.

Has the same shape as the original collection of futures, with values for each successful future and `null` values for each failing future.
