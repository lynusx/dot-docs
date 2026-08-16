---
title: DidRemovePageCallback
slug: DidRemovePageCallback-typedef
---

```dart
typedef DidRemovePageCallback = void Function(Page<Object?> page)
```

[Navigator.onDidRemovePage] 回调的函数签名。

下次将页面列表传入 [Navigator.pages] 时，必须正确更新该列表，使其不再包含输入的 `page`。（否则，当 [Navigator.pages] 列表下次更新时，该页面会被当作要展示的新页面处理。）
