---
title: Dismissible
slug: Dismissible-class
---

一个可以通过朝指定 [direction] 拖动而被关闭（dismiss）的组件。

朝 [DismissDirection] 方向拖动或轻甩此组件会使子组件滑出可视区域。滑动动画结束后，如果 [resizeDuration] 不为 null，Dismissible 组件会在 [resizeDuration] 时间内将其高度（或宽度，取与关闭方向垂直的那个维度）动画收缩为零。

{@youtube 560 315 https://www.youtube.com/watch?v=iEMgjrfuc58}

{@tool dartpad}
此示例展示了如何使用 [Dismissible] 组件通过滑动手势移除列表项。向左或向右滑动任意一个列表项即可将其从 [ListView] 中移除。

** See code in examples/api/lib/widgets/dismissible/dismissible.0.dart **
{@end-tool}

可以使用背景（background）来实现"留痕"（leave-behind）交互方式。如果指定了背景，它会被堆叠在 Dismissible 子组件的下方，并在子组件移动时显露出来。

该组件会在其尺寸收缩为零后（如果 [resizeDuration] 不为 null）或在滑动动画结束后立即（如果 [resizeDuration] 为 null）调用 [onDismissed] 回调。如果 Dismissible 用作列表项，则必须拥有一个能将其与其他条目区分开的 key，并且其 [onDismissed] 回调必须将该条目从列表中移除。

## 构造函数

### new

```dart
const Dismissible({
  required Key? key,
  required Widget child,
  Widget? background,
  Widget? secondaryBackground,
  ConfirmDismissCallback? confirmDismiss,
  VoidCallback? onResize,
  DismissUpdateCallback? onUpdate,
  DismissDirectionCallback? onDismissed,
  DismissDirection direction = DismissDirection.horizontal,
  Duration? resizeDuration = const Duration(milliseconds: 300),
  Map<DismissDirection, double> dismissThresholds =
      const <DismissDirection, double>{},
  Duration movementDuration = const Duration(milliseconds: 200),
  double crossAxisEndOffset = 0.0,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  HitTestBehavior behavior = HitTestBehavior.opaque,
})
```

创建一个可以被关闭的组件。

[key] 参数是必需的，因为 [Dismissible] 通常用于列表中，并在被关闭时从列表中移除。如果没有 key，默认行为是根据组件在列表中的索引进行同步，这意味着被关闭条目之后的那一项会被同步为被关闭条目的状态。使用 key 可以使组件根据其 key 进行同步，从而避免这个问题。

## 实例属性

### background

一个堆叠在子组件下方的组件。如果同时指定了 secondaryBackground，则此组件仅在子组件被向下或向右拖动时才会显示。

### behavior

命中测试（hit test）期间的行为方式。

默认值为 [HitTestBehavior.opaque]。

### child

此组件在组件树中下方的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### confirmDismiss

让应用有机会确认或否决一次待定的关闭操作。

在返回的 future 完成之前，无法再次拖动该组件。

如果返回的 `Future<bool>` 结果为 true，则此组件将被关闭；否则它会移回原来的位置。

如果返回的 `Future<bool?>` 结果为 false 或 null，则不会运行 [onResize] 和 [onDismissed] 回调。

### crossAxisEndOffset

定义卡片被关闭后沿交叉轴方向的最终偏移量。

如果给定非零值，组件会根据该值的正负沿交叉方向移动。

### direction

该组件可被关闭的方向。

### dismissThresholds

条目需要被拖动多远才会被视为已关闭的偏移阈值。

以比例表示，例如默认值 0.4，表示条目需要朝某个方向拖动至少 40% 才会被视为已关闭。调用方可以为每个关闭方向分别定义不同的阈值。

轻甩（fling）操作会被视为等同于几乎拖动到 1.0，因此轻甩可以使条目越过任何小于 1.0 的阈值而被关闭。

将阈值设置为 1.0（或更大）会阻止沿给定 [DismissDirection] 方向的拖动，即使该方向本应被 [direction] 属性允许。

另请参阅：

- [direction]，用于控制条目可被关闭的方向。

### dragStartBehavior

决定拖动起始行为的处理方式。

如果设置为 [DragStartBehavior.start]，用于关闭 dismissible 组件的拖动手势将从该手势赢得竞技场（arena）的位置开始。如果设置为 [DragStartBehavior.down]，则会从首次检测到按下事件的位置开始。

一般而言，设置为 [DragStartBehavior.start] 会使拖动动画更流畅，而设置为 [DragStartBehavior.down] 会使拖动行为的响应感觉更灵敏一些。

默认情况下，拖动起始行为为 [DragStartBehavior.start]。

另请参阅：

- [DragGestureRecognizer.dragStartBehavior]，其中给出了不同行为方式的示例。

### movementDuration

定义卡片关闭动画，或在未被关闭时回到原位置的动画所持续的时间。

### onDismissed

当组件已被关闭，并且完成尺寸收缩后调用。

### onResize

当组件尺寸发生变化时调用（即在被关闭前收缩的过程中）。

### onUpdate

当可关闭组件被拖动时调用。

如果 [onUpdate] 不为 null，则每个指针事件都会触发该回调，以传递最新的拖动状态。例如，该回调可用于根据当前是否已达到关闭阈值来改变背景组件的颜色。

### resizeDuration

组件在调用 [onDismissed] 之前进行收缩所花费的时间。

如果为 null，组件将不会收缩，[onDismissed] 会在组件被关闭后立即调用。

### secondaryBackground

一个堆叠在子组件下方、并在子组件被向上或向左拖动时显露出来的组件。只有在同时指定了 background 时才可以指定此项。
