---
title: kIsWasm
slug: kIsWasm-variable
---

一个常量，如果应用被编译为 WebAssembly，则为 true。

另请参阅：

- [defaultTargetPlatform]，主题（theme）用它来判断应用运行在哪个平台上（对于 Web 应用而言，则是判断应用所在浏览器运行在哪个平台上）。在测试中可以用 [debugDefaultTargetPlatformOverride] 来覆盖它。
- [dart:io.Platform]，另一种判断浏览器平台的方式，但在测试中不可覆盖。
