---
title: PopPageCallback
slug: PopPageCallback-typedef
---

```dart
typedef PopPageCallback = bool Function(Route<dynamic> route, dynamic result)
```

[Navigator.onPopPage] 回调的函数签名。

该回调必须在指定的路由上调用 [Route.didPop]，并且下次将页面列表传入 [Navigator.pages] 时，必须正确更新该列表，使其不再包含对应的 [Page]。（否则，当 [Navigator.pages] 列表下次更新时，该页面会被当作要展示的新页面处理。）
