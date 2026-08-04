---
title: SystemUiOverlayStyle
slug: SystemUiOverlayStyle-class
---

Specifies a preference for the style of the system overlays.

Used by [AppBar.systemOverlayStyle] for declaratively setting the style of the system overlays, and by [SystemChrome.setSystemUIOverlayStyle] for imperatively setting the style of the system overlays.

## 构造函数

### new

```dart
const SystemUiOverlayStyle({
  Color? systemNavigationBarColor,
  Color? systemNavigationBarDividerColor,
  Brightness? systemNavigationBarIconBrightness,
  bool? systemNavigationBarContrastEnforced,
  Color? statusBarColor,
  Brightness? statusBarBrightness,
  Brightness? statusBarIconBrightness,
  bool? systemStatusBarContrastEnforced,
})
```

Creates a new [SystemUiOverlayStyle].

## 静态属性

### dark
System overlays should be drawn with a dark color. Intended for applications with a light background.

### light
System overlays should be drawn with a light color. Intended for applications with a dark background.

## 实例属性

### statusBarBrightness
The brightness of top status bar.

Only honored in iOS.

### statusBarColor
The color of top status bar.

Only honored in Android version M and greater.

### statusBarIconBrightness
The brightness of the top status bar icons.

Only honored in Android version M and greater.

### systemNavigationBarColor
The color of the system bottom navigation bar.

Only honored in Android versions O and greater.

### systemNavigationBarContrastEnforced
Overrides the contrast enforcement when setting a transparent navigation bar.

When setting a transparent navigation bar in SDK 29+, or Android 10 and up, a translucent body scrim may be applied behind the button navigation bar to ensure contrast with buttons and the background of the application.

SDK 28-, or Android P and lower, will not apply this body scrim.

Setting this to false overrides the default body scrim.

See also:

- [SystemUiOverlayStyle.systemNavigationBarColor], which is overridden when transparent to enforce this contrast policy.

### systemNavigationBarDividerColor
The color of the divider between the system's bottom navigation bar and the app's content.

Only honored in Android versions P and greater.

### systemNavigationBarIconBrightness
The brightness of the system navigation bar icons.

Only honored in Android versions O and greater. When set to [Brightness.light], the system navigation bar icons are light. When set to [Brightness.dark], the system navigation bar icons are dark.

### systemStatusBarContrastEnforced
Overrides the contrast enforcement when setting a transparent status bar.

When setting a transparent status bar in SDK 29+, or Android 10 and up, a translucent body scrim may be applied to ensure contrast with icons and the background of the application.

SDK 28-, or Android P and lower, will not apply this body scrim.

Setting this to false overrides the default body scrim.

See also:

- [SystemUiOverlayStyle.statusBarColor], which is overridden when transparent to enforce this contrast policy.

## 实例方法

### copyWith

```dart
SystemUiOverlayStyle copyWith({
  Color? systemNavigationBarColor,
  Color? systemNavigationBarDividerColor,
  bool? systemNavigationBarContrastEnforced,
  Color? statusBarColor,
  Brightness? statusBarBrightness,
  Brightness? statusBarIconBrightness,
  bool? systemStatusBarContrastEnforced,
  Brightness? systemNavigationBarIconBrightness,
})
```

Creates a copy of this theme with the given fields replaced with new values.

