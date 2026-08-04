---
title: base64Encode
slug: base64Encode-function
---

```dart
String base64Encode(List<int> bytes)
```

Encodes [bytes] using [base64](https://tools.ietf.org/html/rfc4648) encoding.

Shorthand for `base64.encode(bytes)`. Useful if a local variable shadows the global [base64] constant.

