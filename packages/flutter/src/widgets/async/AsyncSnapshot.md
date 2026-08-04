---
title: AsyncSnapshot
slug: AsyncSnapshot-class
---

Immutable representation of the most recent interaction with an asynchronous computation.

See also:

- [StreamBuilder], which builds itself based on a snapshot from interacting with a [Stream].
- [FutureBuilder], which builds itself based on a snapshot from interacting with a [Future].

## 构造函数

### _

```dart
const AsyncSnapshot._(
  ConnectionState connectionState,
  T? data,
  Object? error,
  StackTrace? stackTrace,
)
```

Creates an [AsyncSnapshot] with the specified [connectionState], and optionally either [data] or [error] with an optional [stackTrace] (but not both data and error).

### nothing

```dart
const AsyncSnapshot.nothing()
```

Creates an [AsyncSnapshot] in [ConnectionState.none] with null data and error.

### waiting

```dart
const AsyncSnapshot.waiting()
```

Creates an [AsyncSnapshot] in [ConnectionState.waiting] with null data and error.

### withData

```dart
const AsyncSnapshot.withData(ConnectionState state, T data)
```

Creates an [AsyncSnapshot] in the specified [state] and with the specified [data].

### withError

```dart
const AsyncSnapshot.withError(
  ConnectionState state,
  Object error, [
  StackTrace stackTrace = StackTrace.empty,
])
```

Creates an [AsyncSnapshot] in the specified [state] with the specified [error] and a [stackTrace].

If no [stackTrace] is explicitly specified, [StackTrace.empty] will be used instead.

## 实例属性

### connectionState
Current state of connection to the asynchronous computation.

### data
The latest data received by the asynchronous computation.

If this is non-null, [hasData] will be true.

If [error] is not null, this will be null. See [hasError].

If the asynchronous computation has never returned a value, this may be set to an initial data value specified by the relevant widget. See [FutureBuilder.initialData] and [StreamBuilder.initialData].

### error
The latest error object received by the asynchronous computation.

If this is non-null, [hasError] will be true.

If [data] is not null, this will be null.

### hasData
no setter
Returns whether this snapshot contains a non-null [data] value.

This can be false even when the asynchronous computation has completed successfully, if the computation did not return a non-null value. For example, a [Future<void>] will complete with the null value even if it completes successfully.

### hasError
no setter
Returns whether this snapshot contains a non-null [error] value.

This is always true if the asynchronous computation's last result was failure.

### requireData
no setter
Returns latest data received, failing if there is no data.

Throws [error], if [hasError]. Throws [StateError], if neither [hasData] nor [hasError].

### stackTrace
The latest stack trace object received by the asynchronous computation.

This will not be null iff [error] is not null. Consequently, [stackTrace] will be non-null when [hasError] is true.

However, even when not null, [stackTrace] might be empty. The stack trace is empty when there is an error but no stack trace has been provided.

## 实例方法

### inState

```dart
AsyncSnapshot<T> inState(ConnectionState state)
```

Returns a snapshot like this one, but in the specified [state].

The [data], [error], and [stackTrace] fields persist unmodified, even if the new state is [ConnectionState.none].

