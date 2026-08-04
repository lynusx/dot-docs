---
title: OverscrollIndicatorNotification
slug: OverscrollIndicatorNotification-class
---

A notification that either a [GlowingOverscrollIndicator] or a [StretchingOverscrollIndicator] will start showing an overscroll indication.

To prevent the indicator from showing the indication, call [disallowIndicator] on the notification.

See also:

- [GlowingOverscrollIndicator], which generates this type of notification by painting an indicator over the child content.
- [StretchingOverscrollIndicator], which generates this type of notification by applying a stretch transformation to the child content.

## 构造函数

### new

```dart
OverscrollIndicatorNotification({required bool leading})
```

Creates a notification that an [GlowingOverscrollIndicator] or a [StretchingOverscrollIndicator] will start showing an overscroll indication.

## 实例属性

### accepted
Whether the current overscroll event will allow for the indicator to be shown.

Calling [disallowIndicator] sets this to false, preventing the over scroll indicator from showing.

Defaults to true.

### leading
Whether the indication will be shown on the leading edge of the scroll view.

### paintOffset
Controls at which offset a [GlowingOverscrollIndicator] draws.

A positive offset will move the glow away from its edge, i.e. for a vertical, [leading] indicator, a [paintOffset] of 100.0 will draw the indicator 100.0 pixels from the top of the edge. For a vertical indicator with [leading] set to `false`, a [paintOffset] of 100.0 will draw the indicator 100.0 pixels from the bottom instead.

A negative [paintOffset] is generally not useful, since the glow will be clipped.

This has no effect on a [StretchingOverscrollIndicator].

## 实例方法

### disallowIndicator

```dart
void disallowIndicator()
```

Call this method if the overscroll indicator should be prevented.

