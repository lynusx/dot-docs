---
title: ExpansionTileTheme
slug: ExpansionTileTheme-class
---

Overrides the default [ExpansionTileTheme] of its [ExpansionTile] descendants.

See also:

- [ExpansionTileThemeData], which is used to configure this theme.
- [ThemeData.expansionTileTheme], which can be used to override the default [ExpansionTileTheme] for [ExpansionTile]s below the overall [Theme].

## 构造函数

### new

```dart
const ExpansionTileTheme({
  Key? key,
  required ExpansionTileThemeData data,
  required Widget child,
})
```

Applies the given theme [data] to [child].

## 静态方法

### of

```dart
ExpansionTileThemeData of(BuildContext context)
```

Retrieves the [ExpansionTileThemeData] from the closest ancestor [ExpansionTileTheme].

If there is no enclosing [ExpansionTileTheme] widget, then [ThemeData.expansionTileTheme] is used.

Typical usage is as follows:

```dart
ExpansionTileThemeData theme = ExpansionTileTheme.of(context);
```

## 实例属性

### data

Specifies color, alignment, and text style values for descendant [ExpansionTile] widgets.
