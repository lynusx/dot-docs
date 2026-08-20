---
title: Handle
slug: Handle-class
---

表示 C 语言中 `dart_api.h` 里的 `Dart_Handle`。

[Handle] 在 Dart 代码中不可构造，仅作为类型签名中的标记使用。

如果 [Handle] 是某个 [Native] 外部函数或 [NativeFunctionPointer.asFunction] 原生签名的一部分，则在该次 FFI 调用期间会创建一个 API 句柄作用域（handle scope）。有关 API 作用域的更多信息，请参阅 `dart_api.h` 中关于 `Dart_EnterScope` 的文档。
