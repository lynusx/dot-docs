---
title: RenderOffstage
slug: RenderOffstage-class
---

Lays the child out as if it was in the tree, but without painting anything, without making the child available for hit testing, and without taking any room in the parent.

## 构造函数

### new

```dart
RenderOffstage({bool offstage = true, RenderBox? child})
```

Creates an offstage render object.

## 实例属性

### offstage
no setter
Whether the child is hidden from the rest of the tree.

If true, the child is laid out as if it was in the tree, but without painting anything, without making the child available for hit testing, and without taking any room in the parent.

If false, the child is included in the tree as normal.

