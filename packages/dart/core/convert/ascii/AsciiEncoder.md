---
title: AsciiEncoder
slug: AsciiEncoder-class
---

将仅包含 ASCII 字符的字符串转换为字节。

示例：

```dart import:typed_data
const asciiEncoder = AsciiEncoder();
const sample = 'Dart';
final asciiValues = asciiEncoder.convert(sample);
print(asciiValues); // [68, 97, 114, 116]
```
