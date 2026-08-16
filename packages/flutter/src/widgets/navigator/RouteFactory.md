---
title: RouteFactory
slug: RouteFactory-typedef
---

```dart
typedef RouteFactory = Route<dynamic>? Function(RouteSettings settings)
```

根据给定的路由设置创建一个路由。

由 [Navigator.onGenerateRoute] 使用。

另请参阅：

- [Navigator]，所有 [Route] 最终都会汇集到这里。
