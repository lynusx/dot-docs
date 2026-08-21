---
title: MergeableMaterial
slug: MergeableMaterial-class
---

显示一个 [MergeableMaterialItem] 子组件列表。该列表包含 [MaterialSlice] 项，这些项的边界要么与相邻项“合并”，要么被一个 [MaterialGap] 分隔开。[children] 沿给定的 [mainAxis] 排布，方式与 [ListBody] 的子组件相同。当子组件列表发生变化时，间隙会按需自动以动画方式打开或关闭。

要使此组件能够将其子组件列表与前一个列表相关联，每个子组件都必须指定一个 key。

当列表中新增一个间隙时，相邻项会以动画方式分开。同样，当移除一个间隙时，相邻项会重新聚拢到一起。

当新增或移除一个切片时，应用需要自行负责该切片过渡的动画，而间隙则会自动添加动画。

另请参阅：

- [Card]，一种不支持拆分与合并、但外观相同的 Material。

## 构造函数

### new

```dart
const MergeableMaterial({
  super.key,
  Axis mainAxis = Axis.vertical,
  double elevation = 2,
  bool hasDividers = false,
  List<MergeableMaterialItem> children = const <MergeableMaterialItem>[],
  Color? dividerColor,
})
```

创建一个可合并的 Material 项列表。

## 实例属性

### children

[MergeableMaterial] 的子组件。

### dividerColor

如果 [hasDividers] 为 true，定义分隔线使用的颜色。

如果 [dividerColor] 为 null，则使用 [DividerThemeData.color]。如果该值也为 null，则使用 [ThemeData.dividerColor]。

### elevation

放置所有 [Material] 切片的 z 坐标。

默认值为 2，是卡片适用的高度值。

### hasDividers

相连的 [MaterialSlice] 之间是否带有分隔线。

### mainAxis

主布局轴。
