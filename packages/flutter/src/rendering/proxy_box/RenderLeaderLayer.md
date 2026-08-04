---
title: RenderLeaderLayer
slug: RenderLeaderLayer-class
---

Provides an anchor for a [RenderFollowerLayer].

See also:

- [CompositedTransformTarget], the corresponding widget.
- [LeaderLayer], the layer that this render object creates.

## 构造函数

### new

```dart
RenderLeaderLayer({required LayerLink link, RenderBox? child})
```

Creates a render object that uses a [LeaderLayer].

## 实例属性

### link
no setter
The link object that connects this [RenderLeaderLayer] with one or more [RenderFollowerLayer]s.

The object must not be associated with another [RenderLeaderLayer] that is also being painted.

