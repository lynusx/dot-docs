---
title: FutureOr
slug: FutureOr-class
---

一种表示值可能是 `Future<T>` 或 `T` 的类型。

此类声明是内部"future-or-value"泛型类型的公开替身，该内部类型本身并非类类型。对此类的引用都会被解析为该内部类型。

任何类扩展（extend）、混入（mix in）或实现（implement）`FutureOr` 都会导致编译期错误。

### 示例

```dart
// `Future<T>.then` 函数接受一个回调 [f]，该回调返回
// `S` 或 `Future<S>`。
Future<S> then<S>(FutureOr<S> f(T x), ...);

// `Completer<T>.complete` 接受 `T` 或 `Future<T>`。
void complete(FutureOr<T> value);
```

### 进阶说明

`FutureOr<int>` 实际上是类型 `int` 与 `Future<int>` 的"类型联合"（type union）。这种类型联合的定义方式使得 `FutureOr<Object>` 既是 `Object` 的超类型也是其子类型（是子类型，因为 `Object` 是该联合类型之一；是超类型，因为 `Object` 是该联合中两个类型的超类型）。综合来看，这意味着 `FutureOr<Object>` 等价于 `Object`。

由此可推出，`FutureOr<Object>` 等价于 `FutureOr<FutureOr<Object>>`，`FutureOr<Future<Object>>` 等价于 `Future<Object>`。
