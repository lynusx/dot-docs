---
title: DragTargetBuilder
slug: DragTargetBuilder-typedef
---

```dart
typedef DragTargetBuilder<T> =
    Widget Function(
      BuildContext context,
      List<T?> candidateData,
      List<dynamic> rejectedData,
    )
```

用于构建 [DragTarget] 子组件的构建器签名。

`candidateData` 参数包含悬停在此 [DragTarget] 上方、且已通过 [DragTarget.onWillAcceptWithDetails] 的拖动数据列表。`rejectedData` 参数包含悬停在此 [DragTarget] 上方、但不会被该 [DragTarget] 接受的拖动数据列表。

由 [DragTarget.builder] 使用。
