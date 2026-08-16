---
title: WillPopCallback
slug: WillPopCallback-typedef
---

```dart
@Deprecated(
  'Use PopInvokedCallback instead. '
  'This feature was deprecated after v3.12.0-1.0.pre.',
)
typedef WillPopCallback = Future<bool> Function()
```

用于验证是否可以调用 [Navigator.pop] 的回调的函数签名。

由 [Form.onWillPop]、[ModalRoute.addScopedWillPopCallback]、[ModalRoute.removeScopedWillPopCallback] 和 [WillPopScope] 使用。
