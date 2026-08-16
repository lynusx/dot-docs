---
title: ScrollBehavior
slug: ScrollBehavior-class
---

描述 [Scrollable] 组件应表现出的行为。

{@template flutter.widgets.scrollBehavior}
由 [ScrollConfiguration] 用于配置子树中的 [Scrollable] 组件。

可以继承此类以进一步为某个子树自定义 [ScrollBehavior]。例如，重写 [ScrollBehavior.getScrollPhysics] 可为继承此 [ScrollConfiguration] 的 [Scrollable] 设置默认的 [ScrollPhysics]。重写 [ScrollBehavior.buildOverscrollIndicator] 可用于新增或更改默认的 [GlowingOverscrollIndicator] 装饰，而更改 [ScrollBehavior.buildScrollbar] 则可修改默认的 [Scrollbar]。

如果只是想简单地切换默认装饰的开关，可以使用 [ScrollBehavior.copyWith]，而不必创建自己的 [ScrollBehavior] 子类。`scrollbar` 和 `overscrollIndicator` 这两个标志位可以关闭这些装饰。
{@endtemplate}

另请参阅：

- [ScrollConfiguration]，控制子树中 [Scrollable] 组件行为的 InheritedWidget。

## 构造函数

### new

```dart
const ScrollBehavior()
```

创建一个描述 [Scrollable] 组件应表现出的行为的实例。

## 实例属性

### dragDevices

无 setter
可滚动组件接受拖动手势的设备类型。

默认情况下，只有 [PointerDeviceKind.touch]、[PointerDeviceKind.stylus]、[PointerDeviceKind.invertedStylus] 和 [PointerDeviceKind.trackpad] 被配置为可产生拖动手势。为 [PointerDeviceKind.mouse] 启用此项会使可滚动容器中的文本难以选中甚至无法选中，因此不推荐这样做。

### pointerAxisModifiers

无 setter
一组 [LogicalKeyboardKey]：当其中任意一个或全部与 [PointerDeviceKind.mouse] 指针滚动事件组合按下时，会翻转滚动输入的坐标轴。

例如，这会使垂直方向的鼠标滚轮输入，转而移动一个滚动方向为 [Axis.horizontal] 的 [ScrollView] 的 [ScrollPosition]。

如果在滚动事件发生期间，除了这个集合中的按键外还按下了其他按键，只要这个集合中的按键也被按下，滚动输入仍会被翻转。

默认值为 [LogicalKeyboardKey.shiftLeft]、[LogicalKeyboardKey.shiftRight]。

## 实例方法

### buildOverscrollIndicator

```dart
Widget buildOverscrollIndicator(
  BuildContext context,
  Widget child,
  ScrollableDetails details,
)
```

在 [TargetPlatform.android] 和 [TargetPlatform.fuchsia] 平台上为子组件应用 [GlowingOverscrollIndicator]。

### buildScrollbar

```dart
Widget buildScrollbar(
  BuildContext context,
  Widget child,
  ScrollableDetails details,
)
```

在桌面平台上为子组件应用 [RawScrollbar]。

### copyWith

```dart
ScrollBehavior copyWith({
  bool? scrollbars,
  bool? overscroll,
  Set<PointerDeviceKind>? dragDevices,
  MultitouchDragStrategy? multitouchDragStrategy,
  Set<LogicalKeyboardKey>? pointerAxisModifiers,
  ScrollPhysics? physics,
  TargetPlatform? platform,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
})
```

创建此 ScrollBehavior 的一份副本，从而可以方便地切换 `scrollbar` 和 `overscrollIndicator` 效果。

[PageView] 和 [ListWheelScrollView] 等组件使用此方法来覆盖当前的 [ScrollBehavior]，并管理它们的装饰方式。这类组件可以选择在组件层面提供一个 [ScrollBehavior]，例如 [PageView.scrollBehavior]，以更改默认行为。

### getKeyboardDismissBehavior

```dart
ScrollViewKeyboardDismissBehavior getKeyboardDismissBehavior(
  BuildContext context,
)
```

[ScrollView] 组件的默认键盘收起行为。

默认值为 [ScrollViewKeyboardDismissBehavior.manual]。

### getMultitouchDragStrategy

```dart
MultitouchDragStrategy getMultitouchDragStrategy(
  BuildContext context,
)
```

{@macro flutter.gestures.monodrag.DragGestureRecognizer.multitouchDragStrategy}

默认情况下，非 Apple 平台配置为使用 [MultitouchDragStrategy.latestPointer] 来产生拖动手势，Apple 平台则配置为使用 [MultitouchDragStrategy.averageBoundaryPointers]。

### getPlatform

```dart
TargetPlatform getPlatform(BuildContext context)
```

应实现其滚动物理特性的目标平台。

默认值为当前平台。

### getScrollPhysics

```dart
ScrollPhysics getScrollPhysics(BuildContext context)
```

用于 [getPlatform] 所给出平台的滚动物理特性。

默认值为 [RangeMaintainingScrollPhysics] 与 iOS 上的 [BouncingScrollPhysics]、Android 上的 [ClampingScrollPhysics] 相混合的结果。

### shouldNotify

```dart
bool shouldNotify(covariant ScrollBehavior oldDelegate)
```

每当 [ScrollConfiguration] 使用相同 [runtimeType] 的新 [ScrollBehavior] 重建时调用。

如果新实例所表示的信息与旧实例不同，该方法应返回 true，否则应返回 false。

如果此方法返回 true，所有继承自该 [ScrollConfiguration] 的组件都会使用新的 [ScrollBehavior] 重建。如果此方法返回 false，重建过程可能会被优化掉。

### velocityTrackerBuilder

```dart
GestureVelocityTrackerBuilder velocityTrackerBuilder(
  BuildContext context,
)
```

指定后代 [Scrollable] 的拖动手势识别器中应使用的速度跟踪器（velocity tracker）类型，用于估算拖动手势的速度。

例如，可以借此在不同平台上应用不同的甩动（fling）速度估算方法，以匹配各平台的原生行为。

通常，提供的 [GestureVelocityTrackerBuilder] 应返回一个全新的速度跟踪器。如果返回 null，[Scrollable] 会创建一个新的 [VelocityTracker] 来跟踪新增的、可能发展为拖动手势的指针。

默认实现会在 iOS 和 macOS 上为每个新指针提供一个新的 [IOSScrollViewFlingVelocityTracker]，在其他平台上则为每个新指针提供一个新的 [VelocityTracker]。
