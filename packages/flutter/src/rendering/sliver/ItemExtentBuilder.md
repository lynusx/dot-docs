---
title: ItemExtentBuilder
slug: ItemExtentBuilder-typedef
---

```dart
typedef ItemExtentBuilder =
    double? Function(int index, SliverLayoutDimensions dimensions)
```

调用此函数，根据条目的索引获取其尺寸（extent）。

如果被要求构建的条目索引超出了实际存在的范围，应返回 null。

由 [ListView.itemExtentBuilder] 和 [SliverVariedExtentList.itemExtentBuilder] 使用。
