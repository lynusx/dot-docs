---
title: Long
slug: Long-class
---

C 语言的 `long int`（即 `long`）类型。

通常是有符号的 32 位或 64 位整数。若要确保是 32 位整数，请使用对应 C `int32_t` 类型的 [Int32]；若要确保是 64 位整数，请使用对应 C `int64_t` 类型的 [Int64]。若要表示 `unsigned long`，请使用 [UnsignedLong]。

[Long] 类型是原生类型，不应在 Dart 代码中构造，只能出现在原生类型签名中，以及作为 [Struct] 和 [Union] 字段上的注解。
