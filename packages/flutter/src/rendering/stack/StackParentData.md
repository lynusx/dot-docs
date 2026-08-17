---
title: StackParentData
slug: StackParentData-class
---

与 [RenderStack] 配合使用的父数据。

## 实例属性

### bottom

该子组件底边相对于层叠布局底部的内缩距离。

### height

该子组件的高度。

如果 top 和 bottom 均非 null，则忽略此属性。

### isPositioned

无 setter
此子组件是否被视为定位子组件。

如果 top、right、bottom 或 left 属性中任意一个非 null，该子组件即为定位子组件。定位子组件不参与决定层叠布局的尺寸，而是相对于层叠布局中的非定位子组件放置。

### left

该子组件左边相对于层叠布局左侧的内缩距离。

### rect

无 setter
以 RelativeRect 对象的形式获取或设置当前的值。

### right

该子组件右边相对于层叠布局右侧的内缩距离。

### top

该子组件顶边相对于层叠布局顶部的内缩距离。

### width

该子组件的宽度。

如果 left 和 right 均非 null，则忽略此属性。

## 实例方法

### positionedChildConstraints

```dart
BoxConstraints positionedChildConstraints(Size stackSize)
```

给定层叠布局的 [Size]，计算层叠布局算法将赋予该子组件的 [BoxConstraints]。

只应在该子组件的 [isPositioned] 为 true 时调用此方法。
