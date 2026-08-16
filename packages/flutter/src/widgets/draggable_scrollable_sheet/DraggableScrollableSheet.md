---
title: DraggableScrollableSheet
slug: DraggableScrollableSheet-class
---

一个 [Scrollable] 的容器，会响应拖拽手势，先调整可滚动组件的尺寸，直到达到某个限制后再开始滚动。

{@youtube 560 315 https://www.youtube.com/watch?v=Hgw819mL_78}

该组件可以在垂直轴上拖拽，范围介于默认值为 `0.25` 的 [minChildSize] 和默认值为 `1.0` 的 [maxChildSize] 之间。这些尺寸是父容器高度的百分比。

当用户沿水平轴拖拽时，该组件会协调由 builder 返回的组件的尺寸调整与滚动。

该组件最初会以 initialChildSize（默认值为 `0.5`）显示，即其父容器高度的一半。只要 builder 创建的组件使用了所提供的 [ScrollController]，拖拽就能在 minChildSize 和 maxChildSize（作为父容器高度的百分比）范围内正常工作。如果 [ScrollableWidgetBuilder] 创建的组件没有使用所提供的 [ScrollController]，面板将保持在 initialChildSize。

默认情况下，该组件会停留在用户拖拽到的任意尺寸。若要让组件在用户拖拽过程中松开手指时吸附到特定尺寸，请将 [snap] 设为 `true`。面板会在 [minChildSize] 和 [maxChildSize] 之间吸附。可使用 [snapSizes] 添加更多供面板吸附的尺寸。

吸附效果仅在用户拖拽时生效。通过 [DraggableScrollableController.animateTo] 或 [DraggableScrollableController.jumpTo] 以编程方式操作面板尺寸时，会忽略 [snap] 和 [snapSizes]。

默认情况下，该组件会扩展其未占用的区域以填充父容器中的可用空间。如果不需要这种效果——例如父容器希望根据面板所占用的空间来定位它——可以将 [expand] 属性设为 false。

{@tool dartpad}

这是一个示例组件，展示了一个包含 25 个 [ListTile] 的 [ListView]。它最初占据 [Scaffold] 主体高度的一半，可以向上拖拽至 scaffold 的全高，也可以向下拖拽至 scaffold 高度的 25%。到达全高后，列表内容会向上或向下滚动，直到重新回到列表顶部，用户才能再次将面板向下拖回。

在桌面平台以及运行于桌面平台的 Web 上，为了与其他桌面应用中的自然行为保持一致，默认禁用了通过鼠标拖拽来滚动的功能。

此行为由 [ScrollBehavior] 决定，可以通过将 [PointerDeviceKind.mouse] 添加到 [ScrollBehavior.dragDevices] 来更改。更多相关信息请参阅 https://docs.flutter.dev/release/breaking-changes/default-scroll-behavior-drag

另外，此示例还演示了如何为桌面应用添加一个拖拽手柄。

** See code in examples/api/lib/widgets/draggable_scrollable_sheet/draggable_scrollable_sheet.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const DraggableScrollableSheet({
  Key? key,
  double initialChildSize = 0.5,
  double minChildSize = 0.25,
  double maxChildSize = 1.0,
  bool expand = true,
  bool snap = false,
  List<double>? snapSizes,
  Duration? snapAnimationDuration,
  DraggableScrollableController? controller,
  bool shouldCloseOnMinExtent = true,
  required ScrollableWidgetBuilder builder,
})
```

创建一个可以通过单一手势进行拖拽和滚动的组件。

## 实例属性

### builder

用于创建要在此组件中显示的子组件的 builder，该子组件会使用所提供的 [ScrollController] 以支持内容的拖拽和滚动。

### controller

可用于以编程方式控制此面板的控制器。

### expand

该组件是否应扩展以填充其父容器中的可用空间。

在大多数情况下应设为 true。但如果父组件会根据自身期望的尺寸来定位该组件（例如 [Center]），则应将其设为 false。

默认值为 true。

### initialChildSize

显示该组件时使用的、相对于父容器高度的初始分数值。

只有当面板自首次构建或自上次调用 [DraggableScrollableActuator.reset] 以来尚未被拖拽过时，使用新的 [initialChildSize] 重新构建面板才会将其移动到新值。

默认值为 `0.5`。

### maxChildSize

显示该组件时使用的、相对于父容器高度的最大分数值。

默认值为 `1.0`。

### minChildSize

显示该组件时使用的、相对于父容器高度的最小分数值。

默认值为 `0.25`。

### shouldCloseOnMinExtent

当面板被拖拽（或快速滑动）到其最小尺寸时，是否应导致其父面板关闭。

该值会被设置到发出的 [DraggableScrollableNotification] 中。如何正确读取和处理该值取决于父类。

### snap

当用户在拖拽过程中松开手指时，该组件是否应在 [snapSizes] 之间吸附。

如果用户松开手指时手指仍在移动，组件会沿拖拽方向吸附到下一个吸附尺寸（参见 [snapSizes]）。如果手指是静止的，组件会吸附到最接近的吸附尺寸。

当通过调用 [DraggableScrollableController.animateTo] 或 [DraggableScrollableController.jumpTo] 以编程方式移动面板时，不会应用吸附。

如果面板自首次构建或自上次调用 [DraggableScrollableActuator.reset] 以来尚未从 [initialChildSize] 被拖拽过，那么以新启用 snap 的方式重新构建面板会立即触发一次吸附。

### snapAnimationDuration

定义吸附动画的持续时间。

如果未设置，动画持续时间将由到吸附目标的距离除以组件的速度得出。

### snapSizes

该组件应吸附到的目标尺寸列表。

吸附尺寸是父容器高度的分数值。它们必须按递增顺序列出，且介于 [minChildSize] 和 [maxChildSize] 之间。

[minChildSize] 和 [maxChildSize] 已隐式包含在吸附尺寸中，无需在此处再次指定。例如，`snapSizes = [.5]` 会得到一个在 [minChildSize]、`.5` 和 [maxChildSize] 之间吸附的面板。

对 [snapSizes] 列表的任何修改，只有在包含该组件的 `build` 函数再次运行后才会生效。

如果面板自首次构建或自上次调用 [DraggableScrollableActuator.reset] 以来尚未从 [initialChildSize] 被拖拽过，使用修改过的或新的列表重新构建会触发一次吸附。
