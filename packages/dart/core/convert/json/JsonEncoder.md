---
title: JsonEncoder
slug: JsonEncoder-class
---

此类用于将 JSON 对象转换为字符串。

示例：

```dart
const JsonEncoder encoder = JsonEncoder();
const data = {'text': 'foo', 'value': '2'};

final String jsonString = encoder.convert(data);
print(jsonString); // {"text":"foo","value":"2"}
```

美化输出（pretty-printed）的示例：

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

创建一个 JSON 编码器。

JSON 编码器可以直接处理数字、字符串、布尔值、null、列表，以及以字符串为键的映射。

对于任何其他对象，都会尝试通过 [toEncodable] 将其转换为上述可转换类型之一。

如果省略 [toEncodable]，则默认对该对象调用 `.toJson()`。

### withIndent

```dart
const JsonEncoder.withIndent(
  String? indent, [
  Object? Function(dynamic object)? toEncodable,
])
```

创建一个能生成多行 JSON 的编码器。

列表和映射元素的编码会被缩进并置于单独的行中。[indent] 字符串会被添加到这些元素前面，每一级缩进添加一次。

如果 [indent] 为 `null`，则输出会被编码为单行。

JSON 编码器可以直接处理数字、字符串、布尔值、null、列表，以及以字符串为键的映射。

对于任何其他对象，都会尝试通过 [toEncodable] 将其转换为上述可转换类型之一。

如果省略 [toEncodable]，则默认对该对象调用 `.toJson()`。

## 实例属性

### indent

用于缩进的字符串。

在生成多行输出时，此字符串会在每个缩进级别的每一行开头插入一次。

如果为 `null`，输出会被编码为单行。

## 实例方法

### convert

```dart
String convert(Object? object)
```

将 [object] 转换为 JSON [String]。

可直接序列化的值包括 [num]、[String]、[bool] 和 [Null]，以及部分 [List] 和 [Map] 值。对于 [List]，其元素必须全部可序列化；对于 [Map]，键必须是 [String]，且值必须可序列化。

如果尝试序列化任何其他类型的值，会以该值为参数调用构造函数中提供的 `toEncodable` 函数。其返回结果必须是可直接序列化的值，该结果将替代原始值被序列化。

如果转换过程抛出异常，或返回的值不可直接序列化，则会抛出 [JsonUnsupportedObjectError] 异常。如果调用过程抛出异常，该异常会被捕获并存储在 [JsonUnsupportedObjectError] 的 `cause` 字段中。

如果 [List] 或 [Map] 直接或通过其他列表、映射间接引用了自身，则无法对其进行序列化，此时会抛出 [JsonCyclicError]。

在序列化过程中，[object] 不应发生变化。

如果一个对象被序列化多次，[convert] 可能会缓存其对应的文本。换句话说，如果对象在首次序列化之后发生了变化，新的值可能不会反映在结果中。

### startChunkedConversion

```dart
ChunkedConversionSink<Object?> startChunkedConversion(
  Sink<String> sink,
)
```

开始一次分块转换。

如果给定的 [sink] 是 [StringConversionSink]，转换器的工作效率会更高。

返回一个分块转换 sink，该 sink 最多只能接收一个对象。在返回的 sink 上多次调用 `add` 属于错误用法。
