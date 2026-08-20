---
title: ZLibEncoder
slug: ZLibEncoder-class
---

[ZLibEncoder] 编码器由 [ZLibCodec] 和 [GZipCodec] 用于压缩数据。

## 实例属性

### dictionary

初始压缩字典。

它应由一系列字符串（字节序列）组成，这些字符串很可能会在后续待压缩的数据中出现，最常用的字符串最好放在字典末尾。当待压缩数据较短且能被较为准确地预测时，使用字典最为有效；此时压缩效果会优于使用默认的空字典。

### gzip

为 true 时，会在压缩数据中添加 `GZip` 帧。

### level

压缩[级别](level)可设置在 `-1..9` 范围内，默认压缩级别为 `6`。高于 `6` 的级别会提高压缩率，但会消耗更多 CPU 和内存。低于 `6` 的级别会降低 CPU 和内存占用，但压缩率也会随之下降。

### memLevel

指定应为内部压缩状态分配多少内存。`1` 使用最少内存，但速度较慢且会降低压缩率；`9` 使用最多内存以获得最佳速度。默认值为 `8`。

deflate 的内存需求（以字节为单位）为：

```dart
(1 << (windowBits + 2)) +  (1 << (memLevel + 9))
```

即：windowBits = 15 时为 128K，memLevel = 8（默认值）时为 128K。

### raw

为 true 时，deflate 会生成不带 zlib 头部或尾部的原始数据，且不会计算 adler32 校验值。

### strategy

用于调整压缩算法。对普通数据使用 [ZLibOption.strategyDefault]，对经过滤波器（或预测器）处理产生的数据使用 [ZLibOption.strategyFiltered]，若要强制仅使用霍夫曼编码（不进行字符串匹配）则使用 [ZLibOption.strategyHuffmanOnly]，若要将匹配距离限制为 1（游程编码）则使用 [ZLibOption.strategyRle]。

### windowBits

窗口大小（历史缓冲区大小）以 2 为底的对数，应在 `8..15` 范围内。值越大，压缩效果越好，但会消耗更多内存。默认值为 `15`。

## 实例方法

### convert

```dart
List<int> convert(List<int> bytes)
```

使用传给 ZLibEncoder 构造函数的选项转换一组字节。

### startChunkedConversion

```dart
ByteConversionSink startChunkedConversion(Sink<List<int>> sink)
```

使用传给 [ZLibEncoder] 构造函数的选项启动一次分块转换。

接受任意 `Sink<List<int>>`，但优先使用 [ByteConversionSink]；若传入其他类型的 sink，会先将其转换为 [ByteConversionSink] 再使用。
