---
title: MergeableMaterialItem
slug: MergeableMaterialItem-class
---

[MaterialSlice] 和 [MaterialGap] 的基类型。

所有 [MergeableMaterialItem] 对象都需要一个 [LocalKey]。

## 构造函数

### new

```dart
const MergeableMaterialItem(LocalKey key)
```

抽象 const 构造函数。此构造函数使子类能够提供 const 构造函数，以便在 const 表达式中使用。

## 实例属性

### key

此列表项的 key。

该 key 用于在各帧之间匹配可合并 Material 的各个部分，从而即使在切片被添加或移除时，也能正确维护状态。
