---
title: NativeFunctionPointer
slug: NativeFunctionPointer-extension
---

针对类型参数为 [NativeFunction] 的 [Pointer] 特化的扩展。

## 实例方法

### asFunction

```dart
DF asFunction({bool isLeaf = false})
```

转换为 Dart 函数，自动封送（marshal）参数和返回值。

[isLeaf] 指定该函数是否为叶子函数（leaf function）。叶子函数是体量小、运行时间短、非阻塞的函数，不允许回调进 Dart 或使用任何 Dart VM API。调用叶子函数时会绕过标准 Dart 到原生调用流程中较重的部分，从而降低调用开销，使叶子调用比非叶子调用更快。但这也意味着执行叶子函数的线程无法与 Dart 运行时协作。一个运行时间长或阻塞的叶子函数，会延迟所有需要在某个 Isolate 组内全部线程间同步的操作，直到该叶子函数返回为止。例如，如果一个组内的某个 Isolate 正在尝试执行 GC，而另一个 Isolate 阻塞在某个叶子调用中，则前者必须暂停并等待，直到该叶子调用返回。
