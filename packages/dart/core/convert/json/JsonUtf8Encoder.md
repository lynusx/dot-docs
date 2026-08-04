---
title: JsonUtf8Encoder
slug: JsonUtf8Encoder-class
---

Encoder that encodes a single object as a UTF-8 encoded JSON string.

This encoder works equivalently to first converting the object to a JSON string, and then UTF-8 encoding the string, but without creating an intermediate string.

## 构造函数

### new

```dart
JsonUtf8Encoder([
  String? indent,
  dynamic Function(dynamic object)? toEncodable,
  int? bufferSize,
])
```

Create converter.

If [indent] is non-`null`, the converter attempts to "pretty-print" the JSON, and uses `indent` as the indentation. Otherwise the result has no whitespace outside of string literals. If `indent` contains characters that are not valid JSON whitespace characters, the result will not be valid JSON. JSON whitespace characters are space (U+0020), tab (U+0009), line feed (U+000a) and carriage return (U+000d) ([ECMA 404](http://www.ecma-international.org/publications/standards/Ecma-404.htm)).

The [bufferSize] is the size of the internal buffers used to collect UTF-8 code units. If using [startChunkedConversion], it will be the size of the chunks.

The JSON encoder handles numbers, strings, booleans, null, lists and maps directly.

Any other object is attempted converted by [toEncodable] to an object that is of one of the convertible types.

If [toEncodable] is omitted, it defaults to calling `.toJson()` on the object.

## 实例方法

### convert

```dart
List<int> convert(Object? object)
```

Convert [object] into UTF-8 encoded JSON.

### startChunkedConversion

```dart
ChunkedConversionSink<Object?> startChunkedConversion(
  Sink<List<int>> sink,
)
```

Start a chunked conversion.

Only one object can be passed into the returned sink.

The argument [sink] will receive byte lists in sizes depending on the `bufferSize` passed to the constructor when creating this encoder.

