---
title: NoDefaultCupertinoThemeData
slug: NoDefaultCupertinoThemeData-class
---

Styling specifications for a cupertino theme without default values for unspecified properties.

Unlike [CupertinoThemeData] instances of this class do not return default values for properties that have been left unspecified in the constructor. Instead, unspecified properties will return null. This is used by Material's [ThemeData.cupertinoOverrideTheme].

See also:

- [CupertinoThemeData], which uses reasonable default values for unspecified theme properties.

## 构造函数

### new

```dart
const NoDefaultCupertinoThemeData({
  Brightness? brightness,
  Color? primaryColor,
  Color? primaryContrastingColor,
  CupertinoTextThemeData? textTheme,
  Color? barBackgroundColor,
  Color? scaffoldBackgroundColor,
  Color? selectionHandleColor,
  bool? applyThemeToAll,
})
```

Creates a [NoDefaultCupertinoThemeData] styling specification.

Unspecified properties default to null.

## 实例属性

### applyThemeToAll

Flag to apply this theme to all descendant Cupertino widgets.

Certain Cupertino widgets previously didn't use theming, matching past versions of iOS. For example, [CupertinoSwitch]s always used [CupertinoColors.systemGreen] when active.

Today, however, these widgets can indeed be themed on iOS. Moreover on macOS, the accent color is reflected in these widgets. Turning this flag on ensures that descendant Cupertino widgets will be themed accordingly.

This flag currently applies to the following widgets:

- [CupertinoSwitch] & [Switch.adaptive]

Defaults to false.

### barBackgroundColor

Background color of the top nav bar and bottom tab bar.

Defaults to a light gray in light mode, or a dark translucent gray color in dark mode.

### brightness

The brightness override for Cupertino descendants.

Defaults to null. If a non-null [Brightness] is specified, the value will take precedence over the ambient [MediaQueryData.platformBrightness], when determining the brightness of descendant Cupertino widgets.

If coming from a Material [Theme] and unspecified, [brightness] will be derived from the Material [ThemeData]'s [brightness].

See also:

- [MaterialBasedCupertinoThemeData], a [CupertinoThemeData] that defers [brightness] to its Material [Theme] parent if it's unspecified.

- [CupertinoTheme.brightnessOf], a method used to retrieve the overall [Brightness] from a [BuildContext], for Cupertino widgets.

### primaryColor

A color used on interactive elements of the theme.

This color is generally used on text and icons in buttons and tappable elements. Defaults to [CupertinoColors.activeBlue].

If coming from a Material [Theme] and unspecified, [primaryColor] will be derived from the Material [ThemeData]'s `colorScheme.primary`. However, in iOS styling, the [primaryColor] is more sparsely used than in Material Design where the [primaryColor] can appear on non-interactive surfaces like the [AppBar] background, [TextField] borders etc.

See also:

- [MaterialBasedCupertinoThemeData], a [CupertinoThemeData] that defers [primaryColor] to its Material [Theme] parent if it's unspecified.

### primaryContrastingColor

A color that must be easy to see when rendered on a [primaryColor] background.

For example, this color is used for a [CupertinoButton]'s text and icons when the button's background is [primaryColor].

If coming from a Material [Theme] and unspecified, [primaryContrastingColor] will be derived from the Material [ThemeData]'s `colorScheme.onPrimary`.

See also:

- [MaterialBasedCupertinoThemeData], a [CupertinoThemeData] that defers [primaryContrastingColor] to its Material [Theme] parent if it's unspecified.

### scaffoldBackgroundColor

Background color of the scaffold.

Defaults to [CupertinoColors.systemBackground].

### selectionHandleColor

The color of the selection handles on the text field.

Defaults to [CupertinoColors.systemBlue].

### textTheme

Text styles used by Cupertino widgets.

Derived from [primaryColor] if unspecified.

## 实例方法

### copyWith

```dart
NoDefaultCupertinoThemeData copyWith({
  Brightness? brightness,
  Color? primaryColor,
  Color? primaryContrastingColor,
  CupertinoTextThemeData? textTheme,
  Color? barBackgroundColor,
  Color? scaffoldBackgroundColor,
  Color? selectionHandleColor,
  bool? applyThemeToAll,
})
```

Creates a copy of the theme data with specified attributes overridden.

Only the current instance's specified attributes are copied instead of derived values. For instance, if the current [textTheme] is implied from the current [primaryColor] because it was not specified, copying with a different [primaryColor] will also change the copy's implied [textTheme].

### noDefault

```dart
NoDefaultCupertinoThemeData noDefault()
```

Returns an instance of the theme data whose property getters only return the construction time specifications with no derived values.

Used in Material themes to let unspecified properties fallback to Material theme properties instead of iOS defaults.

### resolveFrom

```dart
NoDefaultCupertinoThemeData resolveFrom(BuildContext context)
```

Returns a new theme data with all its colors resolved against the given [BuildContext].

Called by [CupertinoTheme.of] to resolve colors defined in the retrieved [CupertinoThemeData].
