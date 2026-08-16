---
title: DevicePixelRatioGetter
slug: DevicePixelRatioGetter-typedef
---

```dart
typedef DevicePixelRatioGetter = double? Function(int viewId)
```

用于返回由给定 `viewId` 标识的 [FlutterView] 的设备像素比的回调签名。

如果不存在具有给定 ID 的视图，则返回 null。

由 [PointerEventConverter.expand] 使用。

另请参阅：

- [FlutterView.devicePixelRatio]，了解设备像素比的说明。
