---
title: Draggable
slug: Draggable-class
---

一个可以拖拽到 [DragTarget] 的组件。

当某个可拖拽组件识别到某个拖拽手势开始时，它会显示一个 [feedback] 组件，该组件会跟随用户手指在屏幕上移动。如果用户在 [DragTarget] 之上抬起手指，该目标就会获得接受该可拖拽对象所携带的 [data] 的机会。

[ignoringFeedbackPointer] 默认为 true，这意味着 [feedback] 组件在命中测试期间会忽略指针。类似地，[ignoringFeedbackSemantics] 默认也为 true，[feedback] 在构建语义树时同样会忽略语义信息。

在多点触控设备上，由于设备可能同时接触多个指针，因此可以同时发生多个拖拽。要限制同时进行的拖拽数量，可以使用 [maxSimultaneousDrags] 属性。默认情况下允许同时进行的拖拽数量不受限制。

当没有拖拽正在进行时，本组件会显示 [child]。如果 [childWhenDragging] 不为 null，则当有一个或多个拖拽正在进行时，本组件会改为显示 [childWhenDragging]；否则本组件会一直显示 [child]。

{@youtube 560 315 https://www.youtube.com/watch?v=q4x2G_9-Mu0}

{@tool dartpad}
以下示例在一行中展示了一个 [Draggable] 组件和一个 [DragTarget]，演示了当你将该元素拖到目标上时，`acceptedData` 这个整数值会递增。

** See code in examples/api/lib/widgets/drag_target/draggable.0.dart **
{@end-tool}

另请参阅：

- [DragTarget]
- [LongPressDraggable]

## 构造函数

### new

```dart
const Draggable({
  Key? key,
  required Widget child,
  required Widget feedback,
  T? data,
  Axis? axis,
  Widget? childWhenDragging,
  Offset feedbackOffset = Offset.zero,
  DragAnchorStrategy dragAnchorStrategy = childDragAnchorStrategy,
  Axis? affinity,
  int? maxSimultaneousDrags,
  VoidCallback? onDragStarted,
  DragUpdateCallback? onDragUpdate,
  DraggableCanceledCallback? onDraggableCanceled,
  DragEndCallback? onDragEnd,
  VoidCallback? onDragCompleted,
  bool ignoringFeedbackSemantics = true,
  bool ignoringFeedbackPointer = true,
  bool rootOverlay = false,
  HitTestBehavior hitTestBehavior = HitTestBehavior.deferToChild,
  AllowedButtonsFilter? allowedButtonsFilter,
})
```

创建一个可以拖拽到 [DragTarget] 的组件。

如果 [maxSimultaneousDrags] 不为 null，则必须为非负数。

## 实例属性

### affinity

控制本组件如何与其他手势竞争以发起拖拽。

如果 affinity 为 null，本组件会在识别到按下手势后立即发起拖拽，而不考虑任何方向性。如果 affinity 为水平方向（或垂直方向），本组件则会与其他水平方向（或相应地，垂直方向）的手势竞争。

例如，如果本组件被放置在一个纵向可滚动的区域内，且 affinity 为水平方向，那么指针在垂直方向上的移动会产生滚动，而在水平方向上的移动会产生拖拽。反之，如果 affinity 为 null 或垂直方向，那么指针在任意方向上的移动都会产生拖拽而非滚动，因为该可拖拽组件作为更具体的组件，会在垂直方向手势的竞争中胜过 [Scrollable]。

关于拖拽事件开始之后本组件可被拖拽的方向，参见 [Draggable.axis]。

### allowedButtonsFilter

{@macro flutter.gestures.multidrag._allowedButtonsFilter}

### axis

如果指定了该值，则用于限制该可拖拽对象移动方向的 [Axis]。

当 axis 设为 [Axis.horizontal] 时，本组件只能水平拖拽。[Axis.vertical] 的行为与之类似。

默认情况下允许沿 [Axis.horizontal] 和 [Axis.vertical] 两个方向拖拽。

当该值为 null 时，也允许沿 [Axis.horizontal] 和 [Axis.vertical] 两个方向拖拽。

关于本组件为发起拖拽事件而竞争的手势方向，参见 [Draggable.affinity]。

### child

组件树中位于本组件之下的组件。

当没有拖拽正在进行时，本组件会显示 [child]。如果 [childWhenDragging] 不为 null，则当有一个或多个拖拽正在进行时，本组件会改为显示 [childWhenDragging]；否则本组件会一直显示 [child]。

当拖拽正在进行时，会在指针下方显示 [feedback] 组件。

关于如何限制多点触控设备上同时进行的拖拽数量，参见 [maxSimultaneousDrags]。

{@macro flutter.widgets.ProxyWidget.child}

### childWhenDragging

当有一个或多个拖拽正在进行时，用于替代 [child] 显示的组件。

如果该值为 null，则本组件将始终显示 [child]（因此在拖拽进行期间，拖拽源的外观不会发生变化）。

当拖拽正在进行时，会在指针下方显示 [feedback] 组件。

关于如何限制多点触控设备上同时进行的拖拽数量，参见 [maxSimultaneousDrags]。

### data

该可拖拽对象将要放下的数据。

### dragAnchorStrategy

该可拖拽对象被拖拽时，用于获取锚点偏移量的策略。

锚点偏移量指的是该可拖拽对象被拖拽时，用户手指与 [feedback] 组件之间的距离。

该属性的值是一个实现了 [DragAnchorStrategy] 的函数。有两个内置函数可供使用：

- [childDragAnchorStrategy]，将 feedback 锚定在原始子组件的位置显示。

- [pointerDragAnchorStrategy]，将 feedback 锚定在发起拖拽的触摸点位置显示。

默认值为 [childDragAnchorStrategy]。

### feedback

拖拽进行期间，在指针下方显示的组件。

关于拖拽进行期间，[Draggable] 自身所在位置显示的内容，参见 [child] 和 [childWhenDragging]。

### feedbackOffset

feedbackOffset 可用于设置命中测试目标点，以便查找拖拽目标。当 feedback 相对于 child 发生了变换时，这个属性尤其有用。

### hitTestBehavior

命中测试期间的行为方式。

默认值为 [HitTestBehavior.deferToChild]。

### ignoringFeedbackPointer

[feedback] 组件在命中测试期间是否被忽略。

无论本组件在命中测试期间是否被忽略，它在布局期间仍会占据空间，并在绘制期间可见。

默认值为 true。

### ignoringFeedbackSemantics

构建语义树时，是否忽略 [feedback] 组件的语义。

当 [feedback] 组件意在成为与 [child] 相同的对象时，该值应设为 false。在本组件上放置一个 [GlobalKey]，可以确保当该元素在 feedback 位置之间移入移出时，语义焦点仍保留在该元素上。

默认值为 true。

### maxSimultaneousDrags

支持同时进行的拖拽数量。

当该值为 null 时，不施加任何限制。如果你希望拖拽源一次只能拖拽一个项目，请将其设为 1。如果你希望阻止该可拖拽对象实际被拖拽，请将其设为 0。

如果你将该属性设为 1，可以考虑为 [childWhenDragging] 提供一个"空"组件，从而营造出 [child] 正在真正移动的错觉。

### onDragCompleted

当该可拖拽对象被放下并被某个 [DragTarget] 接受时调用。

即使本组件已从组件树中移除，该函数仍可能被调用。例如，如果在本组件从组件树中移除时某个拖拽正在进行，且该拖拽最终完成，此回调仍会被调用。因此，该回调的实现可能需要检查 [State.mounted]，以判断接收该回调的 state 是否仍在组件树中。

### onDragEnd

当该可拖拽对象被放下时调用。

放下时指针移动的速度和偏移量可在 [DraggableDetails] 中获取。`details` 中还包含该可拖拽对象的 [DragTarget] 是否接受了它这一信息。

只有当本组件仍挂载在组件树中时（即 [State.mounted] 为 true），才会调用此函数。

### onDragStarted

当该可拖拽对象开始被拖拽时调用。

### onDragUpdate

当该可拖拽对象被拖拽时调用。

只有当本组件仍挂载在组件树中（即 [State.mounted] 为 true），且本组件确实发生了移动时，才会调用此函数。

### onDraggableCanceled

当该可拖拽对象被放下但未被任何 [DragTarget] 接受时调用。

即使本组件已从组件树中移除，该函数仍可能被调用。例如，如果在本组件从组件树中移除时某个拖拽正在进行，且该拖拽最终被取消，此回调仍会被调用。因此，该回调的实现可能需要检查 [State.mounted]，以判断接收该回调的 state 是否仍在组件树中。

### rootOverlay

feedback 组件是否会被放置在根 [Overlay] 上。

当该值为 false 时，feedback 组件会被放置在最近的 [Overlay] 上。当该值为 true 时，[feedback] 组件会被放置在最远的（即根）[Overlay] 上。

默认值为 false。

## 实例方法

### createRecognizer

```dart
MultiDragGestureRecognizer createRecognizer(
  GestureMultiDragStartCallback onStart,
)
```

创建一个用于识别拖拽开始的手势识别器。

子类可以重写此函数，以自定义何时开始识别拖拽。
