---
title: kReleaseMode
slug: kReleaseMode-variable
---

一个常量，若应用以 release 模式编译，则该值为 true。

更确切地说，若应用在 Dart 中编译时带有 `-Ddart.vm.product=true` 标志，则此常量为 true。

由于这是一个 const 值，可用它向编译器表明某段代码不会在 release 模式下执行，从而可以被移除。

一般来说，更适合用 [kDebugMode] 或 `assert` 来控制代码执行，因为使用 [kReleaseMode] 会导致 release 构建和 profile 构建之间产生差异，从而使性能测试的代表性变差。

另请参阅：

- [kDebugMode]，在调试构建中为 true。
- [kProfileMode]，在 profile 构建中为 true。
