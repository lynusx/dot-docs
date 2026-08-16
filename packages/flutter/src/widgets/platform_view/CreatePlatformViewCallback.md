---
title: CreatePlatformViewCallback
slug: CreatePlatformViewCallback-typedef
---

```dart
typedef CreatePlatformViewCallback =
    PlatformViewController Function(PlatformViewCreationParams params)
```

构造一个 [PlatformViewController]。

所创建的控制器的 [PlatformViewController.viewId] 字段，必须与参数中 [PlatformViewCreationParams.id] 字段的值一致。

另请参阅：

- [PlatformViewLink]：将平台视图与 Flutter 框架连接起来。
