---
title: SignedChar
slug: SignedChar-class
---

C 语言的 `signed char` 类型。

通常是有符号的 8 位整数。若要确保是 8 位整数，请使用对应 C `int8_t` 类型的 [Int8]。若要表示 `unsigned char`，请使用 [UnsignedChar]。

[SignedChar] 类型是原生类型，不应在 Dart 代码中构造，只能出现在原生类型签名中，以及作为 [Struct] 和 [Union] 字段上的注解。
