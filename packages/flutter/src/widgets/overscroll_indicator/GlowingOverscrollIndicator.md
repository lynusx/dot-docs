---
title: GlowingOverscrollIndicator
slug: GlowingOverscrollIndicator-class
---

一种直观的视觉提示，表示滚动视图已发生过度滚动（overscroll）。

[GlowingOverscrollIndicator] 会监听 [ScrollNotification]，以此控制过度滚动提示的显示。这些通知通常由 [ScrollView]（例如 [ListView] 或 [GridView]）生成。

[GlowingOverscrollIndicator] 在显示过度滚动提示之前会生成 [OverscrollIndicatorNotification]。要阻止该提示显示，可以在该通知上调用 [OverscrollIndicatorNotification.disallowIndicator]。

在通常使用这种过度滚动提示的平台（例如 Android）上，会由 [ScrollBehavior.buildOverscrollIndicator] 自动创建。

在 [MaterialApp] 中，边缘发光的颜色是整体主题的 [ColorScheme.secondary] 颜色。

## 为高级滚动视图自定义发光位置

当使用 [GlowingOverscrollIndicator] 构建 [CustomScrollView] 时，该提示会应用于整个可滚动区域，无论 CustomScrollView 包含哪些 sliver。

例如，如果你的 CustomScrollView 在第一个位置包含一个 SliverAppBar，GlowingOverscrollIndicator 会叠加在该 SliverAppBar 之上。在这种情况下，要调整 GlowingOverscrollIndicator 的位置，你既可以使用 [NotificationListener] 并为通知提供一个 [OverscrollIndicatorNotification.paintOffset]，也可以使用 [NestedScrollView]。

{@tool dartpad}
本示例演示了在构建 [CustomScrollView] 时，如何使用 [NotificationListener] 来调整 [GlowingOverscrollIndicator] 的位置。拖动可滚动内容即可看到过度滚动提示的边界。

** See code in examples/api/lib/widgets/overscroll_indicator/glowing_overscroll_indicator.0.dart **
{@end-tool}

{@tool dartpad}
本示例演示了在构建 [CustomScrollView] 时，如何使用 [NestedScrollView] 来调整 [GlowingOverscrollIndicator] 的位置。拖动可滚动内容即可看到过度滚动提示的边界。

** See code in examples/api/lib/widgets/overscroll_indicator/glowing_overscroll_indicator.1.dart **
{@end-tool}

另请参阅：

- [OverscrollIndicatorNotification]，可用于调整发光的位置，或完全阻止发光被绘制。
- [NotificationListener]，用于监听 [OverscrollIndicatorNotification]。
- [StretchingOverscrollIndicator]，一种 Material Design 风格的过度滚动提示。

## 构造函数

### new

```dart
const GlowingOverscrollIndicator({
  Key? key,
  bool showLeading = true,
  bool showTrailing = true,
  required AxisDirection axisDirection,
  required Color color,
  ScrollNotificationPredicate notificationPredicate =
      defaultScrollNotificationPredicate,
  Widget? child,
})
```

创建一个直观的视觉提示，表示滚动视图已发生过度滚动。

为使该组件能够显示过度滚动提示，[child] 组件中必须包含一个能生成 [ScrollNotification] 的组件，例如 [ListView] 或 [GridView]。

## 实例属性

### axis

无 setter
{@template flutter.overscroll.axis}
需要将过度滚动可视化的 [Scrollable] 发生滚动所沿的轴。
{@endtemplate}

### axisDirection

{@template flutter.overscroll.axisDirection}
需要将过度滚动可视化的 [Scrollable] 中，滚动偏移量为正值时所对应的方向。
{@endtemplate}

### child

组件树中位于该组件之下的组件。

过度滚动提示会绘制在该子组件之上。该子组件（及其子树）应当包含 [ScrollNotification] 通知的来源。

通常，[GlowingOverscrollIndicator] 是由 [ScrollBehavior.buildOverscrollIndicator] 方法创建的，在这种情况下，该子组件通常就是作为参数传给该方法的那个组件。

### color

发光的颜色。alpha 通道会被忽略。

### notificationPredicate

{@template flutter.overscroll.notificationPredicate}
一个用于指定该组件是否应处理某个 [ScrollNotification] 的检查函数。

默认情况下，检查 `notification.depth == 0`。对于更复杂的布局（例如嵌套的 [ScrollView]），可以将其设置为其他值。
{@endtemplate}

### showLeading

是否在滚动偏移量为负值的一侧显示过度滚动发光。

对于向下滚动的垂直视口而言，这一侧是顶部。

默认值为 true。

关于视口另一侧的对应控制项，参见 [showTrailing]。

### showTrailing

是否在滚动偏移量为正值的一侧显示过度滚动发光。

对于向下滚动的垂直视口而言，这一侧是底部。

默认值为 true。

关于视口另一侧的对应控制项，参见 [showLeading]。
