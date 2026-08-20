---
title: JsonDecoder
slug: JsonDecoder-class
---

此类用于解析 JSON 字符串并构建相应的对象。

JSON 输入必须是单个 JSON 值的 JSON 编码，该值可以是包含其他值的列表或映射。

如果输入不是有效的 JSON 文本，则抛出 [FormatException]。

示例：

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

当作为 [StreamTransformer] 使用时，输入流可能会发出多个字符串，这些字符串拼接后必须构成单个 JSON 值的有效 JSON 编码。

## 构造函数

### new

```dart
const JsonDecoder([Object? Function(Object? key, Object? value)? reviver])
```

构造一个新的 JsonDecoder。

[reviver] 可以为 `null`。

## 实例方法

### convert

```dart
dynamic convert(String input)
```

将给定的 JSON 字符串 [input] 转换为对应的对象。

解析后的 JSON 值类型为 [num]、[String]、[bool]、[Null]、由已解析 JSON 值组成的 [List]，或者从 [String] 到已解析 JSON 值的 [Map]。

如果 `this` 是使用 reviver 初始化的，那么解析操作会对每个已解析的对象或列表属性调用该 reviver。参数为属性名（[String]）或列表索引（[int]）以及已解析的值。reviver 的返回值将用作该属性的值，而不是原本解析出的值。

如果输入不是有效的 JSON 文本，则抛出 [FormatException]。

### startChunkedConversion

```dart
StringConversionSink startChunkedConversion(Sink<Object?> sink)
```

开始将分块的 JSON 字符串转换为对应的对象。

输出 [sink] 会通过 `add` 恰好接收一个已解码元素。
