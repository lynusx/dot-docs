---
title: BottomNavigationBarLandscapeLayout
slug: BottomNavigationBarLandscapeLayout-enum
---

当外层的 [MediaQueryData.orientation] 为 [Orientation.landscape] 时，细化 [BottomNavigationBar] 的布局方式。

## 枚举值

### spread

如果外层的 [MediaQueryData.orientation] 为 [Orientation.landscape]，则导航栏的条目会均匀分布并铺满可用宽度。每个条目的标签和图标以列的形式排列。

### centered

如果外层的 [MediaQueryData.orientation] 为 [Orientation.landscape]，则导航栏的条目会在一行内均匀分布，但只占用与纵向方向下相同的宽度。这一行条目在可用宽度内居中显示。每个条目的标签和图标以列的形式排列。

### linear

如果外层的 [MediaQueryData.orientation] 为 [Orientation.landscape]，则导航栏的条目会均匀分布，且每个条目的图标和标签以行而非列的形式对齐。
