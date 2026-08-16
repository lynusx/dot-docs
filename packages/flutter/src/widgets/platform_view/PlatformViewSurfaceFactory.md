---
title: PlatformViewSurfaceFactory
slug: PlatformViewSurfaceFactory-typedef
---

```dart
typedef PlatformViewSurfaceFactory =
    Widget Function(BuildContext context, PlatformViewController controller)
```

一个用于展示平台视图（作为组件层级一部分）的表面（surface）工厂。

返回的组件应展示与 `controller` 相关联的平台视图。

另请参阅：

- [PlatformViewSurface]：用于展示平台视图的通用组件。
