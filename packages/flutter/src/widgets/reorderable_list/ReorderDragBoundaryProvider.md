---
title: ReorderDragBoundaryProvider
slug: ReorderDragBoundaryProvider-typedef
---

```dart
typedef ReorderDragBoundaryProvider =
    DragBoundaryDelegate<Rect>? Function(BuildContext context)
```

Used to provide drag boundaries during drag-and-drop reordering.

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

See also:
- [DragBoundary], a widget that provides drag boundaries.

