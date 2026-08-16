---
title: InteractiveViewer
slug: InteractiveViewer-class
---

一个使其 child 能够进行平移和缩放交互的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=zrn7V3bMJvg}

用户可以通过拖拽来平移、通过双指捏合来缩放子组件，从而对其进行变换。

默认情况下，InteractiveViewer 会使用 [Clip.hardEdge] 裁剪其子组件。要阻止这种行为，可以考虑将 [clipBehavior] 设为 [Clip.none]。当 [clipBehavior] 为 [Clip.none] 时，InteractiveViewer 可能会在屏幕原本区域之外绘制内容——例如当子组件被放大而尺寸增大时。但是，它不会在其原本区域之外接收手势。为避免出现 InteractiveViewer 无法接收手势的死区，请不要设置 [clipBehavior]，或确保 InteractiveViewer 组件的尺寸就是应当可交互的区域尺寸。

另请参阅：

- [Flutter Gallery 的变换演示](https://github.com/flutter/gallery/blob/main/lib/demos/reference/transformations_demo.dart)，其中包含 InteractiveViewer 的使用示例。
- [flutter-go 演示](https://github.com/justinmc/flutter-go)，其中包含针对所有屏幕尺寸和子组件尺寸都适用的 InteractiveViewer 子组件健壮定位方案。
- [Lazy Flutter 性能专场](https://www.youtube.com/watch?v=qax_nOpgz7E)，其中展示了如何使用 InteractiveViewer 配合 builder 构造函数，高性能地查看大量组件中的一个子集。

{@tool dartpad}
此示例展示了一个可以被平移和缩放的简单 Container。

** See code in examples/api/lib/widgets/interactive_viewer/interactive_viewer.0.dart **
{@end-tool}

## 构造函数

### new

```dart
InteractiveViewer({
  Key? key,
  Clip clipBehavior = Clip.hardEdge,
  PanAxis panAxis = PanAxis.free,
  EdgeInsets boundaryMargin = EdgeInsets.zero,
  bool constrained = true,
  double maxScale = 2.5,
  double minScale = 0.8,
  double interactionEndFrictionCoefficient = _kDrag,
  GestureScaleEndCallback? onInteractionEnd,
  GestureScaleStartCallback? onInteractionStart,
  GestureScaleUpdateCallback? onInteractionUpdate,
  bool panEnabled = true,
  bool scaleEnabled = true,
  double scaleFactor = kDefaultMouseScrollToScaleFactor,
  TransformationController? transformationController,
  Alignment? alignment,
  bool trackpadScrollCausesScale = false,
  required Widget? child,
})
```

创建一个 InteractiveViewer。

### builder

```dart
InteractiveViewer.builder({
  Key? key,
  Clip clipBehavior = Clip.hardEdge,
  PanAxis panAxis = PanAxis.free,
  EdgeInsets boundaryMargin = EdgeInsets.zero,
  double maxScale = 2.5,
  double minScale = 0.8,
  double interactionEndFrictionCoefficient = _kDrag,
  GestureScaleEndCallback? onInteractionEnd,
  GestureScaleStartCallback? onInteractionStart,
  GestureScaleUpdateCallback? onInteractionUpdate,
  bool panEnabled = true,
  bool scaleEnabled = true,
  double scaleFactor = 200.0,
  TransformationController? transformationController,
  Alignment? alignment,
  bool trackpadScrollCausesScale = false,
  required InteractiveViewerWidgetBuilder? builder,
})
```

为一个按需创建的子组件创建一个 InteractiveViewer。

可用于渲染一个会随当前变换而变化的子组件。

有关如何使用它来优化大型子组件的示例，请参阅 [builder] 属性的文档。

## 静态方法

### getAxisAlignedBoundingBox

```dart
Quad getAxisAlignedBoundingBox(Quad quad)
```

给定一个四边形，返回其轴对齐包围盒。

### getNearestPointInside

```dart
Vector3 getNearestPointInside(Vector3 point, Quad quad)
```

获取给定 Quad 内部（含边界）距离给定 Vector3 最近的点。

### getNearestPointOnLine

```dart
Vector3 getNearestPointOnLine(Vector3 point, Vector3 l1, Vector3 l2)
```

返回给定线段上距离给定点最近的点。

### pointIsInside

```dart
bool pointIsInside(Vector3 point, Quad quad)
```

当且仅当该点位于 Quad 所给出的矩形内部（含边界）时，返回 true。算法来自 https://math.stackexchange.com/a/190373。

## 实例属性

### alignment

子组件原点相对于该盒子尺寸的对齐方式。

### boundaryMargin

子组件可见边界的边距。

任何会导致视口能够看到边界之外内容的变换，都会在边界处被阻止。这些边界不会随场景的其余部分一起旋转，因此它们始终与视口对齐。

要完全不产生边界，可传入无限大的 [EdgeInsets]，例如 `EdgeInsets.all(double.infinity)`。

任何一条边都不能为 NaN。

默认值为 [EdgeInsets.zero]，此时边界与 [child] 的尺寸和位置完全一致。

### builder

构建该组件的子组件。

与 [InteractiveViewer.builder] 构造函数配合传入。否则，必须直接传入 [child] 参数，此时该属性为 null。

{@tool dartpad}
此示例展示了如何使用 builder 来创建一个 [Table]，其单元格内容仅在可见时才会被构建。为便于说明，单元格的构建和移除都会记录到控制台中。

** See code in examples/api/lib/widgets/interactive_viewer/interactive_viewer.builder.0.dart **
{@end-tool}

另请参阅：

- [ListView.builder]，采用了类似的模式。

### child

由 InteractiveViewer 进行变换的子 [Widget]。

如果使用了 [InteractiveViewer.builder] 构造函数，则此属性为 null，否则为必需项。

### clipBehavior

如果设为 [Clip.none]，子组件可能会延伸超出 InteractiveViewer 的尺寸，但在这些区域中它不会接收手势。使用 [Clip.none] 时，请确保 InteractiveViewer 的尺寸符合预期。

默认值为 [Clip.hardEdge]。

### constrained

部件树中此位置的常规尺寸约束是否应用于子组件。

如果设为 false，子组件将获得无限约束。当子组件需要比 InteractiveViewer 更大时，这通常很有用。

例如，对于一个比视口更大、但可以通过平移来显示最初处于屏幕之外部分的子组件，必须将 [constrained] 设为 false，才能让它正确地确定自身尺寸。如果 [constrained] 为 true，而子组件只能将自身尺寸限制在视口范围内，那么最初位于视口之外的区域将无法接收用户交互事件。如果发现子组件的某些区域无法响应用户手势，请确保 [constrained] 为 false，并且子组件的尺寸设置正确。

默认值为 true。

{@tool dartpad}
此示例展示了如何创建一个可平移的表格。由于该表格比整个屏幕还大，因此必须将 [constrained] 设为 false，才能使其按完整尺寸绘制。表格中超出屏幕尺寸的部分随后可以通过平移显示出来。

** See code in examples/api/lib/widgets/interactive_viewer/interactive_viewer.constrained.0.dart **
{@end-tool}

### interactionEndFrictionCoefficient

改变手势结束后的减速行为。

默认值为 0.0000135。

必须是大于零的有限数。

### maxScale

允许的最大缩放比例。

缩放比例会被限制在该值与 [minScale] 之间（含边界值）。

默认值为 2.5。

必须大于零且大于 [minScale]。

### minScale

允许的最小缩放比例。

缩放比例会被限制在该值与 [maxScale] 之间（含边界值）。

缩放比例还会受到 [boundaryMargin] 的影响。如果某个缩放比例会导致查看范围超出边界，则该比例将不被允许。默认情况下，boundaryMargin 为 EdgeInsets.zero，因此在大多数情况下，若不先增大 boundaryMargin，将无法缩放到低于 1.0 的比例。

默认值为 0.8。

必须是大于零且小于 [maxScale] 的有限数。

### onInteractionEnd

当用户在该组件上结束一次平移或缩放手势时调用。

调用此方法时，[TransformationController] 已经完成更新，以反映此次交互所导致的变化；不过，平移操作在此方法被调用之后仍可能引发惯性动画。

{@template flutter.widgets.InteractiveViewer.onInteractionEnd}
即使通过 [panEnabled] 或 [scaleEnabled] 禁用了交互，该回调仍会针对触摸手势和鼠标交互被调用。

包裹 InteractiveViewer 的 [GestureDetector] 不会响应 [GestureDetector.onScaleStart]、[GestureDetector.onScaleUpdate] 和 [GestureDetector.onScaleEnd]。请使用 [onInteractionStart]、[onInteractionUpdate] 和 [onInteractionEnd] 来响应这些手势。
{@endtemplate}

另请参阅：

- [onInteractionStart]，处理同一交互的开始。
- [onInteractionUpdate]，处理同一交互的更新。

### onInteractionStart

当用户在该组件上开始一次平移或缩放手势时调用。

调用此方法时，[TransformationController] 尚未因此次交互而发生变化。

{@macro flutter.widgets.InteractiveViewer.onInteractionEnd}

details 中提供的 `focalPoint` 和 `localFocalPoint` 坐标是普通的 Flutter 事件坐标，而非 InteractiveViewer 场景坐标。有关如何将这些坐标转换为相对于子组件的场景坐标，请参阅 [TransformationController.toScene]。

另请参阅：

- [onInteractionUpdate]，处理同一交互的更新。
- [onInteractionEnd]，处理同一交互的结束。

### onInteractionUpdate

当用户在该组件上更新一次平移或缩放手势时调用。

如果此次交互导致了矩阵发生变化，那么调用此方法时，[TransformationController] 已经完成更新，以反映此次交互所导致的变化。

{@macro flutter.widgets.InteractiveViewer.onInteractionEnd}

details 中提供的 `focalPoint` 和 `localFocalPoint` 坐标是普通的 Flutter 事件坐标，而非 InteractiveViewer 场景坐标。有关如何将这些坐标转换为相对于子组件的场景坐标，请参阅 [TransformationController.toScene]。

另请参阅：

- [onInteractionStart]，处理同一交互的开始。
- [onInteractionEnd]，处理同一交互的结束。

### panAxis

当设为 [PanAxis.aligned] 时，仅允许沿水平轴或垂直轴进行平移，不允许对角线方向的平移。

当设为 [PanAxis.vertical] 或 [PanAxis.horizontal] 时，仅允许在指定轴上进行平移。例如，若设为 [PanAxis.vertical]，则只允许在垂直轴上平移；若设为 [PanAxis.horizontal]，则只允许在水平轴上平移。

当设为 [PanAxis.free] 时，允许朝任意方向平移。

默认值为 [PanAxis.free]。

### panEnabled

如果为 false，用户将无法进行平移操作。

默认值为 true。

另请参阅：

- [scaleEnabled]，与之类似，但用于缩放。

### scaleEnabled

如果为 false，用户将无法进行缩放操作。

默认值为 true。

另请参阅：

- [panEnabled]，与之类似，但用于平移。

### scaleFactor

决定每次指针滚动所执行的缩放量。

默认值为 [kDefaultMouseScrollToScaleFactor]。

将此值调高于默认值会使缩放感觉变慢，调低则会使缩放感觉变快。

缩放量是根据 [PointerScrollEvent.scrollDelta] 与 [scaleFactor] 之比的指数函数计算得出的。在 Flutter 引擎中，鼠标滚轮的 [PointerScrollEvent.scrollDelta] 被硬编码为每次滚动 20，而触控板滚动的数值则可以是任意大小。

此属性仅影响指针设备的滚动操作，不影响双指捏合缩放。

### trackpadScrollCausesScale

{@macro flutter.gestures.scale.trackpadScrollCausesScale}

### transformationController

用于控制对子组件所执行变换的 [TransformationController]。

每当子组件被变换时，[Matrix4] 值都会更新，并通知所有监听者。如果设置了该值，InteractiveViewer 会随之更新以遵循新的值。

{@tool dartpad}
此示例展示了如何使用 transformationController，将变换以动画方式还原到其初始位置。

** See code in examples/api/lib/widgets/interactive_viewer/interactive_viewer.transformation_controller.0.dart **
{@end-tool}

另请参阅：

- [ValueNotifier]，TransformationController 的父类。
- [TextEditingController]，另一个类似模式的示例。
