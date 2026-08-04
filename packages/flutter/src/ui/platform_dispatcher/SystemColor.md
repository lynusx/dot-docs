---
title: SystemColor
slug: SystemColor-class
---

A color specified in the operating system UI color palette.

As of the current release, system colors are supported on web only. To check if the current platform supports system colors, use the static [platformProvidesSystemColors] field. If the field is `false`, other functions in this class will throw [UnsupportedError].

This class is typically used in conjunction with [AccessibilityFeatures.highContrast]. In particular, on Windows, when a user enables high-contrast mode, they may also pick specific colors that should be used by application user interfaces. While it is common for applications to use custom color themes and design languages, in high-contrast mode it is recommended that widgets use system-specified colors to make content more legible for users.

The "light" system colors are available through [SystemColor.light], and the "dark" system colors are available through [SystemColor.dark].

Example:

```dart
import 'dart:ui';

Color getSystemAccentColor() {
  Color? systemAccentColor;
  if (SystemColor.platformProvidesSystemColors) {
    if (PlatformDispatcher.instance.platformBrightness == Brightness.light) {
      systemAccentColor = SystemColor.light.accentColor.value;
    } else {
      systemAccentColor = SystemColor.dark.accentColor.value;
    }
  }

  return systemAccentColor ?? const Color(0xFF007AFF);
}
```

See also:

- https://drafts.csswg.org/css-color/#css-system-colors
- https://developer.mozilla.org/en-US/docs/Web/CSS/system-color
- https://developer.mozilla.org/en-US/docs/Web/CSS/@media/forced-colors

## 构造函数

### new

```dart
const SystemColor({required String name, Color? value})
```

Creates an instance of a system color.

[name] is the name of the color. System colors provided by [SystemColorPalette], such as [SystemColorPalette.accentColor] and [SystemColorPalette.buttonText], use standard names defined by the [W3C CSS specification](https://drafts.csswg.org/css-color/#css-system-colors).

[value] is the color value, if this color name is supported, and null if it's unsupported.

## 静态属性

### dark
A palette of system colors for dark mode.

### light
A palette of system colors for light mode.

### platformProvidesSystemColors
no setter
Returns true if the current platform provides system colors.

As of the current release, system colors are supported on web only.

See also:

- [isSupported], which returns whether a specific color is supported.

## 实例属性

### isSupported
no setter
Returns true if the current platform provides the system color with the given [name].

See also:

- [platformProvidesSystemColors], which returns whether the current platform provides system colors.

### name
Standard system color name, as defined by W3C CSS specification.

System color names in Flutter are case-sensitive. This is so that color names can be easily used as [Map] keys. This is in contrast to CSS, where system color names are not case-sensitive. That is, specifying `background-color: aCcEnTcOlOr` is equivalent to specifying `background-color: AccentColor`.

See also:

- https://drafts.csswg.org/css-color/#css-system-colors

### value
The color value used for the color named [name], if supported.

If [isSupported] is false, the [value] is null. If [isSupported] is true, the [value] is not null.

