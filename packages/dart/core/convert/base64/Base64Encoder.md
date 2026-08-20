---
title: Base64Encoder
slug: Base64Encoder-class
---

Base64 与 base64url 编码转换器。

使用 base64 或 base64url 编码对字节列表进行编码。

编码结果是使用受限字母表的 ASCII 字符串。

示例：

```dart
final base64Encoder = base64.encoder;
const sample = 'Dart is open source';
final encodedSample = base64Encoder.convert(sample.codeUnits);
print(encodedSample); // RGFydCBpcyBvcGVuIHNvdXJjZQ==
```
