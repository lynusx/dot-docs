---
title: PlatformViewLayer
slug: PlatformViewLayer-class
---

A layer that shows an embedded [UIView](https://developer.apple.com/documentation/uikit/uiview) on iOS.

## 构造函数

### new

```dart
PlatformViewLayer({required Rect rect, required int viewId})
```

Creates a platform view layer.

## 实例属性

### rect
Bounding rectangle of this layer in the global coordinate space.

### viewId
The unique identifier of the UIView displayed on this layer.

A UIView with this identifier must have been created by [PlatformViewsService.initUiKitView].

