---
title: RenderAndroidView
slug: RenderAndroidView-class
---

A render object for an Android view.

Requires Android API level 23 or greater.

[RenderAndroidView] is responsible for sizing, displaying and passing touch events to an Android [View](https://developer.android.com/reference/android/view/View).

{@template flutter.rendering.RenderAndroidView.layout}
The render object's layout behavior is to fill all available space, the parent of this object must provide bounded layout constraints.
{@endtemplate}

{@template flutter.rendering.RenderAndroidView.gestures}
The render object participates in Flutter's gesture arenas, and dispatches touch events to the platform view iff it won the arena. Specific gestures that should be dispatched to the platform view can be specified with factories in the `gestureRecognizers` constructor parameter or by calling `updateGestureRecognizers`. If the set of gesture recognizers is empty, the gesture will be dispatched to the platform view iff it was not claimed by any other gesture recognizer.
{@endtemplate}

See also:

- [AndroidView] which is a widget that is used to show an Android view.
- [PlatformViewsService] which is a service for controlling platform views.

## 构造函数

### new

```dart
RenderAndroidView({
  required AndroidViewController viewController,
  required PlatformViewHitTestBehavior hitTestBehavior,
  required Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
  Clip clipBehavior = Clip.hardEdge,
})
```

Creates a render object for an Android view.

## 实例属性

### clipBehavior
no setter
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### controller
override
no setter
The Android view controller for the Android view associated with this render object.

### controller
override
Sets a new Android view controller.

