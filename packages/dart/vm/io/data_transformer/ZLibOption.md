---
title: ZLibOption
slug: ZLibOption-class
---

Exposes ZLib options for input parameters.

See http://www.zlib.net/manual.html for more documentation.

## 静态属性

### defaultLevel

Default value for [ZLibCodec.level] and [ZLibEncoder.level].

### defaultMemLevel

Default value for [ZLibCodec.memLevel] and [ZLibEncoder.memLevel].

### defaultWindowBits

Default value for [ZLibCodec.windowBits], [ZLibEncoder.windowBits] and [ZLibDecoder.windowBits].

### maxLevel

Maximal value for [ZLibCodec.level] and [ZLibEncoder.level]

### maxMemLevel

Maximal value for [ZLibCodec.memLevel] and [ZLibEncoder.memLevel].

### maxWindowBits

Maximal value for [ZLibCodec.windowBits], [ZLibEncoder.windowBits] and [ZLibDecoder.windowBits].

### minLevel

Minimal value for [ZLibCodec.level] and [ZLibEncoder.level].

### minMemLevel

Minimal value for [ZLibCodec.memLevel] and [ZLibEncoder.memLevel].

### minWindowBits

Minimal value for [ZLibCodec.windowBits], [ZLibEncoder.windowBits] and [ZLibDecoder.windowBits].

### strategyDefault

Recommended strategy for normal data

### strategyFiltered

Recommended strategy for data produced by a filter (or predictor)

### strategyFixed

This strategy prevents the use of dynamic Huffman codes, allowing for a simpler decoder

### strategyHuffmanOnly

Use this strategy to force Huffman encoding only (no string match)

### strategyRle

Use this strategy to limit match distances to one (run-length encoding)
