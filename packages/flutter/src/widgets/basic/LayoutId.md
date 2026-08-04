---
title: LayoutId
slug: LayoutId-class
---

Metadata for identifying children in a [CustomMultiChildLayout].

The [MultiChildLayoutDelegate.hasChild], [MultiChildLayoutDelegate.layoutChild], and [MultiChildLayoutDelegate.positionChild] methods use these identifiers.

## 构造函数

### new

```dart
LayoutId({Key? key, required Object id, required Widget child})
```

Marks a child with a layout identifier.

## 实例属性

### id
An object representing the identity of this child.

The [id] needs to be unique among the children that the [CustomMultiChildLayout] manages.

