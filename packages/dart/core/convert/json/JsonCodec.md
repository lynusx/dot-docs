---
title: JsonCodec
slug: JsonCodec-class
---

[JsonCodec] 用于将 JSON 对象编码为字符串，并将字符串解码为 JSON 对象。

示例：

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

使用给定的 reviver 函数和编码函数创建一个 `JsonCodec`。

[_reviver] 函数会在解码过程中被调用：每解析完一个对象或列表属性，就会调用一次。`key` 参数可以是列表属性的整数索引、对象属性的字符串映射键，或者在处理最终结果时为 `null`。

如果省略 [_reviver]，则默认返回 value 参数本身。

[_toEncodable] 函数用于编码过程：当某个值无法直接编码为字符串时（即不是数字、布尔值、字符串、null、列表，也不是以字符串为键的映射），就会调用此函数。该函数必须返回一个可直接编码的对象。返回列表的元素和返回映射的值不需要是可直接编码的，如果不是，`_toEncodable` 也会被应用于它们。请注意，这样做有可能导致无限递归——通过反复调用 `_toEncodable` 实际上构造出一个无限的数据结构。

如果省略 [_toEncodable]，则默认使用一个函数，该函数会对不可编码的对象调用 `.toJson()` 并返回其结果。

### withReviver

```dart
JsonCodec.withReviver(dynamic Function(Object? key, Object? value) reviver)
```

使用给定的 reviver 函数创建一个 `JsonCodec`。

在解码过程中，每解析完一个对象或列表属性，就会调用一次 [reviver] 函数。`key` 参数可以是列表属性的整数索引、对象属性的字符串映射键，或者在处理最终结果时为 `null`。

## 实例方法

### decode

```dart
dynamic decode(
  String source, {
  Object? Function(Object? key, Object? value)? reviver,
})
```

解析字符串并返回结果 JSON 对象。

可选的 [reviver] 函数会在解码过程中，每解析完一个对象或列表属性时调用一次。`key` 参数可以是列表属性的整数索引、对象属性的字符串映射键，或者在处理最终结果时为 `null`。

如果未提供 [reviver]，默认使用恒等函数。

### encode

```dart
String encode(
  Object? value, {
  Object? Function(dynamic object)? toEncodable,
})
```

将 [value] 转换为 JSON 字符串。

如果 value 中包含无法直接编码为 JSON 字符串的对象（即不是数字、布尔值、字符串、null、列表，也不是以字符串为键的映射），则会使用 [toEncodable] 函数将其转换为一个必须可直接编码的对象。

如果省略 [toEncodable]，则默认使用一个函数，该函数会对不可编码的对象调用 `.toJson()` 并返回其结果。
