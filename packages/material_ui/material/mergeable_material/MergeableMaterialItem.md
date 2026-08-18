---
title: MergeableMaterialItem
slug: MergeableMaterialItem-class
---

The base type for [MaterialSlice] and [MaterialGap].

All [MergeableMaterialItem] objects need a [LocalKey].

## 构造函数

### new

```dart
const MergeableMaterialItem(LocalKey key)
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### key

The key for this item of the list.

The key is used to match parts of the mergeable material from frame to frame so that state is maintained appropriately even as slices are added or removed.
