---
title: ExpansionPanel
slug: ExpansionPanel-class
---

A material expansion panel. It has a header and a body and can be either expanded or collapsed. The body of the panel is only visible when it is expanded.

Learn more about [ExpansionPanel] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=2aJZzRMziJc).

Expansion panels are only intended to be used as children for [ExpansionPanelList].

See [ExpansionPanelList] for a sample implementation.

See also:

- [ExpansionPanelList]
- <https://material.io/design/components/lists.html#types>

## 构造函数

### new

```dart
ExpansionPanel({
  required ExpansionPanelHeaderBuilder headerBuilder,
  required Widget body,
  bool isExpanded = false,
  bool canTapOnHeader = false,
  Color? backgroundColor,
  Color? splashColor,
  Color? highlightColor,
})
```

Creates an expansion panel to be used as a child for [ExpansionPanelList]. See [ExpansionPanelList] for an example on how to use this widget.

## 实例属性

### backgroundColor

Defines the background color of the panel.

Defaults to [ThemeData.cardColor].

### body

The body of the expansion panel that's displayed below the header.

This widget is visible only when the panel is expanded.

### canTapOnHeader

Whether tapping on the panel's header will expand/collapse it.

Defaults to false.

### headerBuilder

The widget builder that builds the expansion panels' header.

### highlightColor

Defines the highlight color of the panel if [canTapOnHeader] is true, or the highlight color of the expand/collapse IconButton if [canTapOnHeader] is false.

If this is null, then the icon button will use its default highlight color [ThemeData.highlightColor], and the panel will use its default highlight color [ThemeData.highlightColor] (if [canTapOnHeader] is true).

### isExpanded

Whether the panel is expanded.

Defaults to false.

### splashColor

Defines the splash color of the panel if [canTapOnHeader] is true, or the splash color of the expand/collapse IconButton if [canTapOnHeader] is false.

If [canTapOnHeader] is false, and [ThemeData.useMaterial3] is true, this field will be ignored, as [IconButton.splashColor] will be ignored, and you should use [highlightColor] instead.

If this is null, then the icon button will use its default splash color [ThemeData.splashColor], and the panel will use its default splash color [ThemeData.splashColor] (if [canTapOnHeader] is true).
