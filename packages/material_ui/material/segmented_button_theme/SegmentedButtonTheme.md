---
title: SegmentedButtonTheme
slug: SegmentedButtonTheme-class
---

An inherited widget that defines the visual properties for [SegmentedButton]s in this widget's subtree.

Values specified here are used for [SegmentedButton] properties that are not given an explicit non-null value.

## 构造函数

### new

```dart
const SegmentedButtonTheme({
  Key? key,
  required SegmentedButtonThemeData data,
  required Widget child,
})
```

Creates a [SegmentedButtonTheme] that controls visual parameters for descendent [SegmentedButton]s.

## 静态方法

### maybeOf

```dart
SegmentedButtonThemeData? maybeOf(BuildContext context)
```

The data from the closest instance of this class that encloses the given context, if any.

Use this function if you want to allow situations where no [SegmentedButtonTheme] is in scope. Prefer using [SegmentedButtonTheme.of] in situations where a [SegmentedButtonThemeData] is expected to be non-null.

If there is no [SegmentedButtonTheme] in scope, then this function will return null.

Typical usage is as follows:

```dart
SegmentedButtonThemeData? theme = SegmentedButtonTheme.maybeOf(context);
if (theme == null) {
  // Do something else instead.
}
```

See also:

- [of], which will return [ThemeData.segmentedButtonTheme] if it doesn't find a [SegmentedButtonTheme] ancestor, instead of returning null.

### of

```dart
SegmentedButtonThemeData of(BuildContext context)
```

The [data] from the closest instance of this class that encloses the given context.

If there is no [SegmentedButtonTheme] in scope, this will return [ThemeData.segmentedButtonTheme] from the ambient [Theme].

Typical usage is as follows:

```dart
SegmentedButtonThemeData theme = SegmentedButtonTheme.of(context);
```

See also:

- [maybeOf], which returns null if it doesn't find a [SegmentedButtonTheme] ancestor.

## 实例属性

### data

Specifies the visual properties used by descendant [SegmentedButton] widgets.
