---
title: BannerPainter
slug: BannerPainter-class
---

Paints a [Banner].

## 构造函数

### new

```dart
BannerPainter({
  required String message,
  required TextDirection textDirection,
  required BannerLocation location,
  required TextDirection layoutDirection,
  Color color = _kColor,
  TextStyle textStyle = _kTextStyle,
  BoxShadow shadow = _kShadow,
})
```

Creates a banner painter.

## 实例属性

### color
The color to paint behind the [message].

Defaults to a dark red.

### layoutDirection
The directionality of the layout.

This value is used to interpret the [location] of the banner.

See also:

- [textDirection], which controls the reading direction of the [message].

### location
Where to show the banner (e.g., the upper right corner).

### message
The message to show in the banner.

### shadow
The shadow properties for the banner.

Use a [BoxShadow] object to define the shadow's color, blur radius, and spread radius. These properties can be used to create different shadow effects.

### textDirection
The directionality of the text.

This value is used to disambiguate how to render bidirectional text. For example, if the message is an English phrase followed by a Hebrew phrase, in a [TextDirection.ltr] context the English phrase will be on the left and the Hebrew phrase to its right, while in a [TextDirection.rtl] context, the English phrase will be on the right and the Hebrew phrase on its left.

See also:

- [layoutDirection], which controls the interpretation of values in [location].

### textStyle
The text style to use for the [message].

Defaults to bold, white text.

## 实例方法

### dispose

```dart
void dispose()
```

Release resources held by this painter.

After calling this method, this object is no longer usable.

