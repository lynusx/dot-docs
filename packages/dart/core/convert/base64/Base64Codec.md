---
title: Base64Codec
slug: Base64Codec-class
---

一个 [base64](https://tools.ietf.org/html/rfc4648) 编码器与解码器。

[Base64Codec] 支持将字节进行 base64 编码为 ASCII 字符串，也支持将有效的编码解码回字节。

此实现仅处理最简单的 RFC 4648 base64 和 base64url 编码。解码时不允许出现无效字符，且要求（并会生成）填充，以确保输入长度始终是 4 的倍数。

## 实例方法

### decode

```dart
Uint8List decode(String encoded)
```

解码 [encoded]。

输入会按照 `decoder.convert` 的方式进行解码。

返回的 [Uint8List] 精确包含解码后的字节，因此 [Uint8List.length] 正是解码字节的数量；而 [Uint8List.buffer] 可能会比解码字节更大。

### normalize

```dart
String normalize(String source, [int start = 0, int? end])
```

校验并规范化 [source] 中的 base64 编码数据。

只处理从 [start] 到 [end] 的子字符串，[end] 默认为字符串末尾。

规范化会执行以下操作：

- 对所有 `%` 转义序列进行反转义。
- 仅允许有效字符（`A`-`Z`、`a`-`z`、`0`-`9`、`/` 和 `+`）。
- 将 `_` 或 `-` 字符规范化为 `/` 或 `+`。
- 校验已有的填充（末尾的 `=` 字符）是否正确。
- 如果不存在填充，则在必要且可行的情况下添加正确的填充。
- 校验长度是否正确（必须是 4 的倍数）。
