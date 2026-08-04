---
title: DraggableScrollableController
slug: DraggableScrollableController-class
---

Controls a [DraggableScrollableSheet].

Draggable scrollable controllers are typically stored as member variables in [State] objects and are reused in each [State.build]. Controllers can only be used to control one sheet at a time. A controller can be reused with a new sheet if the previous sheet has been disposed.

The controller's methods cannot be used until after the controller has been passed into a [DraggableScrollableSheet] and the sheet has run initState.

A [DraggableScrollableController] is a [Listenable]. It notifies its listeners whenever an attached sheet changes sizes. It does not notify its listeners when a sheet is first attached or when an attached sheet's parameters change without affecting the sheet's current size. It does not fire when [pixels] changes without [size] changing. For example, if the constraints provided to an attached sheet change.

## 构造函数

### new

```dart
DraggableScrollableController()
```

Creates a controller for [DraggableScrollableSheet].

## 实例属性

### isAttached
no setter
Returns Whether any [DraggableScrollableController] objects have attached themselves to the [DraggableScrollableSheet].

If this is false, then members that interact with the [ScrollPosition], such as [sizeToPixels], [size], [animateTo], and [jumpTo], must not be called.

### pixels
no setter
Get the current pixel height of the attached sheet.

### size
no setter
Get the current size (as a fraction of the parent height) of the attached sheet.

## 实例方法

### animateTo

```dart
Future<void> animateTo(
  double size, {
  required Duration duration,
  required Curve curve,
})
```

Animates the attached sheet from its current size to the given [size], a fractional value of the parent container's height.

Any active sheet animation is canceled. If the sheet's internal scrollable is currently animating (e.g. responding to a user fling), that animation is canceled as well.

An animation will be interrupted whenever the user attempts to scroll manually, whenever another activity is started, or when the sheet hits its max or min size (e.g. if you animate to 1 but the max size is .8, the animation will stop playing when it reaches .8).

The duration must not be zero. To jump to a particular value without an animation, use [jumpTo].

The sheet will not snap after calling [animateTo] even if [DraggableScrollableSheet.snap] is true. Snapping only occurs after user drags.

When calling [animateTo] in widget tests, `await`ing the returned [Future] may cause the test to hang and timeout. Instead, use [WidgetTester.pumpAndSettle].

### jumpTo

```dart
void jumpTo(double size)
```

Jumps the attached sheet from its current size to the given [size], a fractional value of the parent container's height.

If [size] is outside of a the attached sheet's min or max child size, [jumpTo] will jump the sheet to the nearest valid size instead.

Any active sheet animation is canceled. If the sheet's inner scrollable is currently animating (e.g. responding to a user fling), that animation is canceled as well.

The sheet will not snap after calling [jumpTo] even if [DraggableScrollableSheet.snap] is true. Snapping only occurs after user drags.

### pixelsToSize

```dart
double pixelsToSize(double pixels)
```

Convert a sheet's pixel height to size (fractional value of parent container height).

### reset

```dart
void reset()
```

Reset the attached sheet to its initial size (see: [DraggableScrollableSheet.initialChildSize]).

### sizeToPixels

```dart
double sizeToPixels(double size)
```

Convert a sheet's size (fractional value of parent container height) to pixels.

