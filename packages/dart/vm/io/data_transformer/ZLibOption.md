---
title: ZLibOption
slug: ZLibOption-class
---

公开用于输入参数的 ZLib 选项。

更多文档请参阅 http://www.zlib.net/manual.html。

## 静态属性

### defaultLevel

[ZLibCodec.level] 和 [ZLibEncoder.level] 的默认值。

### defaultMemLevel

[ZLibCodec.memLevel] 和 [ZLibEncoder.memLevel] 的默认值。

### defaultWindowBits

[ZLibCodec.windowBits]、[ZLibEncoder.windowBits] 和 [ZLibDecoder.windowBits] 的默认值。

### maxLevel

[ZLibCodec.level] 和 [ZLibEncoder.level] 的最大值。

### maxMemLevel

[ZLibCodec.memLevel] 和 [ZLibEncoder.memLevel] 的最大值。

### maxWindowBits

[ZLibCodec.windowBits]、[ZLibEncoder.windowBits] 和 [ZLibDecoder.windowBits] 的最大值。

### minLevel

[ZLibCodec.level] 和 [ZLibEncoder.level] 的最小值。

### minMemLevel

[ZLibCodec.memLevel] 和 [ZLibEncoder.memLevel] 的最小值。

### minWindowBits

[ZLibCodec.windowBits]、[ZLibEncoder.windowBits] 和 [ZLibDecoder.windowBits] 的最小值。

### strategyDefault

适用于普通数据的推荐策略。

### strategyFiltered

适用于经过滤波器（或预测器）处理产生的数据的推荐策略。

### strategyFixed

此策略会禁止使用动态霍夫曼编码，从而简化解码器实现。

### strategyHuffmanOnly

使用此策略可强制仅使用霍夫曼编码（不进行字符串匹配）。

### strategyRle

使用此策略可将匹配距离限制为 1（游程编码）。
