---
title: ToggleButtonsTheme
slug: ToggleButtonsTheme-class
---

An inherited widget that defines color and border parameters for [ToggleButtons] in this widget's subtree.

Values specified here are used for [ToggleButtons] properties that are not given an explicit non-null value.

## 构造函数

### new

```dart
const ToggleButtonsTheme({
  Key? key,
  required ToggleButtonsThemeData data,
  required Widget child,
})
```

Creates a toggle buttons theme that controls the color and border parameters for [ToggleButtons].

## 静态方法

### of

```dart
ToggleButtonsThemeData of(BuildContext context)
```

Retrieves the [ToggleButtonsThemeData] from the closest ancestor [ToggleButtonsTheme].

If there is no enclosing [ToggleButtonsTheme] widget, then [ThemeData.toggleButtonsTheme] is used.

Typical usage is as follows:

```dart
ToggleButtonsThemeData theme = ToggleButtonsTheme.of(context);
```

## 实例属性

### data

Specifies the color and border values for descendant [ToggleButtons] widgets.
