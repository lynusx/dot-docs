---
title: Utf8Encoder
slug: Utf8Encoder-class
---

This class converts strings to their UTF-8 code units (a list of unsigned 8-bit integers).

Example:
```dart
final utf8Encoder = utf8.encoder;
const sample = 'Îñţérñåţîöñåļîžåţîờñ';
final encodedSample = utf8Encoder.convert(sample);
print(encodedSample);
```

## 实例方法

### convert

```dart
Uint8List convert(String string, [int start = 0, int? end])
```

Converts [string] to its UTF-8 code units (a list of unsigned 8-bit integers).

If [start] and [end] are provided, only the substring `string.substring(start, end)` is converted.

Any unpaired surrogate character (`U+D800`-`U+DFFF`) in the input string is encoded as a Unicode Replacement character `U+FFFD` (�).

### startChunkedConversion

```dart
StringConversionSink startChunkedConversion(Sink<List<int>> sink)
```

Starts a chunked conversion.

The converter works more efficiently if the given [sink] is a [ByteConversionSink].

