---
title: HitTestResponse
slug: HitTestResponse-class
---

The results of hit testing a view at a specific position.

See also:

- [PlatformDispatcher.onHitTest], the callback that the platform invokes to hit test a view at a specific position.
- [HitTestRequest], the request to hit test a view at a specific position.

## 构造函数

### new

```dart
const HitTestResponse({required bool hasPlatformView})
```

Creates a hit test response.

## 静态属性

### empty
A response with no hit entries.

## 实例属性

### hasPlatformView
Whether the hit test result contains a platform view.

See also:

- [NativeHitTestTarget], the Flutter framework mixin that represents a hit test target backed by a platform view.

