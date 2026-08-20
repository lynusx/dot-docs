---
title: TextMagnifier
slug: TextMagnifier-class
---

A [Magnifier] positioned by rules dictated by the native Android magnifier.

The positioning rules are based on [magnifierInfo], as follows:

- The loupe tracks the gesture's _x_ coordinate, clamping to the beginning and end of the currently editing line.

- The focal point never contains anything out of the bounds of the text field or other widget being magnified (the [MagnifierInfo.fieldBounds]).

- The focal point always remains aligned with the _y_ coordinate of the touch.

- The loupe always remains on the screen.

- When the line targeted by the touch's _y_ coordinate changes, the position is animated over [jumpBetweenLinesAnimationDuration].

This behavior was based on the Android 12 source code, where possible, and on eyeballing a Pixel 6 running Android 12 otherwise.

## 构造函数

### new

```dart
const TextMagnifier({
  super.key,
  required ValueNotifier<MagnifierInfo> magnifierInfo,
})
```

Creates a [TextMagnifier].

The [magnifierInfo] must be provided, and must be updated with new values as the user's touch changes.

## 静态属性

### adaptiveMagnifierConfiguration

A [TextMagnifierConfiguration] that returns a [CupertinoTextMagnifier] on iOS, [TextMagnifier] on Android, and null on all other platforms, and shows the editing handles only on iOS.

### jumpBetweenLinesAnimationDuration

The duration that the position is animated if [TextMagnifier] just switched between lines.

## 实例属性

### magnifierInfo

The current status of the user's touch.

As the value of the [magnifierInfo] changes, the position of the loupe is adjusted automatically, according to the rules described in the [TextMagnifier] class description.
