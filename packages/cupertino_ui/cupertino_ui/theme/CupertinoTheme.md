---
title: CupertinoTheme
slug: CupertinoTheme-class
---

Applies a visual styling theme to descendant Cupertino widgets.

Affects the color and text styles of Cupertino widgets whose styling are not overridden when constructing the respective widgets instances.

Descendant widgets can retrieve the current [CupertinoThemeData] by calling [CupertinoTheme.of]. An [InheritedWidget] dependency is created when an ancestor [CupertinoThemeData] is retrieved via [CupertinoTheme.of].

The [CupertinoTheme] widget implies an [IconTheme] widget, whose [IconTheme.data] has the same color as [CupertinoThemeData.primaryColor]

See also:

- [CupertinoThemeData], specifies the theme's visual styling.
- [CupertinoApp], which will automatically add a [CupertinoTheme] based on the value of [CupertinoApp.theme].
- [Theme], a Material theme which will automatically add a [CupertinoTheme] with a [CupertinoThemeData] derived from the Material [ThemeData].

## 构造函数

### new

```dart
const CupertinoTheme({
  super.key,
  required CupertinoThemeData data,
  required Widget child,
})
```

Creates a [CupertinoTheme] to change descendant Cupertino widgets' styling.

## 静态方法

### brightnessOf

```dart
Brightness brightnessOf(BuildContext context)
```

Retrieves the [Brightness] to use for descendant Cupertino widgets, based on the value of [CupertinoThemeData.brightness] in the given [context].

If no [CupertinoTheme] can be found in the given [context], or its `brightness` is null, it will fall back to [MediaQueryData.platformBrightness].

Throws an exception if no valid [CupertinoTheme] or [MediaQuery] widgets exist in the ancestry tree.

See also:

- [maybeBrightnessOf], which returns null if no valid [CupertinoTheme] or [MediaQuery] exists, instead of throwing.
- [CupertinoThemeData.brightness], the property takes precedence over [MediaQueryData.platformBrightness] for descendant Cupertino widgets.

### maybeBrightnessOf

```dart
Brightness? maybeBrightnessOf(BuildContext context)
```

Retrieves the [Brightness] to use for descendant Cupertino widgets, based on the value of [CupertinoThemeData.brightness] in the given [context].

If no [CupertinoTheme] can be found in the given [context], it will fall back to [MediaQueryData.platformBrightness].

Returns null if no valid [CupertinoTheme] or [MediaQuery] widgets exist in the ancestry tree.

See also:

- [CupertinoThemeData.brightness], the property takes precedence over [MediaQueryData.platformBrightness] for descendant Cupertino widgets.
- [brightnessOf], which throws if no valid [CupertinoTheme] or [MediaQuery] exists, instead of returning null.

### of

```dart
CupertinoThemeData of(BuildContext context)
```

Retrieves the [CupertinoThemeData] from the closest ancestor [CupertinoTheme] widget, or a default [CupertinoThemeData] if no [CupertinoTheme] ancestor exists.

Resolves all the colors defined in that [CupertinoThemeData] against the given [BuildContext] on a best-effort basis.

## 实例属性

### child

The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### data

The [CupertinoThemeData] styling for this theme.
