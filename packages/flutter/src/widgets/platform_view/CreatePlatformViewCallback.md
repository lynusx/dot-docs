---
title: CreatePlatformViewCallback
slug: CreatePlatformViewCallback-typedef
---

```dart
typedef CreatePlatformViewCallback =
    PlatformViewController Function(PlatformViewCreationParams params)
```

Constructs a [PlatformViewController].

The [PlatformViewController.viewId] field of the created controller must match the value of the params [PlatformViewCreationParams.id] field.

See also:

- [PlatformViewLink], which links a platform view with the Flutter framework.

