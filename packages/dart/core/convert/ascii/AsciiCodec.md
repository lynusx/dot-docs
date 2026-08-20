---
title: AsciiCodec
slug: AsciiCodec-class
---

ASCII 字符的编码与解码。

一个 [Encoding]（字符串与字节之间的转换）的实现，用于在 ASCII 字符（U+0000 至 U+007F）与其对应的字节值之间进行转换。

编码时会将任何非 ASCII 字符（U+0080 至 U+10FFFF）视为无效输入，解码时会将任何 &ge; 128 的字节视为无效输入。

## 构造函数

### new

```dart
const AsciiCodec({bool _allowInvalid = false})
```

实例化一个新的 [AsciiCodec]。

如果 [_allowInvalid] 为 `true`，[decode] 方法以及 [decoder] 返回的转换器将默认允许无效值（即大于 127 的字节值）。如果允许无效值，这些无效值会被解码为 Unicode 替换字符（U+FFFD）；否则会抛出 [FormatException]。调用 [decode] 方法时可以选择覆盖此默认行为。

编码器不会接受无效（非 ASCII）字符。

## 实例属性

### name

无 setter
此编解码器的名称为 "us-ascii"。

## 实例方法

### decode

```dart
String decode(List<int> bytes, {bool? allowInvalid})
```

将 ASCII 字节（[bytes]，一个由无符号 7 位整数组成的列表）解码为对应的字符串。

如果 [bytes] 包含不在 0 到 127 范围内的值，解码器最终会抛出 [FormatException]。

如果未提供 [allowInvalid]，则默认使用创建此 [AsciiCodec] 时所用的值。
