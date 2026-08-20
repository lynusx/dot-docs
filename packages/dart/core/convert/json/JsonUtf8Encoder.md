---
title: JsonUtf8Encoder
slug: JsonUtf8Encoder-class
---

将单个对象编码为 UTF-8 编码 JSON 字符串的编码器。

此编码器的效果等价于先将对象转换为 JSON 字符串，再对该字符串进行 UTF-8 编码，但不会创建中间字符串。

## 构造函数

### new

```dart
JsonUtf8Encoder([
  String? indent,
  dynamic Function(dynamic object)? toEncodable,
  int? bufferSize,
])
```

创建转换器。

如果 [indent] 不为 `null`，转换器会尝试对 JSON 进行"美化打印"，并使用 `indent` 作为缩进。否则，结果中除字符串字面量外不会包含空白字符。如果 `indent` 中包含非有效 JSON 空白字符的字符，结果将不是有效的 JSON。JSON 空白字符包括空格（U+0020）、制表符（U+0009）、换行符（U+000a）和回车符（U+000d）（参见 [ECMA 404](http://www.ecma-international.org/publications/standards/Ecma-404.htm)）。

[bufferSize] 是用于收集 UTF-8 码元的内部缓冲区大小。如果使用 [startChunkedConversion]，它也将是分块的大小。

JSON 编码器可以直接处理数字、字符串、布尔值、null、列表和映射。

对于任何其他对象，都会尝试通过 [toEncodable] 将其转换为上述可转换类型之一。

如果省略 [toEncodable]，则默认对该对象调用 `.toJson()`。

## 实例方法

### convert

```dart
List<int> convert(Object? object)
```

将 [object] 转换为 UTF-8 编码的 JSON。

### startChunkedConversion

```dart
ChunkedConversionSink<Object?> startChunkedConversion(
  Sink<List<int>> sink,
)
```

开始一次分块转换。

只能向返回的 sink 传入一个对象。

参数 [sink] 接收到的字节列表大小，取决于创建此编码器时传给构造函数的 `bufferSize`。
