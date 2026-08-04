---
title: SliverWithKeepAliveWidget
slug: SliverWithKeepAliveWidget-class
---

A base class for slivers that have [KeepAlive] children.

See also:

- [KeepAlive], which marks whether its child widget should be kept alive.
- [SliverChildBuilderDelegate] and [SliverChildListDelegate], slivers which make use of the keep alive functionality through the `addAutomaticKeepAlives` property.
- [SliverGrid] and [SliverList], two sliver widgets that are commonly wrapped with [KeepAlive] widgets to preserve their sliver child subtrees.

## 构造函数

### new

```dart
const SliverWithKeepAliveWidget({Key? key})
```

Initializes fields for subclasses.

