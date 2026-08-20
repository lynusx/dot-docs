---
title: Base64Decoder
slug: Base64Decoder-class
---

用于解码 base64 编码数据的解码器。

此解码器同时接受 base64 和 base64url（“URL 安全”）两种编码。

编码必须正确填充。

如果输入不是有效的 base64 数据，则抛出 [FormatException]。

示例：

```dart
final base64Decoder = base64.decoder;
const base64Bytes = 'RGFydCBpcyBvcGVuIHNvdXJjZQ==';
final decodedBytes = base64Decoder.convert(base64Bytes);
// decodedBytes: [68, 97, 114, 116, 32, 105, 115, 32, 111, 112, 101, 110,
// 32, 115, 111, 117, 114, 99, 101]

// 使用 UTF-8 解码器打印为字符串
print(utf8.decode(decodedBytes)); // Dart is open source
```

## 实例方法

### convert

```dart
Uint8List convert(String input, [int start = 0, int? end])
```

将 [input] 中从 [start] 到 [end] 的字符按 base64 解码。

如果省略 [start]，默认为 [input] 的起始位置；如果省略 [end]，默认为 [input] 的末尾。

返回的 [Uint8List] 精确包含解码后的字节，因此 [Uint8List.length] 正是解码字节的数量；而 [Uint8List.buffer] 可能会比解码字节更大。
