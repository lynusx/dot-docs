---
title: RefreshCallback
slug: RefreshCallback-typedef
---

```dart
typedef RefreshCallback = Future<void> Function()
```

当用户拖动 [RefreshIndicator] 到足以表明希望应用刷新的距离时被调用的函数签名。返回的 [Future] 必须在刷新操作完成时完成。

由 [RefreshIndicator.onRefresh] 使用。
