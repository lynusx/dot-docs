---
title: DividerTheme
slug: DividerTheme-class
---

An inherited widget that defines the configuration for [Divider]s, [VerticalDivider]s, dividers between [ListTile]s, and dividers between rows in [DataTable]s in this widget's subtree.

## 构造函数

### new

```dart
const DividerTheme({
  Key? key,
  required DividerThemeData data,
  required Widget child,
})
```

Creates a divider theme that controls the configurations for [Divider]s, [VerticalDivider]s, dividers between [ListTile]s, and dividers between rows in [DataTable]s in its widget subtree.

## 静态方法

### of

```dart
DividerThemeData of(BuildContext context)
```

The closest instance of this class's [data] value that encloses the given context.

If there is no ancestor, it returns [ThemeData.dividerTheme]. Applications can assume that the returned value will not be null.

Typical usage is as follows:

```dart
DividerThemeData theme = DividerTheme.of(context);
```

## 实例属性

### data

The properties for descendant [Divider]s, [VerticalDivider]s, dividers between [ListTile]s, and dividers between rows in [DataTable]s.
