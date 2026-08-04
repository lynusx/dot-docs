---
title: RenderSliverOffstage
slug: RenderSliverOffstage-class
---

Lays the sliver child out as if it was in the tree, but without painting anything, without making the sliver child available for hit testing, and without taking any room in the parent.

## 构造函数

### new

```dart
RenderSliverOffstage({bool offstage = true, RenderSliver? sliver})
```

Creates an offstage render object.

## 实例属性

### offstage
no setter
Whether the sliver child is hidden from the rest of the tree.

If true, the sliver child is laid out as if it was in the tree, but without painting anything, without making the sliver child available for hit testing, and without taking any room in the parent.

If false, the sliver child is included in the tree as normal.

