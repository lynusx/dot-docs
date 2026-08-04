---
title: MagnifierController
slug: MagnifierController-class
---

A controller for a magnifier.

[MagnifierController]'s main benefit over holding a raw [OverlayEntry] is that [MagnifierController] will handle logic around waiting for a magnifier to animate in or out.

If a magnifier chooses to have an entry / exit animation, it should provide the animation controller to [MagnifierController.animationController]. [MagnifierController] will then drive the [AnimationController] and wait for it to be complete before removing it from the [Overlay].

To check the status of the magnifier, see [MagnifierController.shown].

## 构造函数

### new

```dart
MagnifierController({AnimationController? animationController})
```

If there is no in / out animation for the magnifier, [animationController] should be left null.

## 静态方法

### shiftWithinBounds

```dart
Rect shiftWithinBounds({required Rect rect, required Rect bounds})
```

A utility for calculating a new [Rect] from [rect] such that [rect] is fully constrained within [bounds].

Any point in the output rect is guaranteed to also be a point contained in [bounds].

It is a runtime error for [rect].width to be greater than [bounds].width, and it is also an error for [rect].height to be greater than [bounds].height.

This algorithm translates [rect] the shortest distance such that it is entirely within [bounds].

If [rect] is already within [bounds], no shift will be applied to [rect] and [rect] will be returned as-is.

It is perfectly valid for the output rect to have a point along the edge of the [bounds]. If the desired output rect requires that no edges are parallel to edges of [bounds], see [Rect.deflate] by 1 on [bounds] to achieve this effect.

## 实例属性

### animationController
The controller that will be driven in / out when show / hide is triggered, respectively.

### overlayEntry
no setter
The magnifier's [OverlayEntry], if currently in the overlay.

This is exposed so that other overlay entries can be positioned above or below this [overlayEntry]. Anything in the paint order after the [RawMagnifier] in this [OverlayEntry] will not be displayed in the magnifier; if it is desired for an overlay entry to be displayed in the magnifier, it _must_ be positioned below the magnifier.

{@tool snippet}
```dart
void magnifierShowExample(BuildContext context) {
  final MagnifierController myMagnifierController = MagnifierController();

  // Placed below the magnifier, so it will show.
  Overlay.of(context).insert(OverlayEntry(
      builder: (BuildContext context) => const Text('I WILL display in the magnifier')));

  // Will display in the magnifier, since this entry was passed to show.
  final OverlayEntry displayInMagnifier = OverlayEntry(
      builder: (BuildContext context) =>
          const Text('I WILL display in the magnifier'));

  Overlay.of(context)
      .insert(displayInMagnifier);
  myMagnifierController.show(
      context: context,
      below: displayInMagnifier,
      builder: (BuildContext context) => const RawMagnifier(
            size: Size(100, 100),
          ));

  // By default, new entries will be placed over the top entry.
  Overlay.of(context).insert(OverlayEntry(
      builder: (BuildContext context) => const Text('I WILL NOT display in the magnifier')));

  Overlay.of(context).insert(
      below:
          myMagnifierController.overlayEntry, // Explicitly placed below the magnifier.
      OverlayEntry(
          builder: (BuildContext context) => const Text('I WILL display in the magnifier')));
}
```
{@end-tool}

To check if a magnifier is in the overlay, use [shown]. The [overlayEntry] field may be non-null even when the magnifier is not visible.

### shown
no setter
Whether the magnifier is currently being shown.

This is false when nothing is in the overlay, when the [animationController] is in the [AnimationStatus.dismissed] state, or when the [animationController] is animating out (i.e. in the [AnimationStatus.reverse] state).

It is true in the opposite cases, i.e. when the overlay is not empty, and either the [animationController] is null, in the [AnimationStatus.completed] state, or in the [AnimationStatus.forward] state.

## 实例方法

### hide

```dart
Future<void> hide({bool removeFromOverlay = true})
```

Schedules a hide of the magnifier.

If this [MagnifierController] has an [AnimationController], then [hide] reverses the animation controller and waits for the animation to complete. Then, if [removeFromOverlay] is true, remove the magnifier from the overlay.

In general, `removeFromOverlay` should be true, unless the magnifier needs to preserve states between shows / hides.

See also:

- [removeFromOverlay] which removes the [OverlayEntry] from the [Overlay] synchronously.

### removeFromOverlay

```dart
void removeFromOverlay()
```

Remove the [OverlayEntry] from the [Overlay].

This method removes the [OverlayEntry] synchronously, regardless of exit animation: this leads to abrupt removals of [OverlayEntry]s with animations.

To allow the [OverlayEntry] to play its exit animation, consider calling [hide] instead, with `removeFromOverlay` set to true, and optionally await the returned Future.

### show

```dart
Future<void> show({
  required BuildContext context,
  required WidgetBuilder builder,
  Widget? debugRequiredFor,
  OverlayEntry? below,
})
```

Displays the magnifier.

Returns a future that completes when the magnifier is fully shown, i.e. done with its entry animation.

To control what overlays are shown in the magnifier, use `below`. See [overlayEntry] for more details on how to utilize `below`.

If the magnifier already exists (i.e. [overlayEntry] != null), then [show] will replace the old overlay without playing an exit animation. Consider awaiting [hide] first, to animate from the old magnifier to the new one.

