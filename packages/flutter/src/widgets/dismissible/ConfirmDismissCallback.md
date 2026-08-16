---
title: ConfirmDismissCallback
slug: ConfirmDismissCallback-typedef
---

```dart
typedef ConfirmDismissCallback =
    Future<bool?> Function(DismissDirection direction)
```

[Dismissible] 用于让应用有机会确认或否决某次清除手势的函数签名。

由 [Dismissible.confirmDismiss] 使用。
