---
title: DropdownMenuTheme
slug: DropdownMenuTheme-class
---

An inherited widget that defines the visual properties for [DropdownMenu]s in this widget's subtree.

Values specified here are used for [DropdownMenu] properties that are not given an explicit non-null value.

## 构造函数

### new

```dart
const DropdownMenuTheme({
  Key? key,
  required DropdownMenuThemeData data,
  required Widget child,
})
```

Creates a [DropdownMenuTheme] that controls visual parameters for descendant [DropdownMenu]s.

## 静态方法

### maybeOf

```dart
DropdownMenuThemeData? maybeOf(BuildContext context)
```

The data from the closest instance of this class that encloses the given context, if any.

Use this function if you want to allow situations where no [DropdownMenuTheme] is in scope. Prefer using [DropdownMenuTheme.of] in situations where a [DropdownMenuThemeData] is expected to be non-null.

If there is no [DropdownMenuTheme] in scope, then this function will return null.

Typical usage is as follows:

```dart
DropdownMenuThemeData? theme = DropdownMenuTheme.maybeOf(context);
if (theme == null) {
  // Do something else instead.
}
```

See also:

- [of], which will return [ThemeData.dropdownMenuTheme] if it doesn't find a [DropdownMenuTheme] ancestor, instead of returning null.

### of

```dart
DropdownMenuThemeData of(BuildContext context)
```

Retrieves the [DropdownMenuThemeData] from the closest ancestor [DropdownMenuTheme].

If there is no enclosing [DropdownMenuTheme] widget, then [ThemeData.dropdownMenuTheme] is used.

Typical usage is as follows:

```dart
DropdownMenuThemeData theme = DropdownMenuTheme.of(context);
```

See also:

- [maybeOf], which returns null if it doesn't find a [DropdownMenuTheme] ancestor.

## 实例属性

### data
Specifies the visual properties used by descendant [DropdownMenu] widgets.

