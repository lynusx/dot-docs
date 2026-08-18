---
title: CupertinoMagnifier
slug: CupertinoMagnifier-class
---

A [RawMagnifier] used for magnifying text in cases where a user's finger may be blocking the point of interest, like a selection handle.

{@tool dartpad}
This sample demonstrates how to use [CupertinoMagnifier].

** See code in examples/api/lib/cupertino/magnifier/cupertino_magnifier.0.dart **
{@end-tool}

[CupertinoMagnifier] is a wrapper around [RawMagnifier] that handles styling and transitions.

{@macro flutter.widgets.magnifier.intro}

See also:

- [RawMagnifier], the backing implementation.
- [CupertinoTextMagnifier], a widget that positions [CupertinoMagnifier] based on [MagnifierInfo].
- [MagnifierController], the controller for this magnifier.

## 构造函数

### new

```dart
const CupertinoMagnifier({
  Key? key,
  Size size = kDefaultSize,
  BorderRadius borderRadius = const BorderRadius.all(
    Radius.elliptical(60, 50),
  ),
  Offset additionalFocalPointOffset = Offset.zero,
  List<BoxShadow> shadows = const <BoxShadow>[
    BoxShadow(
      color: Color.fromARGB(25, 0, 0, 0),
      blurRadius: 11,
      spreadRadius: 0.2,
      blurStyle: BlurStyle.outer,
    ),
  ],
  Clip clipBehavior = Clip.none,
  BorderSide borderSide = const BorderSide(
    color: Color.fromARGB(255, 0, 124, 255),
    width: 2.0,
  ),
  Animation<double>? inOutAnimation,
  double magnificationScale = 1.0,
})
```

Creates a [RawMagnifier] in the Cupertino style.

The default constructor parameters and constants were eyeballed on an iPhone 16 iOS v18.1.

## 静态属性

### kDefaultSize

The default size of the magnifier.

This is public so that positioners can choose to depend on it, although it is overridable.

### kMagnifierAboveFocalPoint

The vertical offset that the magnifier is along the Y axis above the focal point.

## 实例属性

### additionalFocalPointOffset

Any additional focal point offset, applied over the regular focal point offset defined in [kMagnifierAboveFocalPoint].

### borderRadius

The border radius of this magnifier.

The magnifier's shape is a [RoundedRectangleBorder] with this radius.

### borderSide

The border, or "rim", of this magnifier.

This border is drawn on a [RoundedRectangleBorder] with radius [borderRadius], and increases the [size] of the magnifier by the [BorderSide.width].

### clipBehavior

Whether and how to clip the [shadows] that render inside the loupe.

Defaults to [Clip.none], which is useful if the shadow will not paint where the magnified image appears, or if doing so is intentional (e.g. to blur the edges of the magnified image).

The default configuration of [CupertinoMagnifier] does not render inside the loupe (the shadows are not offset and use [BlurStyle.outer]).

Other values (e.g. [Clip.hardEdge]) are recommended when the [shadows] have an offset.

See the discussion at [shadows].

### inOutAnimation

This [RawMagnifier]'s controller.

Since [CupertinoMagnifier] has no knowledge of shown / hidden state, this animation should be driven by an external actor.

### magnificationScale

The magnification scale for the magnifier.

Defaults to 1.0, which indicates that the magnifier does not apply any magnification.

### shadows

A list of shadows cast by the [Magnifier].

If the shadows use a [BlurStyle] that paints inside the shape, or if they are offset, then a [clipBehavior] that enables clipping (such as [Clip.hardEdge]) is recommended, otherwise the shadow will occlude the magnifier (the shadow is drawn above the magnifier so as to not be included in the magnified image).

A shadow that uses [BlurStyle.outer] and is not offset does not need clipping.

By default, the [shadows] are not offset and use [BlurStyle.outer], and correspondingly the default [clipBehavior] is [Clip.none].

### size

The size of this magnifier.

The size does not include the [borderSide] or [shadows].
