---
title: kProfileMode
slug: kProfileMode-variable
---

一个常量，若应用以 profile 模式编译，则该值为 true。

更确切地说，若应用在 Dart 中编译时带有 `-Ddart.vm.profile=true` 标志，则此常量为 true。

由于这是一个 const 值，可用它向编译器表明某段代码不会在 profile 模式下执行，从而可以被移除。

另请参阅：

- [kDebugMode]，在调试构建中为 true。
- [kReleaseMode]，在发布构建中为 true。
