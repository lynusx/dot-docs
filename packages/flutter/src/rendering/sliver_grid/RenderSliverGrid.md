---
title: RenderSliverGrid
slug: RenderSliverGrid-class
---

A sliver that places multiple box children in a two dimensional arrangement.

[RenderSliverGrid] places its children in arbitrary positions determined by [gridDelegate]. Each child is forced to have the size specified by the [gridDelegate].

See also:

- [RenderSliverList], which places its children in a linear array.
- [RenderSliverFixedExtentList], which places its children in a linear array with a fixed extent in the main axis.

## 构造函数

### new

```dart
RenderSliverGrid({
  required RenderSliverBoxChildManager childManager,
  required SliverGridDelegate gridDelegate,
})
```

Creates a sliver that contains multiple box children that whose size and position are determined by a delegate.

## 实例属性

### gridDelegate
no setter
The delegate that controls the size and position of the children.

