---
title: TabAlignment
slug: TabAlignment-enum
---

Defines how tabs are aligned horizontally in a [TabBar].

See also:

- [TabBar], which displays a row of tabs.
- [TabBarView], which displays a widget for the currently selected tab.
- [TabBar.tabAlignment], which defines the horizontal alignment of the tabs within the [TabBar].

## 枚举值

### start

If [TabBar.isScrollable] is true, tabs are aligned to the start of the [TabBar]. Otherwise throws an exception.

It is not recommended to set [TabAlignment.start] when [ThemeData.useMaterial3] is false.

### startOffset

If [TabBar.isScrollable] is true, tabs are aligned to the start of the [TabBar] with an offset of 52.0 pixels. Otherwise throws an exception.

It is not recommended to set [TabAlignment.startOffset] when [ThemeData.useMaterial3] is false.

### fill

If [TabBar.isScrollable] is false, tabs are stretched to fill the [TabBar]. Otherwise throws an exception.

### center

Tabs are aligned to the center of the [TabBar].
