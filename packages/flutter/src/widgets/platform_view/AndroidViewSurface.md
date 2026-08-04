---
title: AndroidViewSurface
slug: AndroidViewSurface-class
---

Integrates an Android view with Flutter's compositor, touch, and semantics subsystems.

The compositor integration is done by adding a [TextureLayer] to the layer tree.

The parent of this object must provide bounded layout constraints.

If the associated platform view is not created, the [AndroidViewSurface] does not paint any contents.

When possible, you may want to use [AndroidView] directly, since it requires less boilerplate code than [AndroidViewSurface], and there's no difference in performance, or other trade-off(s).

See also:

- [AndroidView] which embeds an Android platform view in the widget hierarchy.
- [UiKitView] which embeds an iOS platform view in the widget hierarchy.

## 构造函数

### new

```dart
const AndroidViewSurface({
  Key? key,
  required AndroidViewController controller,
  required PlatformViewHitTestBehavior hitTestBehavior,
  required Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
})
```

Construct an `AndroidPlatformViewSurface`.

## 实例属性

### controller
The controller for the platform view integrated by this [AndroidViewSurface].

See [PlatformViewSurface.controller] for details.

### gestureRecognizers
Which gestures should be forwarded to the PlatformView.

See [PlatformViewSurface.gestureRecognizers] for details.

### hitTestBehavior
{@macro flutter.widgets.AndroidView.hitTestBehavior}

