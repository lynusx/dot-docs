---
title: TabPageSelector
slug: TabPageSelector-class
---

Uses [TabPageSelectorIndicator] to display a row of small circular indicators, one per tab.

Learn more about [TabPageSelector] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=Q628ue9Cq7U).

The selected tab's indicator is highlighted. Often used in conjunction with a [TabBarView].

If a [TabController] is not provided, then there must be a [DefaultTabController] ancestor.

## 构造函数

### new

```dart
const TabPageSelector({
  super.key,
  TabController? controller,
  double indicatorSize = 12.0,
  Color? color,
  Color? selectedColor,
  BorderStyle? borderStyle,
})
```

Creates a compact widget that indicates which tab has been selected.

## 实例属性

### borderStyle

The indicator circle's border style.

Defaults to [BorderStyle.solid] if value is not specified.

### color

The indicator circle's fill color for unselected pages.

If this parameter is null, then the indicator is filled with [Colors.transparent].

### controller

This widget's selection and animation state.

If [TabController] is not provided, then the value of [DefaultTabController.of] will be used.

### indicatorSize

The indicator circle's diameter (the default value is 12.0).

### selectedColor

The indicator circle's fill color for selected pages and border color for all indicator circles.

If this parameter is null, then the indicator is filled with the theme's [ColorScheme.secondary].
