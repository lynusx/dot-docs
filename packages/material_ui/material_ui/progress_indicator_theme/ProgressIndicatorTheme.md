---
title: ProgressIndicatorTheme
slug: ProgressIndicatorTheme-class
---

An inherited widget that defines the configuration for [ProgressIndicator]s in this widget's subtree.

Values specified here are used for [ProgressIndicator] properties that are not given an explicit non-null value.

<callout-box>

Here is an example of a progress indicator theme that applies a red indicator color.

```dart
const ProgressIndicatorTheme(
  data: ProgressIndicatorThemeData(
    color: Colors.red,
  ),
  child: LinearProgressIndicator()
)
```

</callout-box>

## 构造函数

### new

```dart
const ProgressIndicatorTheme({
  super.key,
  required ProgressIndicatorThemeData data,
  required super.child,
})
```

Creates a theme that controls the configurations for [ProgressIndicator] widgets.

## 静态方法

### of

```dart
ProgressIndicatorThemeData of(BuildContext context)
```

Returns the [data] from the closest [ProgressIndicatorTheme] ancestor. If there is no ancestor, it returns [ThemeData.progressIndicatorTheme].

Typical usage is as follows:

```dart
ProgressIndicatorThemeData theme = ProgressIndicatorTheme.of(context);
```

## 实例属性

### data

The properties for descendant [ProgressIndicator] widgets.
