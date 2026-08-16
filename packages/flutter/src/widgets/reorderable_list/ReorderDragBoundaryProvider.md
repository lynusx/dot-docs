---
title: ReorderDragBoundaryProvider
slug: ReorderDragBoundaryProvider-typedef
---

```dart
typedef ReorderDragBoundaryProvider =
    DragBoundaryDelegate<Rect>? Function(BuildContext context)
```

用于在拖放式重新排序过程中提供拖拽边界。

{@tool snippet}

```dart
DragBoundary(
 child: CustomScrollView(
   slivers: <Widget>[
     SliverReorderableList(
       itemBuilder: (BuildContext context, int index) {
         return ReorderableDragStartListener(
           key: ValueKey<int>(index),
           index: index,
           child: Text('$index'),
         );
       },
       dragBoundaryProvider: (BuildContext context) {
         return DragBoundary.forRectOf(context);
       },
       itemCount: 5,
       onReorderItem: (int fromIndex, int toIndex) {},
     ),
   ],
 )
)
```

{@end-tool}

另请参阅：

- [DragBoundary]：提供拖拽边界的组件。
