---
title: LayoutId
slug: LayoutId-class
---

用于在 [CustomMultiChildLayout] 中标识子组件的元数据。

[MultiChildLayoutDelegate.hasChild]、[MultiChildLayoutDelegate.layoutChild] 和 [MultiChildLayoutDelegate.positionChild] 方法会使用这些标识符。

## 构造函数

### new

```dart
LayoutId({Key? key, required Object id, required Widget child})
```

为一个子组件标记一个布局标识符。

## 实例属性

### id

表示该子组件身份的对象。

[id] 在 [CustomMultiChildLayout] 所管理的子组件中必须是唯一的。
