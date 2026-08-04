---
title: HitTestRequest
slug: HitTestRequest-class
---

A request to evaluate the content of a view at a specific position.

See also:

- [PlatformDispatcher.onHitTest], the callback that the platform invokes to hit test a view at a specific position.
- [HitTestResponse], the result of a hit test request.

## 构造函数

### new

```dart
const HitTestRequest({required FlutterView view, required Offset offset})
```

Creates a hit test request.

## 实例属性

### offset
The position in the [view] that should be hit tested.

### view
The view that should be hit tested.

