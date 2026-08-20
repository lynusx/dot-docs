---
title: Utf8Encoder
slug: Utf8Encoder-class
---

此类用于将字符串转换为其 UTF-8 码元（一个由无符号 8 位整数组成的列表）。

示例：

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

将 [string] 转换为其 UTF-8 码元（一个由无符号 8 位整数组成的列表）。

如果提供了 [start] 和 [end]，则只转换子字符串 `string.substring(start, end)`。

输入字符串中任何未配对的代理字符（`U+D800` 至 `U+DFFF`）都会被编码为 Unicode 替换字符 `U+FFFD`（�）。

### startChunkedConversion

```dart
StringConversionSink startChunkedConversion(Sink<List<int>> sink)
```

开始一次分块转换。

如果给定的 [sink] 是 [ByteConversionSink]，转换器的工作效率会更高。
