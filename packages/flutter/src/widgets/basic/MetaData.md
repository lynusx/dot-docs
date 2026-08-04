---
title: MetaData
slug: MetaData-class
---

Holds opaque meta data in the render tree.

Useful for decorating the render tree with information that will be consumed later. For example, you could store information in the render tree that will be used when the user interacts with the render tree but has no visual impact prior to the interaction.

## 构造函数

### new

```dart
const MetaData({
  Key? key,
  dynamic metaData,
  HitTestBehavior behavior = HitTestBehavior.deferToChild,
  Widget? child,
})
```

Creates a widget that hold opaque meta data.

The [behavior] argument defaults to [HitTestBehavior.deferToChild].

## 实例属性

### behavior
How to behave during hit testing.

### metaData
Opaque meta data ignored by the render tree.

