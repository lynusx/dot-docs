---
title: DynamicLibraryExtension
slug: DynamicLibraryExtension-extension
---

不得以动态方式调用的方法。

## 实例方法

### lookupFunction

```dart
F lookupFunction(String symbolName, {bool isLeaf = false})
```

查找一个原生函数，并将其作为 Dart 函数返回。

[T] 是 C 函数签名，[F] 是 Dart 函数签名。

例如：

```c
int32_t add(int32_t a, int32_t b) {
  return a + b;
}
```

```dart
DynamicLibrary dylib = DynamicLibrary.executable();
final add = dylib.lookupFunction<Int32 Function(Int32, Int32), int Function(int, int)>(
        'add');
```

[isLeaf] 指定该函数是否为叶函数（leaf function）。叶函数是体积小、运行时间短、非阻塞的函数，不允许回调 Dart 或使用任何 Dart VM API。调用叶函数时会绕过标准 Dart 到原生调用流程中较重的部分，从而降低调用开销，使叶调用比非叶调用更快。但这也意味着，执行叶函数的线程无法与 Dart 运行时协作。一个运行时间较长或存在阻塞的叶函数，会推迟任何需要在某个 isolate group 内所有线程间同步的操作，直到该叶函数返回为止。例如，如果一个 group 中的某个 isolate 正在尝试执行 GC，而另一个 isolate 正阻塞在某次叶调用中，那么第一个 isolate 就必须暂停，等待这次叶调用返回。
