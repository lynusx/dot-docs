---
title: PlatformViewLayer
slug: PlatformViewLayer-class
---

一个在 iOS 上显示嵌入式 [UIView](https://developer.apple.com/documentation/uikit/uiview) 的图层。

## 构造函数

### new

```dart
PlatformViewLayer({required Rect rect, required int viewId})
```

创建一个平台视图图层。

## 实例属性

### rect

此图层在全局坐标空间中的边界矩形。

### viewId

在此图层上显示的 UIView 的唯一标识符。

具有此标识符的 UIView 必须是由 [PlatformViewsService.initUiKitView] 创建的。
