---
title: RenderSliverOverlapInjector
slug: RenderSliverOverlapInjector-class
---

A sliver that has a sliver geometry based on the values stored in a [SliverOverlapAbsorberHandle].

The [RenderSliverOverlapAbsorber] must be an earlier descendant of a common ancestor [RenderViewport] (probably a [RenderNestedScrollViewViewport]), so that it will always be laid out before the [RenderSliverOverlapInjector] during a particular frame.

## 构造函数

### new

```dart
RenderSliverOverlapInjector({required SliverOverlapAbsorberHandle handle})
```

Creates a sliver that is as tall as the value of the given [handle]'s extent.

## 实例属性

### handle
no setter
The object that specifies how wide to make the gap injected by this render object.

This should be a handle owned by a [RenderSliverOverlapAbsorber] and a [RenderNestedScrollViewViewport].

