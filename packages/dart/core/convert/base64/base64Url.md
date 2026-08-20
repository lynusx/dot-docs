---
title: base64Url
slug: base64Url-variable
---

一个 [base64url](https://tools.ietf.org/html/rfc4648) 编码器与解码器。

它使用 base64url 字母表进行编码和解码，同时支持使用 base64 和 base64url 字母表进行解码，不允许出现无效字符，且要求填充。

示例：

```dart
var encoded = base64Url.encode([0x62, 0x6c, 0xc3, 0xa5, 0x62, 0xc3, 0xa6,
                                0x72, 0x67, 0x72, 0xc3, 0xb8, 0x64]);
var decoded = base64Url.decode("YmzDpWLDpnJncsO4ZAo=");
```
