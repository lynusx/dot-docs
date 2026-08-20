---
title: base64Encode
slug: base64Encode-function
---

```dart
String base64Encode(List<int> bytes)
```

使用 [base64](https://tools.ietf.org/html/rfc4648) 编码对 [bytes] 进行编码。

是 `base64.encode(bytes)` 的简写形式。当局部变量遮蔽了全局 [base64] 常量时很有用。
