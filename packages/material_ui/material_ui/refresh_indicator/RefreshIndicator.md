---
title: RefreshIndicator
slug: RefreshIndicator-class
---

一个支持 Material "下拉刷新（swipe to refresh）"交互习惯的组件。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=ORApMlzwMdM) 上了解更多关于 [RefreshIndicator] 的信息。

当子级的 [Scrollable] 后代发生过度滚动（overscroll）时，一个动画圆形进度指示器会以淡入的方式显示。当滚动结束时，如果指示器已被拖动到完全不透明的程度，将调用 [onRefresh] 回调。该回调应负责更新可滚动内容，并在完成后让其返回的 [Future] 完成。刷新指示器会在回调的 [Future] 完成后消失。

触发模式由 [RefreshIndicator.triggerMode] 配置。

<callout-box>

此示例展示了 [RefreshIndicator] 的多种触发方式。

{@macro material_ui.dartpad_guide}

{@example /example/lib/refresh_indicator/refresh_indicator.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何利用 [notificationPredicate] 属性，在嵌套滚动视图中触发 [RefreshIndicator]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/refresh_indicator/refresh_indicator.1.dart#body}

</callout-box>

<callout-box>

此示例展示了如何在没有加载动画（spinner）的情况下使用 [RefreshIndicator]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/refresh_indicator/refresh_indicator.2.dart#body}

</callout-box>

## 疑难解答

### 刷新指示器不显示

如果其可滚动后代能够发生过度滚动（即可滚动内容大于其视口），[RefreshIndicator] 才会出现。若要确保 [RefreshIndicator] 始终显示（即使可滚动内容能完全容纳在视口内），请将可滚动组件的 [Scrollable.physics] 属性设置为 [AlwaysScrollableScrollPhysics]：

```dart
ListView(
  physics: const AlwaysScrollableScrollPhysics(),
  // ...
)
```

[RefreshIndicator] 只能与垂直滚动视图配合使用。

另请参阅：

- <https://material.io/design/platform-guidance/android-swipe-to-refresh.html>
- [RefreshIndicatorState]，可用于以编程方式显示刷新指示器。
- [RefreshProgressIndicator]，[RefreshIndicator] 用于在刷新期间显示内部圆形进度动画的组件。
- [CupertinoSliverRefreshControl]，下拉刷新（pull-to-refresh）模式的 iOS 等效实现。必须作为 sliver 用在 [CustomScrollView] 内部，而不能包裹在 [ScrollView] 外部，因为它是可滚动内容的一部分，而非叠加在其上方。

## 构造函数

### new

```dart
const RefreshIndicator({
  super.key,
  double displacement = 40.0,
  double edgeOffset = 0.0,
  required RefreshCallback onRefresh,
  Color? color,
  Color? backgroundColor,
  ScrollNotificationPredicate notificationPredicate =
      defaultScrollNotificationPredicate,
  String? semanticsLabel,
  String? semanticsValue,
  double strokeWidth = RefreshProgressIndicator.defaultStrokeWidth,
  RefreshIndicatorTriggerMode triggerMode =
      RefreshIndicatorTriggerMode.onEdge,
  double elevation = 2.0,
  required Widget child,
})
```

创建一个刷新指示器。

[onRefresh]、[child] 和 [notificationPredicate] 参数必须非空。[displacement] 的默认值是 40.0 个逻辑像素。

[semanticsLabel] 用于为此组件指定无障碍标签。如果为 null，将默认使用 [MaterialLocalizations.refreshIndicatorSemanticLabel]。可以传入空字符串以避免读屏软件朗读任何内容。[semanticsValue] 可用于指定该组件的进度信息。

### adaptive

```dart
const RefreshIndicator.adaptive({
  super.key,
  double displacement = 40.0,
  double edgeOffset = 0.0,
  required RefreshCallback onRefresh,
  Color? color,
  Color? backgroundColor,
  ScrollNotificationPredicate notificationPredicate =
      defaultScrollNotificationPredicate,
  String? semanticsLabel,
  String? semanticsValue,
  double strokeWidth = RefreshProgressIndicator.defaultStrokeWidth,
  RefreshIndicatorTriggerMode triggerMode =
      RefreshIndicatorTriggerMode.onEdge,
  double elevation = 2.0,
  required Widget child,
})
```

根据目标平台是否为 iOS 或 macOS 创建自适应的 [RefreshIndicator]，遵循 Material Design 的[跨平台指南](https://material.io/design/platform-guidance/cross-platform-adaptation.html)。

当后代发生过度滚动时，会根据平台显示不同的旋转进度指示器。在 iOS 和 macOS 上显示 [CupertinoActivityIndicator]，而在其他所有平台上显示 [CircularProgressIndicator]。

如果显示的是 [CupertinoActivityIndicator]，以下参数将被忽略：[backgroundColor]、[semanticsLabel]、[semanticsValue]、[strokeWidth]。

目标平台基于当前 [Theme] 的 [ThemeData.platform] 确定。

需要注意的是，由于结构上的差异，此可滚动组件本身的行为会与 [CupertinoSliverRefreshControl] 略有不同。

### noSpinner

```dart
const RefreshIndicator.noSpinner({
  super.key,
  required RefreshCallback onRefresh,
  ValueChanged<RefreshIndicatorStatus?>? onStatusChange,
  ScrollNotificationPredicate notificationPredicate =
      defaultScrollNotificationPredicate,
  String? semanticsLabel,
  String? semanticsValue,
  RefreshIndicatorTriggerMode triggerMode =
      RefreshIndicatorTriggerMode.onEdge,
  double elevation = 2.0,
  required Widget child,
})
```

创建一个不带加载动画的 [RefreshIndicator]，当拖动事件成功触发（armed）时调用 `onRefresh`。

可以选择使用 `onStatusChange` 回调来监听事件。

## 实例属性

### backgroundColor

进度指示器的背景色。默认为当前主题的 [ThemeData.canvasColor]。

### child

组件树中位于此组件下方的组件。

刷新指示器将叠加显示在此子组件之上。当子组件的 Scrollable 后代发生过度滚动时，指示器就会出现。

通常是 [ListView] 或 [CustomScrollView]。

### color

进度指示器的前景色。默认为当前主题的 [ColorScheme.primary]。

### displacement

刷新指示器停留位置与子组件顶部或底部 [edgeOffset] 之间的距离。在拖动显露刷新指示器的过程中，其实际位移可能会显著超过此值。

在大多数情况下，[displacement] 距离从父组件的边缘开始计算。但是，如果 [edgeOffset] 大于零，则 [displacement] 的取值会从该偏移量而非父组件边缘开始计算。

### edgeOffset

开始拖动时 [RefreshProgressIndicator] 开始出现的偏移量。

根据指示器显示在顶部还是底部，此变量的值控制进度指示器开始出现的位置距离父组件边缘有多远。例如，当界面中包含一个覆盖了父组件边缘（原本会显示进度指示器的位置）的顶部 [Widget] 时，此属性会很有用。

默认情况下，边缘偏移量设置为 0。

另请参阅：

- [displacement]，可用于更改指示器停留位置与边缘之间的距离。

### elevation

定义底层 [RefreshIndicator] 的阴影高度（elevation）。

默认值为 2.0。

### notificationPredicate

一个检查函数，用于指定此组件是否应处理某个 [ScrollNotification]。

默认检查 `notification.depth == 0`。对于更复杂的布局，可以将其设置为其他值。

### onRefresh

当用户拖动刷新指示器到足以表明希望应用刷新的距离时被调用的函数。返回的 [Future] 必须在刷新操作完成时完成。

### onStatusChange

用于获取 [RefreshIndicator] 的当前状态，以便按需更新界面。这是一个可选参数，用于精细调整特定应用场景。

### semanticsLabel

{@macro material_ui.progress_indicator.ProgressIndicator.semanticsLabel}

如果为 null，将默认使用 [MaterialLocalizations.refreshIndicatorSemanticLabel]。

### semanticsValue

{@macro material_ui.progress_indicator.ProgressIndicator.semanticsValue}

### strokeWidth

定义 `RefreshIndicator` 的 [strokeWidth]。

默认情况下，[strokeWidth] 的值为 2.0 像素。

### triggerMode

定义用户过度滚动时此 [RefreshIndicator] 的触发方式。

[RefreshIndicator] 可以在两种情况下被拉出：1、拖动开始时，如果可滚动组件位于边缘且滚动位置为零，继续拖动；2、拖动开始时，如果可滚动组件的滚动位置非零，在发生过度滚动之后继续拖动。

如果此值为 [RefreshIndicatorTriggerMode.anywhere]，上述两种情况均可触发。

如果此值为 [RefreshIndicatorTriggerMode.onEdge]，仅能触发情况 1。

默认为 [RefreshIndicatorTriggerMode.onEdge]。
