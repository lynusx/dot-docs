---
title: RenderDarwinPlatformView
slug: RenderDarwinPlatformView-class
---

Common render-layer functionality for iOS and macOS platform views.

Provides the basic rendering logic for iOS and macOS platformviews. Subclasses shall override handleEvent in order to execute custom event logic. T represents the class of the view controller for the corresponding widget.

## 构造函数

### new

```dart
RenderDarwinPlatformView({
  required T viewController,
  required PlatformViewHitTestBehavior hitTestBehavior,
  required Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
})
```

Creates a render object for a platform view.

## 实例属性

### hitTestBehavior
How to behave during hit testing.

### viewController
no setter
The unique identifier of the platform view controlled by this controller.

## 实例方法

### updateGestureRecognizers

```dart
void updateGestureRecognizers(
  Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
)
```

{@macro flutter.rendering.PlatformViewRenderBox.updateGestureRecognizers}

