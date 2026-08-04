---
title: FlowPaintingContext
slug: FlowPaintingContext-class
---

A context in which a [FlowDelegate] paints.

Provides information about the current size of the container and the children and a mechanism for painting children.

See also:

- [FlowDelegate]
- [Flow]
- [RenderFlow]

## 实例属性

### childCount
no setter
The number of children available to paint.

### size
no setter
The size of the container in which the children can be painted.

## 实例方法

### getChildSize

```dart
Size? getChildSize(int i)
```

The size of the [i]th child.

If [i] is negative or exceeds [childCount], returns null.

### paintChild

```dart
void paintChild(int i, {Matrix4 transform, double opacity = 1.0})
```

Paint the [i]th child using the given transform.

The child will be painted in a coordinate system that concatenates the container's coordinate system with the given transform. The origin of the parent's coordinate system is the upper left corner of the parent, with x increasing rightward and y increasing downward.

The container will clip the children to its bounds.

