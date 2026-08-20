---
title: UnsignedChar
slug: UnsignedChar-class
---

C 语言的 `unsigned char` 类型。

通常是无符号的 8 位整数。若要确保是 8 位整数，请使用对应 C `uint8_t` 类型的 [Uint8]。若要表示 `signed char`，请使用 [SignedChar]。

[UnsignedChar] 类型是原生类型，不应在 Dart 代码中构造，只能出现在原生类型签名中，以及作为 [Struct] 和 [Union] 字段上的注解。
