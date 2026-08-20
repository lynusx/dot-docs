---
title: base64
slug: base64-variable
---

一个 [base64](https://tools.ietf.org/html/rfc4648) 编码器与解码器。

它使用默认的 base64 字母表进行编码，同时支持使用 base64 和 base64url 字母表进行解码，不允许出现无效字符，且要求填充（padding）。

示例：

```dart
var encoded = base64.encode([0x62, 0x6c, 0xc3, 0xa5, 0x62, 0xc3, 0xa6,
                             0x72, 0x67, 0x72, 0xc3, 0xb8, 0x64]);
var decoded = base64.decode("YmzDpWLDpnJncsO4ZAo=");
```

如果局部变量遮蔽了 [base64] 常量，可以改用顶层函数 [base64Encode] 和 [base64Decode]。
