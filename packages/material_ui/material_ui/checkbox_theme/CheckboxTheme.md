---
title: CheckboxTheme
slug: CheckboxTheme-class
---

Applies a checkbox theme to descendant [Checkbox] widgets.

Descendant widgets obtain the current theme's [CheckboxTheme] object using [CheckboxTheme.of]. When a widget uses [CheckboxTheme.of], it is automatically rebuilt if the theme later changes.

A checkbox theme can be specified as part of the overall Material theme using [ThemeData.checkboxTheme].

See also:

- [CheckboxThemeData], which describes the actual configuration of a checkbox theme.

## 构造函数

### new

```dart
const CheckboxTheme({
  super.key,
  required CheckboxThemeData data,
  required super.child,
})
```

Constructs a checkbox theme that configures all descendant [Checkbox] widgets.

## 静态方法

### of

```dart
CheckboxThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [CheckboxTheme] ancestor. If there is no ancestor, it returns [ThemeData.checkboxTheme].

Typical usage is as follows:

```dart
CheckboxThemeData theme = CheckboxTheme.of(context);
```

## 实例属性

### data

The properties used for all descendant [Checkbox] widgets.
