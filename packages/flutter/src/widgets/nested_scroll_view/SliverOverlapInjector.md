---
title: SliverOverlapInjector
slug: SliverOverlapInjector-class
---

A sliver that has a sliver geometry based on the values stored in a [SliverOverlapAbsorberHandle].

The [SliverOverlapAbsorber] must be an earlier descendant of a common ancestor [Viewport], so that it will always be laid out before the [SliverOverlapInjector] during a particular frame.

See also:

- [NestedScrollView], which uses a [SliverOverlapAbsorber] to align its children, and which shows sample usage for this class.

## 构造函数

### new

```dart
const SliverOverlapInjector({
  Key? key,
  required SliverOverlapAbsorberHandle handle,
  Widget? sliver,
})
```

Creates a sliver that is as tall as the value of the given [handle]'s layout extent.

## 实例属性

### handle
The handle to the [SliverOverlapAbsorber] that is feeding this injector.

This should be a handle owned by a [SliverOverlapAbsorber] and a [NestedScrollViewViewport].

