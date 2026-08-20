---
title: TooltipTheme
slug: TooltipTheme-class
---

Applies a tooltip theme to descendant [Tooltip] widgets.

A tooltip theme describes the values to use for [Tooltip] properties that are not given an explicit non-null value.

Descendant widgets obtain the ambient tooltip theme, a [TooltipThemeData], using [TooltipTheme.of].

<callout-box>

Here is an example of a tooltip theme that applies a blue foreground with non-rounded corners.

```dart
TooltipTheme(
  data: TooltipThemeData(
    decoration: BoxDecoration(
      color: Colors.blue.withValues(alpha: 0.9),
      borderRadius: BorderRadius.zero,
    ),
  ),
  child: Tooltip(
    message: 'Example tooltip',
    child: IconButton(
      iconSize: 36.0,
      icon: const Icon(Icons.touch_app),
      onPressed: () {},
    ),
  ),
)
```

</callout-box>

See also:

- [TooltipThemeData], which describes the actual configuration of a tooltip theme.
- [TooltipVisibility], which can be used to visually disable descendant [Tooltip]s.

## 构造函数

### new

```dart
const TooltipTheme({
  super.key,
  required TooltipThemeData data,
  required super.child,
})
```

Creates a tooltip theme that controls the configurations for [Tooltip].

## 静态方法

### of

```dart
TooltipThemeData of(BuildContext context)
```

Retrieves the [TooltipThemeData] from the closest ancestor [TooltipTheme].

The result comes from the closest [TooltipTheme] ancestor if any, and otherwise from [Theme.of] and [ThemeData.tooltipTheme].

When a widget uses this method, it is automatically rebuilt if the tooltip theme later changes, so that the changes can be applied.

Typical usage is as follows:

```dart
TooltipThemeData theme = TooltipTheme.of(context);
```

## 实例属性

### data

The properties for descendant [Tooltip] widgets.
