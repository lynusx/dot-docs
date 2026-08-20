---
title: CupertinoDynamicColor
slug: CupertinoDynamicColor-class
---

A [Color] subclass that represents a family of colors, and the correct effective color in the color family.

When used as a regular color, [CupertinoDynamicColor] is equivalent to the effective color (i.e. [CupertinoDynamicColor.value] will come from the effective color), which is determined by the [BuildContext] it is last resolved against. If it has never been resolved, the light, normal contrast, base elevation variant [CupertinoDynamicColor.color] will be the default effective color.

Sometimes manually resolving a [CupertinoDynamicColor] is not necessary, because the Cupertino Library provides built-in support for it.

### Using [CupertinoDynamicColor] in a Cupertino widget

When a Cupertino widget is provided with a [CupertinoDynamicColor], either directly in its constructor, or from an [InheritedWidget] it depends on (for example, [DefaultTextStyle]), the widget will automatically resolve the color using [CupertinoDynamicColor.resolve] against its own [BuildContext], on a best-effort basis.

<callout-box>

By default a [CupertinoButton] has no background color. The following sample code shows how to build a [CupertinoButton] that appears white in light mode, and changes automatically to black in dark mode.

```dart
CupertinoButton(
  // CupertinoDynamicColor works out of box in a CupertinoButton.
  color: const CupertinoDynamicColor.withBrightness(
    color: CupertinoColors.white,
    darkColor: CupertinoColors.black,
  ),
  onPressed: () { },
  child: child,
)
```

</callout-box>

### Using a [CupertinoDynamicColor] from a [CupertinoTheme]

When referring to a [CupertinoTheme] color, generally the color will already have adapted to the ambient [BuildContext], because [CupertinoTheme.of] implicitly resolves all the colors used in the retrieved [CupertinoThemeData], before returning it.

<callout-box>

The following code sample creates a [Container] with the `primaryColor` of the current theme. If `primaryColor` is a [CupertinoDynamicColor], the container will be adaptive, thanks to [CupertinoTheme.of]: it will switch to `primaryColor`'s dark variant once dark mode is turned on, and turns to primaryColor`'s high contrast variant when [MediaQueryData.highContrast] is requested in the ambient [MediaQuery], etc.

```dart
Container(
  // Container is not a Cupertino widget, but CupertinoTheme.of implicitly
  // resolves colors used in the retrieved CupertinoThemeData.
  color: CupertinoTheme.of(context).primaryColor,
)
```

</callout-box>

### Manually Resolving a [CupertinoDynamicColor]

When used to configure a non-Cupertino widget, or wrapped in an object opaque to the receiving Cupertino component, a [CupertinoDynamicColor] may need to be manually resolved using [CupertinoDynamicColor.resolve], before it can used to paint. For example, to use a custom [Border] in a [CupertinoNavigationBar], the colors used in the [Border] have to be resolved manually before being passed to [CupertinoNavigationBar]'s constructor.

<callout-box>

The following code samples demonstrate two cases where you have to manually resolve a [CupertinoDynamicColor].

```dart
CupertinoNavigationBar(
  // CupertinoNavigationBar does not know how to resolve colors used in
  // a Border class.
  border: Border(
    bottom: BorderSide(
      color: CupertinoDynamicColor.resolve(CupertinoColors.systemBlue, context),
    ),
  ),
)
```

```dart
Container(
  // Container is not a Cupertino widget.
  color: CupertinoDynamicColor.resolve(CupertinoColors.systemBlue, context),
)
```

</callout-box>

See also:

- [CupertinoUserInterfaceLevel], an [InheritedWidget] that may affect color resolution of a [CupertinoDynamicColor].
- [CupertinoTheme.of], a static method that retrieves the ambient [CupertinoThemeData], and then resolves [CupertinoDynamicColor]s used in the retrieved data.

## 构造函数

### new

```dart
const CupertinoDynamicColor({
  String? debugLabel,
  required Color color,
  required Color darkColor,
  required Color highContrastColor,
  required Color darkHighContrastColor,
  required Color elevatedColor,
  required Color darkElevatedColor,
  required Color highContrastElevatedColor,
  required Color darkHighContrastElevatedColor,
})
```

Creates an adaptive [Color] that changes its effective color based on the [BuildContext] given. The default effective color is [color].

### withBrightness

```dart
const CupertinoDynamicColor.withBrightness({
  String? debugLabel,
  required Color color,
  required Color darkColor,
})
```

Creates an adaptive [Color] that changes its effective color based on the given [BuildContext]'s brightness (from [MediaQueryData.platformBrightness] or [CupertinoThemeData.brightness]). The default effective color is [color].

### withBrightnessAndContrast

```dart
const CupertinoDynamicColor.withBrightnessAndContrast({
  String? debugLabel,
  required Color color,
  required Color darkColor,
  required Color highContrastColor,
  required Color darkHighContrastColor,
})
```

Creates an adaptive [Color] that changes its effective color based on the given [BuildContext]'s brightness (from [MediaQueryData.platformBrightness] or [CupertinoThemeData.brightness]) and accessibility contrast setting ([MediaQueryData.highContrast]). The default effective color is [color].

## 静态方法

### maybeResolve

```dart
Color? maybeResolve(Color? resolvable, BuildContext context)
```

Resolves the given [Color] by calling [resolveFrom].

If the given color is already a concrete [Color], it will be returned as is. If the given color is null, returns null. If the given color is a [CupertinoDynamicColor], but the given [BuildContext] lacks the dependencies required to the color resolution, the default trait value will be used ([Brightness.light] platform brightness, normal contrast, [CupertinoUserInterfaceLevelData.base] elevation level).

See also:

- [resolve], which is similar to this function, but returns a non-nullable value, and does not allow a null `resolvable` color.

### resolve

```dart
Color resolve(Color resolvable, BuildContext context)
```

Resolves the given [Color] by calling [resolveFrom].

If the given color is already a concrete [Color], it will be returned as is. If the given color is a [CupertinoDynamicColor], but the given [BuildContext] lacks the dependencies required to the color resolution, the default trait value will be used ([Brightness.light] platform brightness, normal contrast, [CupertinoUserInterfaceLevelData.base] elevation level).

See also:

- [maybeResolve], which is similar to this function, but will allow a null `resolvable` color.

## 实例属性

### color

The color to use when the [BuildContext] implies a combination of light mode, normal contrast, and base interface elevation.

In other words, this color will be the effective color of the [CupertinoDynamicColor] after it is resolved against a [BuildContext] that:

- has a [CupertinoTheme] whose [CupertinoThemeData.brightness] is [Brightness.light], or a [MediaQuery] whose [MediaQueryData.platformBrightness] is [Brightness.light].
- has a [MediaQuery] whose [MediaQueryData.highContrast] is `false`.
- has a [CupertinoUserInterfaceLevel] that indicates [CupertinoUserInterfaceLevelData.base].

### darkColor

The color to use when the [BuildContext] implies a combination of dark mode, normal contrast, and base interface elevation.

In other words, this color will be the effective color of the [CupertinoDynamicColor] after it is resolved against a [BuildContext] that:

- has a [CupertinoTheme] whose [CupertinoThemeData.brightness] is [Brightness.dark], or a [MediaQuery] whose [MediaQueryData.platformBrightness] is [Brightness.dark].
- has a [MediaQuery] whose [MediaQueryData.highContrast] is `false`.
- has a [CupertinoUserInterfaceLevel] that indicates [CupertinoUserInterfaceLevelData.base].

### darkElevatedColor

The color to use when the [BuildContext] implies a combination of dark mode, normal contrast, and elevated interface elevation.

In other words, this color will be the effective color of the [CupertinoDynamicColor] after it is resolved against a [BuildContext] that:

- has a [CupertinoTheme] whose [CupertinoThemeData.brightness] is [Brightness.dark], or a [MediaQuery] whose [MediaQueryData.platformBrightness] is [Brightness.dark].
- has a [MediaQuery] whose [MediaQueryData.highContrast] is `false`.
- has a [CupertinoUserInterfaceLevel] that indicates [CupertinoUserInterfaceLevelData.elevated].

### darkHighContrastColor

The color to use when the [BuildContext] implies a combination of dark mode, high contrast, and base interface elevation.

In other words, this color will be the effective color of the [CupertinoDynamicColor] after it is resolved against a [BuildContext] that:

- has a [CupertinoTheme] whose [CupertinoThemeData.brightness] is [Brightness.dark], or a [MediaQuery] whose [MediaQueryData.platformBrightness] is [Brightness.dark].
- has a [MediaQuery] whose [MediaQueryData.highContrast] is `true`.
- has a [CupertinoUserInterfaceLevel] that indicates [CupertinoUserInterfaceLevelData.base].

### darkHighContrastElevatedColor

The color to use when the [BuildContext] implies a combination of dark mode, high contrast, and elevated interface elevation.

In other words, this color will be the effective color of the [CupertinoDynamicColor] after it is resolved against a [BuildContext] that:

- has a [CupertinoTheme] whose [CupertinoThemeData.brightness] is [Brightness.dark], or a [MediaQuery] whose [MediaQueryData.platformBrightness] is [Brightness.dark].
- has a [MediaQuery] whose [MediaQueryData.highContrast] is `true`.
- has a [CupertinoUserInterfaceLevel] that indicates [CupertinoUserInterfaceLevelData.elevated].

### elevatedColor

The color to use when the [BuildContext] implies a combination of light mode, normal contrast, and elevated interface elevation.

In other words, this color will be the effective color of the [CupertinoDynamicColor] after it is resolved against a [BuildContext] that:

- has a [CupertinoTheme] whose [CupertinoThemeData.brightness] is [Brightness.light], or a [MediaQuery] whose [MediaQueryData.platformBrightness] is [Brightness.light].
- has a [MediaQuery] whose [MediaQueryData.highContrast] is `false`.
- has a [CupertinoUserInterfaceLevel] that indicates [CupertinoUserInterfaceLevelData.elevated].

### highContrastColor

The color to use when the [BuildContext] implies a combination of light mode, high contrast, and base interface elevation.

In other words, this color will be the effective color of the [CupertinoDynamicColor] after it is resolved against a [BuildContext] that:

- has a [CupertinoTheme] whose [CupertinoThemeData.brightness] is [Brightness.light], or a [MediaQuery] whose [MediaQueryData.platformBrightness] is [Brightness.light].
- has a [MediaQuery] whose [MediaQueryData.highContrast] is `true`.
- has a [CupertinoUserInterfaceLevel] that indicates [CupertinoUserInterfaceLevelData.base].

### highContrastElevatedColor

The color to use when the [BuildContext] implies a combination of light mode, high contrast, and elevated interface elevation.

In other words, this color will be the effective color of the [CupertinoDynamicColor] after it is resolved against a [BuildContext] that:

- has a [CupertinoTheme] whose [CupertinoThemeData.brightness] is [Brightness.light], or a [MediaQuery] whose [MediaQueryData.platformBrightness] is [Brightness.light].
- has a [MediaQuery] whose [MediaQueryData.highContrast] is `true`.
- has a [CupertinoUserInterfaceLevel] that indicates [CupertinoUserInterfaceLevelData.elevated].

## 实例方法

### resolveFrom

```dart
CupertinoDynamicColor resolveFrom(BuildContext context)
```

Resolves this [CupertinoDynamicColor] using the provided [BuildContext].

Calling this method will create a new [CupertinoDynamicColor] that is almost identical to this [CupertinoDynamicColor], except the effective color is changed to adapt to the given [BuildContext].

For example, if the given [BuildContext] indicates the widgets in the subtree should be displayed in dark mode (the surrounding [CupertinoTheme]'s [CupertinoThemeData.brightness] or [MediaQuery]'s [MediaQueryData.platformBrightness] is [Brightness.dark]), with a high accessibility contrast (the surrounding [MediaQuery]'s [MediaQueryData.highContrast] is `true`), and an elevated interface elevation (the surrounding [CupertinoUserInterfaceLevel]'s `data` is [CupertinoUserInterfaceLevelData.elevated]), the resolved [CupertinoDynamicColor] will be the same as this [CupertinoDynamicColor], except its effective color will be the `darkHighContrastElevatedColor` variant from the original [CupertinoDynamicColor].

Calling this function may create dependencies on the closest instance of some [InheritedWidget]s that enclose the given [BuildContext]. E.g., if [darkColor] is different from [color], this method will call [CupertinoTheme.maybeBrightnessOf] in an effort to determine the brightness. If [color] is different from [highContrastColor], this method will call [MediaQuery.maybeHighContrastOf] in an effort to determine the high contrast setting.

If any of the required dependencies are missing from the given context, the default value of that trait will be used ([Brightness.light] platform brightness, normal contrast, [CupertinoUserInterfaceLevelData.base] elevation level).
