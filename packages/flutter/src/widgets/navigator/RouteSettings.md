---
title: RouteSettings
slug: RouteSettings-class
---

Data that might be useful in constructing a [Route].

## 构造函数

### new

```dart
const RouteSettings({String? name, Object? arguments})
```

Creates data used to construct routes.

## 实例属性

### arguments
The arguments passed to this route.

May be used when building the route, e.g. in [Navigator.onGenerateRoute].

### name
The name of the route (e.g., "/settings").

If null, the route is anonymous.

