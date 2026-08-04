---
title: base64Decode
slug: base64Decode-function
---

```dart
Uint8List base64Decode(String source)
```

Decodes [base64](https://tools.ietf.org/html/rfc4648) or [base64url](https://tools.ietf.org/html/rfc4648) encoded bytes.

Shorthand for `base64.decode(bytes)`. Useful if a local variable shadows the global [base64] constant.

