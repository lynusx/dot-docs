---
title: SelectableRegionSelectionStatusScope
slug: SelectableRegionSelectionStatusScope-class
---

当 [SelectableRegion] 或 [SelectionArea] 下的选区正在变化或已完成时，通知其监听器。

使用 [SelectableRegionSelectionStatusScope.maybeOf] 获取某个 [SelectableRegion] 下类型为 [SelectableRegionSelectionStatus] 的 [ValueListenable]。即使 [SelectableRegionSelectionStatus] 的值未发生变化，其监听器也会被调用。

## 静态方法

### maybeOf

```dart
ValueListenable<SelectableRegionSelectionStatus>? maybeOf(
  BuildContext context,
)
```

包裹给定 context 的最近一个此类实例。

如果没有外层的 [SelectableRegion] 或 [SelectionArea] 组件，则返回 null。

调用此方法会在 [context] 中最近的 [SelectableRegionSelectionStatusScope]（如果存在）上建立依赖关系。

## 实例属性

### selectionStatusNotifier

跟踪所属 [SelectableRegion] 的 [SelectableRegionSelectionStatus] 更新情况。

即使 [SelectableRegionSelectionStatus] 的值未发生变化，监听器也会被调用。此 [SelectableRegion] 下的选区仍有可能已经改变。
