---
title: Utf8Decoder
slug: Utf8Decoder-class
---

This class converts UTF-8 code units (lists of unsigned 8-bit integers) to a string.

Example:

```dart
final utf8Decoder = utf8.decoder;
const encodedBytes = [
  195, 142, 195, 177, 197, 163, 195, 169, 114, 195, 177, 195, 165, 197,
  163, 195, 174, 195, 182, 195, 177, 195, 165, 196, 188, 195, 174, 197,
  190, 195, 165, 197, 163, 195, 174, 225, 187, 157, 195, 177];

final decodedBytes = utf8Decoder.convert(encodedBytes);
print(decodedBytes); // Îñţérñåţîöñåļîžåţîờñ
```

Throws a [FormatException] if the encoded input contains invalid UTF-8 byte sequences and [allowMalformed] is `false` (the default).

If [allowMalformed] is `true`, invalid byte sequences are converted into one or more Unicode replacement characters, U+FFFD ('�').

Example with `allowMalformed` set to true:

```dart
const utf8Decoder = Utf8Decoder(allowMalformed: true);
const encodedBytes = [0xFF];
final decodedBytes = utf8Decoder.convert(encodedBytes);
print(decodedBytes); // �
```

## 构造函数

### new

```dart
const Utf8Decoder({bool _allowMalformed = false})
```

Instantiates a new [Utf8Decoder].

The optional [_allowMalformed] argument defines how [convert] deals with invalid or unterminated character sequences.

If it is `true`, [convert] replaces invalid (or unterminated) character sequences with the Unicode Replacement character `U+FFFD` (�). Otherwise it throws a [FormatException].

## 实例方法

### convert

```dart
String convert(List<int> codeUnits, [int start = 0, int? end])
```

Converts the UTF-8 [codeUnits] (a list of unsigned 8-bit integers) to the corresponding string.

Uses the code units from [start] to, but not including, [end]. If [end] is omitted, it defaults to `codeUnits.length`.

If the [codeUnits] start with the encoding of a [unicodeBomCharacterRune], that character is discarded.

### startChunkedConversion

```dart
ByteConversionSink startChunkedConversion(Sink<String> sink)
```

Starts a chunked conversion.

The converter works more efficiently if the given [sink] is a [StringConversionSink].
