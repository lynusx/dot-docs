---
title: OverScrollHeaderStretchConfiguration
slug: OverScrollHeaderStretchConfiguration-class
---

Specifies how a stretched header is to trigger an [AsyncCallback].

See also:

- [SliverAppBar], which creates a header that can be stretched into an overscroll area and trigger a callback function.

## 构造函数

### new

```dart
OverScrollHeaderStretchConfiguration({
  double stretchTriggerOffset = 100.0,
  AsyncCallback? onStretchTrigger,
})
```

Creates an object that specifies how a stretched header may activate an [AsyncCallback].

## 实例属性

### onStretchTrigger
The callback function to be executed when a user over-scrolls to the offset specified by [stretchTriggerOffset].

### stretchTriggerOffset
The offset of overscroll required to trigger the [onStretchTrigger].

