---
title: FloatingActionButtonTheme
slug: FloatingActionButtonTheme-class
---

An inherited widget that defines the configuration for [FloatingActionButton]s in this widget's subtree.

Values specified here are used for [FloatingActionButton] properties that are not given an explicit non-null value.

## 构造函数

### new

```dart
const FloatingActionButtonTheme({
  Key? key,
  required FloatingActionButtonThemeData data,
  required Widget child,
})
```

Creates a floating action button theme that controls the configurations for [FloatingActionButton]s in its widget subtree.

## 静态方法

### of

```dart
FloatingActionButtonThemeData of(BuildContext context)
```

The closest instance of this class's [data] value that encloses the given context.

If there is no ancestor, it returns [ThemeData.floatingActionButtonTheme]. Applications can assume that the returned value will not be null.

Typical usage is as follows:

```dart
FloatingActionButtonThemeData theme = FloatingActionButtonTheme.of(context);
```

## 实例属性

### data

The properties for descendant [FloatingActionButton] widgets.
