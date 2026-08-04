---
title: Banner
slug: Banner-class
---

Displays a diagonal message above the corner of another widget.

Useful for showing the execution mode of an app (e.g., that asserts are enabled.)

See also:

- [CheckedModeBanner], which the [WidgetsApp] widget includes by default in debug mode, to show a banner that says "DEBUG".

## 构造函数

### new

```dart
const Banner({
  Key? key,
  Widget? child,
  required String message,
  TextDirection? textDirection,
  required BannerLocation location,
  TextDirection? layoutDirection,
  Color color = _kColor,
  TextStyle textStyle = _kTextStyle,
  BoxShadow shadow = _kShadow,
})
```

Creates a banner.

## 实例属性

### child
The widget to show behind the banner.

{@macro flutter.widgets.ProxyWidget.child}

### color
The color of the banner.

### layoutDirection
The directionality of the layout.

This is used to resolve the [location] values.

Defaults to the ambient [Directionality], if any.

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

This is used to disambiguate how to render bidirectional text. For example, if the message is an English phrase followed by a Hebrew phrase, in a [TextDirection.ltr] context the English phrase will be on the left and the Hebrew phrase to its right, while in a [TextDirection.rtl] context, the English phrase will be on the right and the Hebrew phrase on its left.

Defaults to the ambient [Directionality], if any.

See also:

- [layoutDirection], which controls the interpretation of the [location].

### textStyle
The style of the text shown on the banner.

