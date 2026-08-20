---
title: ParallelWaitError
slug: ParallelWaitError-class
---

在等待多个 Future 时，如果其中一部分出错，则抛出此错误。

[V] 和 [E] 类型与最初被等待的 Future 集合具有相同的基本形状。

例如，如果最初被等待的 Future 是一个记录 `(Future<T1>, ..., Future<Tn>)`，那么类型 `V` 将是 `(T1?, ..., Tn?)`，用于保留以某个值完成的 Future 的值；类型 `E` 将是 `(AsyncError?, ..., AsyncError?)`，同样有 _n_ 个字段，用于保存以错误完成的 Future 的错误。

等待一个列表或可迭代对象形式的 Future 集合时，应提供长度相同的可空值列表和错误列表。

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

使用提供的 [values] 和 [errors] 创建错误。

如果提供了 [_defaultError]，则其 [AsyncError.error] 会用于此并行错误的 [toString]，其 [AsyncError.stackTrace] 会由 [stackTrace] 返回。

如果提供了 [_errorCount] 且其值大于 1，则该数字会体现在 [toString] 中。

## 实例属性

### errors

失败 Future 的错误。

其形状与原始 Future 集合相同：每个失败的 Future 对应一个错误（通常为 [AsyncError]），每个成功的 Future 对应 `null` 值。

### values

成功 Future 的值。

其形状与原始 Future 集合相同：每个成功的 Future 对应一个值，每个失败的 Future 对应 `null` 值。
