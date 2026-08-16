---
title: DragBoundaryDelegate
slug: DragBoundaryDelegate-class
---

用于定义某个指定形状在边界内拖拽算法的接口。

另请参阅：

- [DragBoundary]，一个为其后代提供 [DragBoundaryDelegate] 的 [InheritedWidget]。

`T` 是一个定义被拖拽形状的数据类。例如，当在边界内拖拽一个矩形时，`T` 应当是 `Rect`。

## 实例方法

### isWithinBoundary

```dart
bool isWithinBoundary(T draggedObject)
```

返回指定的被拖拽对象是否位于边界之内。

### nearestPositionWithinBoundary

```dart
T nearestPositionWithinBoundary(T draggedObject)
```

以最短距离将给定的被拖拽对象完全移动到边界内之后，返回该对象。

如果该边界无法容纳被拖拽对象，则会抛出异常。
