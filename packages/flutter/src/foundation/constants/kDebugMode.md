---
title: kDebugMode
slug: kDebugMode-variable
---

一个常量，如果应用是以调试（debug）模式编译的，则为 true。

更准确地说，如果应用编译时没有使用 '-Ddart.vm.product=true' 和 '-Ddart.vm.profile=true'，此常量就为 true。

由于这是一个 const 值，可以用它向编译器表明某段代码不会在调试模式下执行，从而可以被移除。

另一种做法是使用断言（assert），例如：

```dart
assert(() {
  // ...仅调试模式下运行的代码...
  return true;
}());
```

另请参阅：

- [kReleaseMode]，在发布（release）构建中为 true。
- [kProfileMode]，在性能分析（profile）构建中为 true。
