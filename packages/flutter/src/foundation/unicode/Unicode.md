---
title: Unicode
slug: Unicode-class
---

一些常用 Unicode 字符的常量。

目前，这些字符都与双向文本相关。

另请参阅：

- <http://unicode.org/reports/tr9/>，描述了 Unicode 双向文本算法。

## 静态属性

### ALM

`U+061C ARABIC LETTER MARK` 字符。

从右到左的零宽阿拉伯字符。

### FSI

`U+2068 FIRST STRONG ISOLATE` 字符。

将后续文本视为独立的，其方向由其中第一个不处于嵌套隔离范围内的强方向性字符决定。

这本质上是对文本方向性进行"自动检测"，并不 100% 可靠。例如，以英文引号开头的阿拉伯文文本会被检测为从左到右（LTR），而非从右到左（RTL），这会导致文本顺序显得很奇怪。

使用 [PDI] 结束该隔离范围。

### LRE

`U+202A LEFT-TO-RIGHT EMBEDDING` 字符。

将后续文本视为从左到右嵌入的文本。

使用 [PDF] 结束该嵌入范围。

### LRI

`U+2066 LEFT-TO-RIGHT ISOLATE` 字符。

将后续文本视为独立且从左到右的文本。

使用 [PDI] 结束该隔离范围。

### LRM

`U+200E LEFT-TO-RIGHT MARK` 字符。

从左到右的零宽字符。

### LRO

`U+202D LEFT-TO-RIGHT OVERRIDE` 字符。

强制将后续字符视为强从左到右字符。

例如，这会导致希伯来文文本被反向渲染。

使用 [PDF] 结束该覆盖范围。

### PDF

`U+202C POP DIRECTIONAL FORMATTING` 字符。

结束最近一个 [LRE]、[RLE]、[RLO] 或 [LRO] 的作用范围。

### PDI

`U+2069 POP DIRECTIONAL ISOLATE` 字符。

结束最近一个 [LRI]、[RLI] 或 [FSI] 的作用范围。

### RLE

`U+202B RIGHT-TO-LEFT EMBEDDING` 字符。

将后续文本视为从右到左嵌入的文本。

使用 [PDF] 结束该嵌入范围。

### RLI

`U+2067 RIGHT-TO-LEFT ISOLATE` 字符。

将后续文本视为独立且从右到左的文本。

使用 [PDI] 结束该隔离范围。

### RLM

`U+200F RIGHT-TO-LEFT MARK` 字符。

从右到左的非阿拉伯零宽字符。

### RLO

`U+202E RIGHT-TO-LEFT OVERRIDE` 字符。

强制将后续字符视为强从右到左字符。

例如，这会导致英文文本被反向渲染。

使用 [PDF] 结束该覆盖范围。
