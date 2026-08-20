---
title: LineSplitter
slug: LineSplitter-class
---

一个将 [String] 拆分为多行的 [StreamTransformer]。

一行的结束方式为以下几种之一：

- CR（回车符）：U+000D（'\r'）
- LF（换行符，Unix 换行）：U+000A（'\n'），或
- CR+LF 序列（DOS/Windows 换行），并且
- 最后一个非空行可以由输入结束来终止。

结果中的每一行都不包含行终止符。

示例：

```dart
const splitter = LineSplitter();
const sampleText =
    'Dart is: \r an object-oriented \n class-based \n garbage-collected '
    '\r\n language with C-style syntax \r\n';

final sampleTextLines = splitter.convert(sampleText);
for (var i = 0; i < sampleTextLines.length; i++) {
  print('$i: ${sampleTextLines[i]}');
}
// 0: Dart is:
// 1:  an object-oriented
// 2:  class-based
// 3:  garbage-collected
// 4:  language with C-style syntax
```

## 静态方法

### split

```dart
Iterable<String> split(String lines, [int start = 0, int? end])
```

将 [lines] 拆分为多行。

如果提供了 [start] 和 [end]，则只拆分 `lines.substring(start, end)` 的内容。[start] 和 [end] 的取值必须指定 [lines] 的一个有效子范围（`0 <= start <= end <= lines.length`）。
