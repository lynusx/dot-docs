---
title: AsciiCodec
slug: AsciiCodec-class
---

Encoding and decoding of ASCII characters.

An [Encoding] (conversion between strings and bytes) that converts ASCII characters (U+0000..U+007F) to and from their corresponding byte values.

Treats any non-ASCII character (U+0080..U+10FFFF) as an invalid input to endcoding, and any byte &ge; 128 as an invalid input to decoding.

## 构造函数

### new

```dart
const AsciiCodec({bool _allowInvalid = false})
```

Instantiates a new [AsciiCodec].

If [_allowInvalid] is `true`, the [decode] method and the converter returned by [decoder] will default to allowing invalid values, which are byte values greater than 127. If allowing invalid values, invalid values will be decoded to the Unicode Replacement character (U+FFFD). If not, a [FormatException] is be thrown. Calls to the [decode] method can choose to override this default.

Encoders will not accept invalid (non-ASCII) characters.

## 实例属性

### name
no setter
The name of this codec is "us-ascii".

## 实例方法

### decode

```dart
String decode(List<int> bytes, {bool? allowInvalid})
```

Decodes the ASCII [bytes] (a list of unsigned 7-bit integers) to the corresponding string.

If [bytes] contains values that are not in the range 0 .. 127, the decoder will eventually throw a [FormatException].

If [allowInvalid] is not provided, it defaults to the value used to create this [AsciiCodec].

