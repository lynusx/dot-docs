---
title: AsyncSnapshot
slug: AsyncSnapshot-class
---

与某次异步计算最近一次交互的不可变表示。

另请参阅：

- [StreamBuilder]，根据与 [Stream] 交互得到的快照进行自身构建。
- [FutureBuilder]，根据与 [Future] 交互得到的快照进行自身构建。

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

创建一个具有指定 [connectionState] 的 [AsyncSnapshot]，并可选地附带 [data] 或 [error]（以及可选的 [stackTrace]），但不能同时提供 data 和 error。

### nothing

```dart
const AsyncSnapshot.nothing()
```

创建一个处于 [ConnectionState.none] 状态、data 和 error 均为 null 的 [AsyncSnapshot]。

### waiting

```dart
const AsyncSnapshot.waiting()
```

创建一个处于 [ConnectionState.waiting] 状态、data 和 error 均为 null 的 [AsyncSnapshot]。

### withData

```dart
const AsyncSnapshot.withData(ConnectionState state, T data)
```

创建一个处于指定 [state]、具有指定 [data] 的 [AsyncSnapshot]。

### withError

```dart
const AsyncSnapshot.withError(
  ConnectionState state,
  Object error, [
  StackTrace stackTrace = StackTrace.empty,
])
```

创建一个处于指定 [state]、具有指定 [error] 和 [stackTrace] 的 [AsyncSnapshot]。

如果未显式指定 [stackTrace]，则会改用 [StackTrace.empty]。

## 实例属性

### connectionState

与该异步计算连接的当前状态。

### data

该异步计算收到的最新数据。

如果该值非 null，[hasData] 将为 true。

如果 [error] 不为 null，该值将为 null。参见 [hasError]。

如果该异步计算从未返回过值，则该值可能被设为相关组件指定的初始数据值。参见 [FutureBuilder.initialData] 和 [StreamBuilder.initialData]。

### error

该异步计算收到的最新错误对象。

如果该值非 null，[hasError] 将为 true。

如果 [data] 不为 null，该值将为 null。

### hasData

无 setter
返回该快照是否包含非 null 的 [data] 值。

即便异步计算已成功完成，该值也可能为 false——如果计算没有返回非 null 的值。例如，[Future<void>] 即使成功完成，其结果值也是 null。

### hasError

无 setter
返回该快照是否包含非 null 的 [error] 值。

如果该异步计算的最近一次结果是失败，该值恒为 true。

### requireData

无 setter
返回收到的最新数据，如果没有数据则抛出异常。

若 [hasError]，则抛出 [error]；若既不满足 [hasData] 也不满足 [hasError]，则抛出 [StateError]。

### stackTrace

该异步计算收到的最新堆栈跟踪对象。

当且仅当 [error] 不为 null 时该值才不为 null。因此，当 [hasError] 为 true 时，[stackTrace] 也不为 null。

不过，即便不为 null，[stackTrace] 也可能为空。当存在错误但未提供堆栈跟踪时，堆栈跟踪即为空。

## 实例方法

### inState

```dart
AsyncSnapshot<T> inState(ConnectionState state)
```

返回一个与该快照相似、但处于指定 [state] 的快照。

即使新状态为 [ConnectionState.none]，[data]、[error] 和 [stackTrace] 字段也会原样保留、不被修改。
