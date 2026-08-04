---
title: RenderEditablePainter
slug: RenderEditablePainter-class
---

An interface that paints within a [RenderEditable]'s bounds, above or beneath its text content.

This painter is typically used for painting auxiliary content that depends on text layout metrics (for instance, for painting carets and text highlight blocks). It can paint independently from its [RenderEditable], allowing it to repaint without triggering a repaint on the entire [RenderEditable] stack when only auxiliary content changes (e.g. a blinking cursor) are present. It will be scheduled to repaint when:

- It's assigned to a new [RenderEditable] (replacing a prior [RenderEditablePainter]) and the [shouldRepaint] method returns true.
- Any of the [RenderEditable]s it is attached to repaints.
- The [notifyListeners] method is called, which typically happens when the painter's attributes change.

See also:

- [RenderEditable.foregroundPainter], which takes a [RenderEditablePainter] and sets it as the foreground painter of the [RenderEditable].
- [RenderEditable.painter], which takes a [RenderEditablePainter] and sets it as the background painter of the [RenderEditable].
- [CustomPainter], a similar class which paints within a [RenderCustomPaint].

## 实例方法

### paint

```dart
void paint(Canvas canvas, Size size, RenderEditable renderEditable)
```

Paints within the bounds of a [RenderEditable].

The given [Canvas] has the same coordinate space as the [RenderEditable], which may be different from the coordinate space the [RenderEditable]'s [TextPainter] uses, when the text moves inside the [RenderEditable].

Paint operations performed outside of the region defined by the [canvas]'s origin and the [size] parameter may get clipped, when [RenderEditable]'s [RenderEditable.clipBehavior] is not [Clip.none].

### shouldRepaint

```dart
bool shouldRepaint(RenderEditablePainter? oldDelegate)
```

Determines whether repaint is needed when a new [RenderEditablePainter] is provided to a [RenderEditable].

If the new instance represents different information than the old instance, then the method should return true, otherwise it should return false. When [oldDelegate] is null, this method should always return true unless the new painter initially does not paint anything.

If the method returns false, then the [paint] call might be optimized away. However, the [paint] method will get called whenever the [RenderEditable]s it attaches to repaint, even if [shouldRepaint] returns false.

