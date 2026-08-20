---
title: SnackBarTheme
slug: SnackBarTheme-class
---

An inherited widget that defines the configuration for [SnackBar]s in this widget's subtree.

Values specified here are used for [SnackBar] properties that are not given an explicit non-null value.

## 构造函数

### new

```dart
const SnackBarTheme({
  super.key,
  required SnackBarThemeData data,
  required super.child,
})
```

Creates a snackbar theme that controls the configurations for [SnackBar]s in its widget subtree.

## 静态方法

### of

```dart
SnackBarThemeData of(BuildContext context)
```

The closest instance of this class's [data] value that encloses the given context.

If there is no ancestor, it returns [ThemeData.snackBarTheme]. Applications can assume that the returned value will not be null.

Typical usage is as follows:

```dart
SnackBarThemeData theme = SnackBarTheme.of(context);
```

## 实例属性

### data

The properties for descendant [SnackBar] widgets.
