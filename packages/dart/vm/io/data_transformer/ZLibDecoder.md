---
title: ZLibDecoder
slug: ZLibDecoder-class
---

[ZLibCodec] 和 [GZipCodec] 使用 [ZLibDecoder] 来解压数据。

## 实例属性

### dictionary

初始压缩字典。

它应由后续待压缩数据中可能出现的字符串（字节序列）组成，最好把最常用的字符串放在字典末尾附近。当待压缩数据较短且能被较为准确地预测时，使用字典最为有用；此时压缩效果会优于使用默认空字典。

### gzip

为 `true` 时，输入中所有拼接在一起的压缩数据集都会被解压，并在输出中拼接起来。

### raw

为 `true` 时，deflate 会生成不带 zlib 头部或尾部的原始数据，并且不会计算 adler32 校验值

### windowBits

窗口大小（历史缓冲区大小）以 2 为底的对数。取值范围应为 `8..15`。较大的值可获得更好的压缩效果，但会消耗更多内存。默认值为 `15`。

## 实例方法

### convert

```dart
List<int> convert(List<int> bytes)
```

使用传递给 [ZLibDecoder] 构造函数的选项转换字节列表。

### startChunkedConversion

```dart
ByteConversionSink startChunkedConversion(Sink<List<int>> sink)
```

开始一次分块转换。

接受任何 `Sink<List<int>>`，但更倾向于使用 [ByteConversionSink]；如果传入的是其他类型的 sink，会先将其转换为 [ByteConversionSink] 再使用。
