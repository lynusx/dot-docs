---
title: SystemUiChangeCallback
slug: SystemUiChangeCallback-typedef
---

```dart
typedef SystemUiChangeCallback =
    Future<void> Function(bool systemOverlaysAreVisible)
```

用于监听 [SystemUiMode] 变化的函数签名。

由 [SystemChrome.setSystemUIChangeCallback] 设置。
