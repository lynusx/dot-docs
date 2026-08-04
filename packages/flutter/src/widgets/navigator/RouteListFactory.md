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

Creates a series of one or more routes.

Used by [Navigator.onGenerateInitialRoutes].

