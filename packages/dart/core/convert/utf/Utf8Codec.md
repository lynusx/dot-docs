---
title: Utf8Codec
slug: Utf8Codec-class
---

A [Utf8Codec] encodes strings to utf-8 code units (bytes) and decodes UTF-8 code units to strings.

## 构造函数

### new

```dart
const Utf8Codec({bool _allowMalformed = false})
```

Instantiates a new [Utf8Codec].

The optional [_allowMalformed] argument defines how [decoder] (and [decode]) deal with invalid or unterminated character sequences.

If it is `true` (and not overridden at the method invocation) [decode] and the [decoder] replace invalid (or unterminated) octet sequences with the Unicode Replacement character `U+FFFD` (�). Otherwise they throw a [FormatException].

## 实例属性

### name
no setter
The name of this codec is "utf-8".

## 实例方法

### decode

```dart
String decode(List<int> codeUnits, {bool? allowMalformed})
```

Decodes the UTF-8 [codeUnits] (a list of unsigned 8-bit integers) to the corresponding string.

If the [codeUnits] start with the encoding of a [unicodeBomCharacterRune], that character is discarded.

If [allowMalformed] is `true`, the decoder replaces invalid (or unterminated) character sequences with the Unicode Replacement character `U+FFFD` (�). Otherwise it throws a [FormatException].

If [allowMalformed] is not given, it defaults to the `allowMalformed` that was used to instantiate `this`.

### encode

```dart
Uint8List encode(String string)
```

Encodes the [string] as UTF-8.

