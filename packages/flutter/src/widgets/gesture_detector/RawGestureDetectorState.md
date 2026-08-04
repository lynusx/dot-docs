---
title: RawGestureDetectorState
slug: RawGestureDetectorState-class
---

State for a [RawGestureDetector].

## 实例方法

### replaceGestureRecognizers

```dart
void replaceGestureRecognizers(
  Map<Type, GestureRecognizerFactory> gestures,
)
```

This method can be called after the build phase, during the layout of the nearest descendant [RenderObjectWidget] of the gesture detector, to update the list of active gesture recognizers.

The typical use case is [Scrollable]s, which put their viewport in their gesture detector, and then need to know the dimensions of the viewport and the viewport's child to determine whether the gesture detector should be enabled.

The argument should follow the same conventions as [RawGestureDetector.gestures]. It acts like a temporary replacement for that value until the next build.

### replaceSemanticsActions

```dart
void replaceSemanticsActions(Set<SemanticsAction> actions)
```

This method can be called to filter the list of available semantic actions, after the render object was created.

The actual filtering is happening in the next frame and a frame will be scheduled if non is pending.

This is used by [Scrollable] to configure system accessibility tools so that they know in which direction a particular list can be scrolled.

If this is never called, then the actions are not filtered. If the list of actions to filter changes, it must be called again.

