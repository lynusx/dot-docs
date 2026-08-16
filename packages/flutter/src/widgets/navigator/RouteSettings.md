---
title: RouteSettings
slug: RouteSettings-class
---

在构造 [Route] 时可能有用的数据。

## 构造函数

### new

```dart
const RouteSettings({String? name, Object? arguments})
```

创建用于构造路由的数据。

## 实例属性

### arguments

传给此路由的参数。

可以在构建路由时使用，例如在 [Navigator.onGenerateRoute] 中。

### name

路由的名称（例如 "/settings"）。

如果为 null，则该路由是匿名的。
