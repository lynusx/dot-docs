---
title: BottomNavigationBarLandscapeLayout
slug: BottomNavigationBarLandscapeLayout-enum
---

Refines the layout of a [BottomNavigationBar] when the enclosing [MediaQueryData.orientation] is [Orientation.landscape].

## 枚举值

### spread

If the enclosing [MediaQueryData.orientation] is [Orientation.landscape] then the navigation bar's items are evenly spaced and spread out across the available width. Each item's label and icon are arranged in a column.

### centered

If the enclosing [MediaQueryData.orientation] is [Orientation.landscape] then the navigation bar's items are evenly spaced in a row but only consume as much width as they would in portrait orientation. The row of items is centered within the available width. Each item's label and icon are arranged in a column.

### linear

If the enclosing [MediaQueryData.orientation] is [Orientation.landscape] then the navigation bar's items are evenly spaced and each item's icon and label are lined up in a row instead of a column.
