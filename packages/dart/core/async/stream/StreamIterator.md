---
title: StreamIterator
slug: StreamIterator-class
---

一个类似 [Iterator] 的接口，用于访问 [Stream] 的值。

它包装了一个 [Stream] 及该流上的一个订阅。它监听该流，并在下一个值可用时，完成 [moveNext] 返回的 future。

在两次 [moveNext] 调用之间，流可能会被暂停。

[current] 的值只能在 [moveNext] 返回的 future 以 `true` 完成之后使用，且只能使用到下一次调用 [moveNext] 之前。

## 构造函数

### new

```dart
StreamIterator(Stream<T> stream)
```

在 [stream] 上创建一个 [StreamIterator]。

## 实例属性

### current

no setter
该流的当前值。

当一次 [moveNext] 调用以 `true` 完成时，[current] 字段保存该流最近一次的事件，并一直保持该值，直到下一次调用 [moveNext]。此值只能在 [moveNext] 调用以 `true` 完成之后读取，且只能读取到下一次调用 [moveNext] 之前。

如果 StreamIterator 尚未移动到第一个元素（即 [moveNext] 还未被调用并完成），或者 StreamIterator 已经移过最后一个元素（即 [moveNext] 已返回 `false`），此时 [current] 的取值是未指定的。在这种情况下，[StreamIterator] 既可能抛出异常，也可能返回一个由具体迭代器指定的默认值。

## 实例方法

### cancel

```dart
Future cancel()
```

提前取消该流迭代器（及其底层的流订阅）。

如果 [moveNext] 返回的 future 以 `false` 或错误完成，流迭代器会自动取消。

如果你需要在流迭代器自动关闭之前停止监听值，必须调用 [cancel] 以确保该流被正确关闭。

如果在迭代器被取消时 [moveNext] 已被调用，其返回的 future 会以 `false` 完成，此后所有对 [moveNext] 的调用也都会如此。

返回一个 future，它会在取消操作完成时完成。如果取消操作是同步发生的，该 future 也可能是一个已经完成的 future。

### moveNext

```dart
Future<bool> moveNext()
```

等待流的下一个值变为可用。

返回一个 future，它最终会以 `true` 或 `false` 完成。以 `true` 完成表示又接收到了一个事件，可通过 [current] 读取；以 `false` 完成表示流迭代已经结束，之后不会再有任何事件可用。如果流产生了错误，该 future 也可能以错误完成，此时迭代同样会结束。

在前一次调用返回的 future 完成之前，不得再次调用此函数。
