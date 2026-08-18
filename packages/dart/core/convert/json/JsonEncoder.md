---
title: JsonEncoder
slug: JsonEncoder-class
---

This class converts JSON objects to strings.

Example:

```dart
const JsonEncoder encoder = JsonEncoder();
const data = {'text': 'foo', 'value': '2'};

final String jsonString = encoder.convert(data);
print(jsonString); // {"text":"foo","value":"2"}
```

Example of pretty-printed output:

```dart
const JsonEncoder encoder = JsonEncoder.withIndent('  ');

const data = {'text': 'foo', 'value': '2'};
final String jsonString = encoder.convert(data);
print(jsonString);
// {
//   "text": "foo",
//   "value": "2"
// }
```

## 构造函数

### new

```dart
const JsonEncoder([Object? Function(dynamic object)? toEncodable])
```

Creates a JSON encoder.

The JSON encoder handles numbers, strings, booleans, null, lists and maps with string keys directly.

Any other object is attempted converted by [toEncodable] to an object that is of one of the convertible types.

If [toEncodable] is omitted, it defaults to calling `.toJson()` on the object.

### withIndent

```dart
const JsonEncoder.withIndent(
  String? indent, [
  Object? Function(dynamic object)? toEncodable,
])
```

Creates a JSON encoder that creates multi-line JSON.

The encoding of elements of lists and maps are indented and put on separate lines. The [indent] string is prepended to these elements, once for each level of indentation.

If [indent] is `null`, the output is encoded as a single line.

The JSON encoder handles numbers, strings, booleans, null, lists and maps with string keys directly.

Any other object is attempted converted by [toEncodable] to an object that is of one of the convertible types.

If [toEncodable] is omitted, it defaults to calling `.toJson()` on the object.

## 实例属性

### indent

The string used for indention.

When generating multi-line output, this string is inserted once at the beginning of each indented line for each level of indentation.

If `null`, the output is encoded as a single line.

## 实例方法

### convert

```dart
String convert(Object? object)
```

Converts [object] to a JSON [String].

Directly serializable values are [num], [String], [bool], and [Null], as well as some [List] and [Map] values. For [List], the elements must all be serializable. For [Map], the keys must be [String] and the values must be serializable.

If a value of any other type is attempted to be serialized, the `toEncodable` function provided in the constructor is called with the value as argument. The result, which must be a directly serializable value, is serialized instead of the original value.

If the conversion throws, or returns a value that is not directly serializable, a [JsonUnsupportedObjectError] exception is thrown. If the call throws, the error is caught and stored in the [JsonUnsupportedObjectError]'s `cause` field.

If a [List] or [Map] contains a reference to itself, directly or through other lists or maps, it cannot be serialized and a [JsonCyclicError] is thrown.

[object] should not change during serialization.

If an object is serialized more than once, [convert] may cache the text for it. In other words, if the content of an object changes after it is first serialized, the new values may not be reflected in the result.

### startChunkedConversion

```dart
ChunkedConversionSink<Object?> startChunkedConversion(
  Sink<String> sink,
)
```

Starts a chunked conversion.

The converter works more efficiently if the given [sink] is a [StringConversionSink].

Returns a chunked-conversion sink that accepts at most one object. It is an error to invoke `add` more than once on the returned sink.
