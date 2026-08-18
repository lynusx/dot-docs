---
title: JsonCodec
slug: JsonCodec-class
---

A [JsonCodec] encodes JSON objects to strings and decodes strings to JSON objects.

Examples:

```dart
var encoded = json.encode([1, 2, { "a": null }]);
var decoded = json.decode('["foo", { "bar": 499 }]');
```

## 构造函数

### new

```dart
const JsonCodec({
  Object? Function(Object? key, Object? value)? _reviver,
  Object? Function(dynamic)? _toEncodable,
})
```

Creates a `JsonCodec` with the given reviver and encoding function.

The [_reviver] function is called during decoding. It is invoked once for each object or list property that has been parsed. The `key` argument is either the integer list index for a list property, the string map key for object properties, or `null` for the final result.

If [_reviver] is omitted, it defaults to returning the value argument.

The [_toEncodable] function is used during encoding. It is invoked for values that are not directly encodable to a string (a value that is not a number, boolean, string, null, list or a map with string keys). The function must return an object that is directly encodable. The elements of a returned list and values of a returned map do not need to be directly encodable, and if they aren't, `_toEncodable` will be used on them as well. Please notice that it is possible to cause an infinite recursive regress in this way, by effectively creating an infinite data structure through repeated call to `_toEncodable`.

If [_toEncodable] is omitted, it defaults to a function that returns the result of calling `.toJson()` on the unencodable object.

### withReviver

```dart
JsonCodec.withReviver(dynamic Function(Object? key, Object? value) reviver)
```

Creates a `JsonCodec` with the given reviver.

The [reviver] function is called once for each object or list property that has been parsed during decoding. The `key` argument is either the integer list index for a list property, the string map key for object properties, or `null` for the final result.

## 实例方法

### decode

```dart
dynamic decode(
  String source, {
  Object? Function(Object? key, Object? value)? reviver,
})
```

Parses the string and returns the resulting Json object.

The optional [reviver] function is called once for each object or list property that has been parsed during decoding. The `key` argument is either the integer list index for a list property, the string map key for object properties, or `null` for the final result.

The default [reviver] (when not provided) is the identity function.

### encode

```dart
String encode(
  Object? value, {
  Object? Function(dynamic object)? toEncodable,
})
```

Converts [value] to a JSON string.

If value contains objects that are not directly encodable to a JSON string (a value that is not a number, boolean, string, null, list or a map with string keys), the [toEncodable] function is used to convert it to an object that must be directly encodable.

If [toEncodable] is omitted, it defaults to a function that returns the result of calling `.toJson()` on the unencodable object.
