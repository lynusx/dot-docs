---
title: DatePickerTheme
slug: DatePickerTheme-class
---

An inherited widget that defines the visual properties for [DatePickerDialog]s in this widget's subtree.

Values specified here are used for [DatePickerDialog] properties that are not given an explicit non-null value.

## 构造函数

### new

```dart
const DatePickerTheme({
  super.key,
  required DatePickerThemeData data,
  required super.child,
})
```

Creates a [DatePickerTheme] that controls visual parameters for descendant [DatePickerDialog]s.

## 静态方法

### defaults

```dart
DatePickerThemeData defaults(BuildContext context)
```

A DatePickerThemeData used as the default properties for date pickers.

This is only used for properties not already specified in the ambient [DatePickerTheme.of].

See also:

- [of], which will return the data from [ThemeData.datePickerTheme] if it doesn't find a [DatePickerTheme] ancestor, instead of returning null.
- [maybeOf], which returns null if it doesn't find a [DatePickerTheme] ancestor.

### maybeOf

```dart
DatePickerThemeData? maybeOf(BuildContext context)
```

The data from the closest instance of this class that encloses the given context, if any.

Use this function if you want to allow situations where no [DatePickerTheme] is in scope. Prefer using [DatePickerTheme.of] in situations where a [DatePickerThemeData] is expected to be non-null.

If there is no [DatePickerTheme] in scope, then this function will return null.

Typical usage is as follows:

```dart
DatePickerThemeData? theme = DatePickerTheme.maybeOf(context);
if (theme == null) {
  // Do something else instead.
}
```

See also:

- [of], which will return the data from [ThemeData.datePickerTheme] if it doesn't find a [DatePickerTheme] ancestor, instead of returning null.
- [defaults], which will return the default properties used when no other [DatePickerTheme] has been provided.

### of

```dart
DatePickerThemeData of(BuildContext context)
```

The [data] from the closest instance of this class that encloses the given context.

If there is no [DatePickerTheme] in scope, this will return [ThemeData.datePickerTheme] from the ambient [Theme].

Typical usage is as follows:

```dart
DatePickerThemeData theme = DatePickerTheme.of(context);
```

See also:

- [maybeOf], which returns null if it doesn't find a [DatePickerTheme] ancestor.
- [defaults], which will return the default properties used when no other [DatePickerTheme] has been provided.

## 实例属性

### data

Specifies the visual properties used by descendant [DatePickerDialog] widgets.
