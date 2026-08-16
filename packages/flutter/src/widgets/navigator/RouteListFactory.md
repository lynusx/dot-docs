---
title: RouteListFactory
slug: RouteListFactory-typedef
---

```dart
typedef RouteListFactory =
    List<Route<dynamic>> Function(
      NavigatorState navigator,
      String initialRoute,
    )
```

创建一个或多个路由组成的序列。

由 [Navigator.onGenerateInitialRoutes] 使用。
