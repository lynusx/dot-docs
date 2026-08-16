---
title: FixedExtentScrollController
slug: FixedExtentScrollController-class
---

用于项大小相同的滚动视图的控制器（controller）。

与标准的 [ScrollController] 类似，但额外提供了便捷机制，可以读取并跳转到项索引，而不是原始的像素滚动偏移量。

另请参阅：

- [ListWheelScrollView]，一个由该控制器所控制、项大小固定的可滚动视图组件。
- [FixedExtentMetrics]，由 [ListWheelScrollView] 的 [ScrollNotification] 所暴露的 `metrics` 属性，可用于以推送方式监听当前项索引，而不必轮询 [FixedExtentScrollController]。

## 构造函数

### new

```dart
FixedExtentScrollController({
  int initialItem = 0,
  bool keepScrollOffset,
  String? debugLabel,
  ScrollControllerCallback? onAttach,
  ScrollControllerCallback? onDetach,
})
```

为项大小相同的可滚动组件创建滚动控制器。

[initialItem] 默认为零。

## 实例属性

### initialItem

首次创建滚动视图时显示的页面。

默认为零。

### selectedItem

无 setter
最靠近视口中心的当前选中项索引。

在某些情况下，该 [FixedExtentScrollController] 无法确定当前项。在以下情况下读取 [selectedItem] 会抛出 [AssertionError]：

1. 当前没有滚动视图正在使用此 [FixedExtentScrollController]。2. 有多个滚动视图在使用同一个 [FixedExtentScrollController]。

在访问 [selectedItem] 之前，可以用 [hasClients] 属性检查是否已附加滚动视图。

## 实例方法

### animateToItem

```dart
Future<void> animateToItem(
  int itemIndex, {
  required Duration duration,
  required Curve curve,
})
```

将受控滚动视图以动画方式滚动到指定的项索引。

动画持续给定的时长，并遵循给定的曲线。动画完成时，返回的 [Future] 会 resolve。

### jumpToItem

```dart
void jumpToItem(int itemIndex)
```

更改受控滚动视图中居中显示的项索引。

将项索引位置从当前值直接跳转到给定值，不带动画，也不检查新值是否在有效范围内。
