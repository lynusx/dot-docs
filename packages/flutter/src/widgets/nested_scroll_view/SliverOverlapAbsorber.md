---
title: SliverOverlapAbsorber
slug: SliverOverlapAbsorber-class
---

A sliver that wraps another, forcing its layout extent to be treated as overlap.

The difference between the overlap requested by the child `sliver` and the overlap reported by this widget, called the _absorbed overlap_, is reported to the [SliverOverlapAbsorberHandle], which is typically passed to a [SliverOverlapInjector].

See also:

- [NestedScrollView], whose documentation has sample code showing how to use this widget.

## 构造函数

### new

```dart
const SliverOverlapAbsorber({
  Key? key,
  required SliverOverlapAbsorberHandle handle,
  Widget? sliver,
})
```

Creates a sliver that absorbs overlap and reports it to a [SliverOverlapAbsorberHandle].

## 实例属性

### handle
The object in which the absorbed overlap is recorded.

A particular [SliverOverlapAbsorberHandle] can only be assigned to a single [SliverOverlapAbsorber] at a time.

