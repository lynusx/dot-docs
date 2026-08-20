---
title: base64Decode
slug: base64Decode-function
---

```dart
Uint8List base64Decode(String source)
```

解码经过 [base64](https://tools.ietf.org/html/rfc4648) 或 [base64url](https://tools.ietf.org/html/rfc4648) 编码的字节。

是 `base64.decode(bytes)` 的简写形式。当局部变量遮蔽了全局 [base64] 常量时很有用。
