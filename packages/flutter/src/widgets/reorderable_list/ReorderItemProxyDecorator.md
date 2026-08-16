---
title: ReorderItemProxyDecorator
slug: ReorderItemProxyDecorator-typedef
---

```dart
typedef ReorderItemProxyDecorator =
    Widget Function(Widget child, int index, Animation<double> animation)
```

用于在 [ReorderableList] 和 [SliverReorderableList] 中装饰正在拖拽的条目的构建器回调签名。

[child] 是正在被拖拽的条目，[index] 是该条目在列表中的位置。

拖拽操作拾取条目期间，[animation] 会从 0.0 正向驱动到 1.0；条目放下时，则会从 1.0 反向驱动回 0.0。可以借此为代理项的高度（elevation）或边框等属性添加动画效果。

返回值通常是用其他组件包裹后的 [child]。
