---
title: Latin1Codec
slug: Latin1Codec-class
---

A [Latin1Codec] encodes strings to ISO Latin-1 (aka ISO-8859-1) bytes and decodes Latin-1 bytes to strings.

## 构造函数

### new

```dart
const Latin1Codec({bool _allowInvalid = false})
```

Instantiates a new [Latin1Codec].

If [_allowInvalid] is true, the [decode] method and the converter returned by [decoder] will default to allowing invalid values. Invalid values are decoded into the Unicode Replacement character (U+FFFD). Calls to the [decode] method can override this default.

Encoders will not accept invalid (non Latin-1) characters.

## 实例属性

### name

no setter
The name of this codec, "iso-8859-1".

## 实例方法

### decode

```dart
String decode(List<int> bytes, {bool? allowInvalid})
```

Decodes the Latin-1 [bytes] (a list of unsigned 8-bit integers) to the corresponding string.

If [bytes] contains values that are not in the range 0 .. 255, the decoder will eventually throw a [FormatException].

If [allowInvalid] is not provided, it defaults to the value used to create this [Latin1Codec].
