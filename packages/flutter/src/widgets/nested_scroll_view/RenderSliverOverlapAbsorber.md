---
title: RenderSliverOverlapAbsorber
slug: RenderSliverOverlapAbsorber-class
---

A sliver that wraps another, forcing its layout extent to be treated as overlap.

The difference between the overlap requested by the child `sliver` and the overlap reported by this widget, called the _absorbed overlap_, is reported to the [SliverOverlapAbsorberHandle], which is typically passed to a [RenderSliverOverlapInjector].

## 构造函数

### new

```dart
RenderSliverOverlapAbsorber({
  required SliverOverlapAbsorberHandle handle,
  RenderSliver? sliver,
})
```

Create a sliver that absorbs overlap and reports it to a [SliverOverlapAbsorberHandle].

The [sliver] must be a [RenderSliver].

## 实例属性

### handle
no setter
The object in which the absorbed overlap is recorded.

A particular [SliverOverlapAbsorberHandle] can only be assigned to a single [RenderSliverOverlapAbsorber] at a time.

