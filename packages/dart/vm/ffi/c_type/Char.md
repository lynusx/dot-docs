---
title: Char
slug: Char-class
---

C 语言的 `char` 类型。

通常是有符号或无符号的 8 位整数。若要确保是 8 位整数，请使用对应 C `int8_t` 类型的 [Int8]，或对应 C `uint8_t` 类型的 [Uint8]。若要明确表示 `signed` 或 `unsigned` 的 `char`，请使用 [SignedChar] 或 [UnsignedChar]。

[Char] 类型是原生类型，不应在 Dart 代码中构造，只能出现在原生类型签名中，以及作为 [Struct] 和 [Union] 字段上的注解。
