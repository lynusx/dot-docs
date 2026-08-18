---
title: JsonDecoder
slug: JsonDecoder-class
---

This class parses JSON strings and builds the corresponding objects.

A JSON input must be the JSON encoding of a single JSON value, which can be a list or map containing other values.

Throws [FormatException] if the input is not valid JSON text.

Example:

```dart
const JsonDecoder decoder = JsonDecoder();

const String jsonString = '''
  {
    "data": [{"text": "foo", "value": 1 },
             {"text": "bar", "value": 2 }],
    "text": "Dart"
  }
''';

final Map<String, dynamic> object = decoder.convert(jsonString);

final item = object['data'][0];
print(item['text']); // foo
print(item['value']); // 1

print(object['text']); // Dart
```

When used as a [StreamTransformer], the input stream may emit multiple strings. The concatenation of all of these strings must be a valid JSON encoding of a single JSON value.

## 构造函数

### new

```dart
const JsonDecoder([Object? Function(Object? key, Object? value)? reviver])
```

Constructs a new JsonDecoder.

The [reviver] may be `null`.

## 实例方法

### convert

```dart
dynamic convert(String input)
```

Converts the given JSON-string [input] to its corresponding object.

Parsed JSON values are of the types [num], [String], [bool], [Null], [List]s of parsed JSON values or [Map]s from [String] to parsed JSON values.

If `this` was initialized with a reviver, then the parsing operation invokes the reviver on every object or list property that has been parsed. The arguments are the property name ([String]) or list index ([int]), and the value is the parsed value. The return value of the reviver is used as the value of that property instead the parsed value.

Throws [FormatException] if the input is not valid JSON text.

### startChunkedConversion

```dart
StringConversionSink startChunkedConversion(Sink<Object?> sink)
```

Starts a conversion from a chunked JSON string to its corresponding object.

The output [sink] receives exactly one decoded element through `add`.
