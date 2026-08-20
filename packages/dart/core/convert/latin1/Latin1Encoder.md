---
title: Latin1Encoder
slug: Latin1Encoder-class
---

此类用于将仅包含 ISO Latin-1 字符的字符串转换为字节。

示例：

```dart
final latin1Encoder = latin1.encoder;

const sample = 'àáâãäå';
final encoded = latin1Encoder.convert(sample);
print(encoded); // [224, 225, 226, 227, 228, 229]
```
