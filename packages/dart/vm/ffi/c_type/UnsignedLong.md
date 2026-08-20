---
title: UnsignedLong
slug: UnsignedLong-class
---

C 语言的 `unsigned long int`（即 `unsigned long`）类型。

通常是无符号的 32 位或 64 位整数。若要确保是 32 位整数，请使用对应 C `uint32_t` 类型的 [Uint32]；若要确保是 64 位整数，请使用对应 C `uint64_t` 类型的 [Uint64]。若要表示有符号的 `long`，请使用 [Long]。

[UnsignedLong] 类型是原生类型，不应在 Dart 代码中构造，只能出现在原生类型签名中，以及作为 [Struct] 和 [Union] 字段上的注解。
