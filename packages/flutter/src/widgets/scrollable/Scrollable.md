---
title: Scrollable
slug: Scrollable-class
---

一个管理单一方向滚动，并通知呈现其内容所依赖的 [Viewport] 的组件。

[Scrollable] 实现了可滚动组件的交互模型，包括手势识别，但不关心实际显示子组件的 viewport 是如何构建的。

直接构造 [Scrollable] 的情况比较少见。通常应考虑使用 [ListView] 或 [GridView]，它们把滚动、viewport 呈现和布局模型结合在了一起。如果要组合多种布局模型（或使用自定义布局模式），可以考虑使用 [CustomScrollView]。

静态方法 [Scrollable.of] 和 [Scrollable.ensureVisible] 常用于与 [ListView] 或 [GridView] 内部的 [Scrollable] 组件进行交互。

要进一步自定义 [Scrollable] 的滚动行为：

1. 你可以提供一个 [viewportBuilder] 来自定义子组件模型。例如，[SingleChildScrollView] 使用的 viewport 显示单个盒模型子组件，而 [CustomScrollView] 使用的是 [Viewport] 或 [ShrinkWrappingViewport]，两者都用于显示一组 sliver。

2. 你可以提供一个自定义的 [ScrollController]，它会创建一个自定义的 [ScrollPosition] 子类。例如，[PageView] 使用 [PageController]，后者会创建一个面向分页的滚动位置子类，使 [Scrollable] 调整大小时能保持同一页面可见。

## 在会话期间保持滚动位置

可滚动组件会尝试通过 [PageStorage] 来保持其滚动位置。可以通过将 [controller] 上的 [ScrollController.keepScrollOffset] 设为 false 来禁用此行为。如果启用了该功能，建议为此组件（或其祖先节点，例如某个 [ScrollView]）的 [key] 使用 [PageStorageKey]，以便区分不同的 [Scrollable]。

另请参阅：

- [ListView]，一种常用的 [ScrollView]，用于显示可滚动的线性子组件列表。
- [PageView]，一种可滚动的子组件列表，其中每个子组件的大小都与 viewport 相同。
- [GridView]，一种 [ScrollView]，用于显示可滚动的二维子组件数组。
- [CustomScrollView]，一种使用 sliver 创建自定义滚动效果的 [ScrollView]。
- [SingleChildScrollView]，一种只有单个子组件的可滚动组件。
- [ScrollNotification] 和 [NotificationListener]，可用于在不使用 [ScrollController] 的情况下监听滚动位置。

## 构造函数

### new

```dart
const Scrollable({
  Key? key,
  AxisDirection axisDirection = AxisDirection.down,
  ScrollController? controller,
  ScrollPhysics? physics,
  required ViewportBuilder viewportBuilder,
  ScrollIncrementCalculator? incrementCalculator,
  bool excludeFromSemantics = false,
  int? semanticChildCount,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  String? restorationId,
  ScrollBehavior? scrollBehavior,
  Clip clipBehavior = Clip.hardEdge,
  HitTestBehavior hitTestBehavior = HitTestBehavior.opaque,
})
```

创建一个可滚动的组件。

## 静态方法

### ensureVisible

```dart
Future<void> ensureVisible(
  BuildContext context, {
  double alignment = 0.0,
  Duration duration = Duration.zero,
  Curve curve = Curves.ease,
  ScrollPositionAlignmentPolicy alignmentPolicy =
      ScrollPositionAlignmentPolicy.explicit,
})
```

滚动所有包含给定上下文的可滚动组件，使给定上下文变为可见。

如果包含所提供 [BuildContext] 的 [Scrollable] 是一个 [TwoDimensionalScrollable]，则垂直和水平两个轴都会确保目标变为可见。

### maybeOf

```dart
ScrollableState? maybeOf(BuildContext context, {Axis? axis})
```

返回包含给定上下文的最近一个此类实例的 state；如果找不到，则返回 null。

典型用法如下：

```dart
ScrollableState? scrollable = Scrollable.maybeOf(context);
```

调用此方法会对返回的 [ScrollableState]（如果存在的话）建立依赖关系。这通常是最近的 [Scrollable]，但如果使用了 [axis] 来指定某个 [Scrollable]，也可能是更远的祖先节点。

当多个 Scrollable 嵌套，且目标 [Scrollable] 不是最近的实例时，使用可选的 [Axis] 参数会很有用。当提供了 [axis] 时，会返回该 [Axis] 方向上最近的包含 [ScrollableState]；如果没有找到，则返回 null。

此方法查找的是 `context` 最近的**祖先** [Scrollable]。也就是说，如果 `context` 本身就是某个 [Scrollable] 的上下文，该方法**不会**找到*那个* [Scrollable]。

另请参阅：

- [Scrollable.of]，与此方法类似，但如果找不到 [Scrollable] 祖先节点则会触发断言。

### of

```dart
ScrollableState of(BuildContext context, {Axis? axis})
```

返回包含给定上下文的最近一个此类实例的 state。

典型用法如下：

```dart
ScrollableState scrollable = Scrollable.of(context);
```

调用此方法会对返回的 [ScrollableState]（如果存在的话）建立依赖关系。这通常是最近的 [Scrollable]，但如果使用了 [axis] 来指定某个 [Scrollable]，也可能是更远的祖先节点。

当多个 Scrollable 嵌套，且目标 [Scrollable] 不是最近的实例时，使用可选的 [Axis] 参数会很有用。当提供了 [axis] 时，会返回该 [Axis] 方向上最近的包含 [ScrollableState]。

此方法查找的是 `context` 最近的**祖先** [Scrollable]。也就是说，如果 `context` 本身就是某个 [Scrollable] 的上下文，该方法**不会**找到*那个* [Scrollable]。

如果找不到 [Scrollable] 祖先节点，该方法会在调试模式下触发断言，并在发布模式下抛出异常。

另请参阅：

- [Scrollable.maybeOf]，与此方法类似，但如果找不到 [Scrollable] 祖先节点则返回 null。

### recommendDeferredLoadingForContext

```dart
bool recommendDeferredLoadingForContext(
  BuildContext context, {
  Axis? axis,
})
```

提供一种启发式方法，用于判断在特定时间点是否应该为 [context] 延迟执行开销较大的帧内任务。

调用此方法**不会**对其他任何组件建立依赖关系。这也意味着返回的值只在调用那一刻有效，如果该值之后发生变化，调用方不会收到更新。

所使用的启发式方法由该 [Scrollable] 的 [physics] 通过 [ScrollPhysics.recommendDeferredLoading] 决定。该方法会使用当前 [ScrollPosition.activity] 的 [ScrollActivity.velocity] 来调用。

可选的 [Axis] 参数允许指定某个方向上的特定 [Scrollable]，这在 Scrollable 嵌套时很有用。当提供了 [axis] 时，会为该 [Axis] 方向上最近的 [Scrollable] 调用 [ScrollPosition.recommendDeferredLoading]。

如果在 [context] 之上的组件树中不存在 [Scrollable]，该方法返回 false。

## 实例属性

### axis

无 setter
滚动视图滚动所沿的轴。

由 [axisDirection] 决定。

### axisDirection

{@template flutter.widgets.Scrollable.axisDirection}
该组件滚动的方向。

例如，如果 [Scrollable.axisDirection] 为 [AxisDirection.down]，增加滚动位置会使 viewport 底部以下的内容通过 viewport 变为可见。类似地，如果 axisDirection 为 [AxisDirection.right]，增加滚动位置会使 viewport 右边缘之外的内容通过 viewport 变为可见。

默认值为 [AxisDirection.down]。
{@endtemplate}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

该值会传递给 [ScrollableDetails] 中的装饰器，不会直接影响 [Scrollable] 本身的裁剪行为。它反映的是传给 [ScrollView.clipBehavior] 并提供给 [Viewport] 的同一个 [Clip]。

### controller

{@template flutter.widgets.Scrollable.controller}
可用于控制该组件滚动到的位置的对象。

[ScrollController] 有多种用途。它可以用来控制初始滚动位置（参见 [ScrollController.initialScrollOffset]）；可以用来控制滚动视图是否应在 [PageStorage] 中自动保存和恢复其滚动位置（参见 [ScrollController.keepScrollOffset]）；可以用来读取当前的滚动位置（参见 [ScrollController.offset]），或改变它（参见 [ScrollController.animateTo]）。

如果为 null，[Scrollable] 会在内部创建一个 [ScrollController]，以便创建和管理 [ScrollPosition]。

另请参阅：

- [Scrollable.ensureVisible]，它会让滚动位置产生动画，从而显示出给定的 [BuildContext]。
  {@endtemplate}

### dragStartBehavior

{@template flutter.widgets.scrollable.dragStartBehavior}
决定拖动起始行为的处理方式。

如果设为 [DragStartBehavior.start]，滚动的拖动行为会从拖动手势在竞争中胜出的那个位置开始。如果设为 [DragStartBehavior.down]，则会从首次检测到按下事件的位置开始。

一般来说，将其设为 [DragStartBehavior.start] 会使拖动动画更平滑，设为 [DragStartBehavior.down] 会使拖动行为感觉稍微更灵敏。

默认情况下，拖动起始行为为 [DragStartBehavior.start]。

另请参阅：

- [DragGestureRecognizer.dragStartBehavior]，它给出了不同行为的示例。

{@endtemplate}

### excludeFromSemantics

{@template flutter.widgets.scrollable.excludeFromSemantics}
该 [Scrollable] 引入的滚动操作是否在语义树中公开。

出现溢出的文本框通常是可滚动的，以确保用户能够到达已输入文本的开头/结尾。但是，这些滚动操作一般不会公开给语义层。
{@endtemplate}

另请参阅：

- [GestureDetector.excludeFromSemantics]，用于实现这种排除行为。

### hitTestBehavior

{@template flutter.widgets.scrollable.hitTestBehavior}
定义该 [Scrollable] 中所使用手势检测器的行为。

默认值为 [HitTestBehavior.opaque]，这意味着它会阻止该 [Scrollable] 背后的目标接收事件。
{@endtemplate}

另请参阅：

- [HitTestBehavior]，其中解释了不同的行为方式。

### incrementCalculator

{@template flutter.widgets.Scrollable.incrementCalculator}
一个可选的函数，当该可滚动组件通过 [ScrollAction] 被要求以键盘方式滚动时，会调用该函数来计算要滚动的距离。

如果未提供，当按下键盘导航按键（如 pageUp/pageDown、control-上箭头等）或以其他方式通过 [ScrollAction] 触发滚动时，[Scrollable] 会滚动一个默认的量。

如果 [incrementCalculator] 为 null，[ScrollIncrementType.page] 的默认值为滚动窗口大小的 80%，[ScrollIncrementType.line] 的默认值为 50 个逻辑像素。
{@endtemplate}

### physics

{@template flutter.widgets.Scrollable.physics}
该组件应如何响应用户输入。

例如，决定用户停止拖动滚动视图之后该组件继续动画的方式。

默认情况下，会通过外围 [ScrollConfiguration] 提供的 physics 来匹配平台惯例。

如果为 [Scrollable.scrollBehavior] 提供了显式的 [ScrollBehavior]，则该行为提供的 [ScrollPhysics] 会优先于 [Scrollable.physics] 生效。

physics 可以动态更改，但只有当所提供对象的**类**发生变化时，新的 physics 才会生效。仅仅用不同配置构造一个新实例不足以使 physics 重新生效。（这是因为最终使用的对象是动态生成的，开销可能较大，如果每一帧都主动创建该对象来判断 physics 是否应该更新，效率会很低。）

另请参阅：

- [AlwaysScrollableScrollPhysics]，可用于表明即使可滚动组件的内容不需要滚动即可完全容纳，该组件仍应对滚动请求（以及可能的过量滚动）作出响应。
  {@endtemplate}

### restorationId

{@template flutter.widgets.scrollable.restorationId}
用于保存和恢复该可滚动组件滚动偏移量的恢复 ID。

如果提供了恢复 ID，该可滚动组件会持久化其当前的滚动偏移量，并在状态恢复期间恢复它。

滚动偏移量会保存在使用所提供恢复 ID 从周围 [RestorationScope] 申领的 [RestorationBucket] 中。

另请参阅：

- [RestorationManager]，其中解释了 Flutter 中状态恢复的工作原理。
  {@endtemplate}

### scrollBehavior

{@template flutter.widgets.scrollable.scrollBehavior}
一个将单独应用于该组件的 [ScrollBehavior]。

默认值为 null，此时继承而来的 [ScrollBehavior] 会被复制并修改，以更改 viewport 的装饰效果，例如 [Scrollbar]。

[ScrollBehavior] 也会提供 [ScrollPhysics]。如果在 [physics] 中提供了显式的 [ScrollPhysics]，它会优先生效，其次是 [scrollBehavior]，再其次是继承而来的祖先 [ScrollBehavior]。
{@endtemplate}

### semanticChildCount

将贡献语义信息的子组件数量。

如果子组件的数量未知或没有上限，该值为 null。

[ScrollView] 的某些子类型可以自动推断该值。例如，[ListView] 会使用子组件列表中的组件数量，而 [ListView.separated] 构造函数使用的数量则是该数量的一半。

对于 [CustomScrollView] 以及其他不接收 builder 或组件列表的类型，必须显式提供子组件数量。

另请参阅：

- [CustomScrollView]，其中对滚动语义作了说明。
- [SemanticsConfiguration.scrollChildCount]，对应的语义属性。

### viewportBuilder

构建用于显示可滚动内容的 viewport。

典型的 viewport 会使用给定的 [ViewportOffset] 来确定其内容中实际通过 viewport 可见的部分。

另请参阅：

- [Viewport]，一种显示 sliver 列表的 viewport。
- [ShrinkWrappingViewport]，一种显示 sliver 列表并根据 sliver 大小调整自身大小的 viewport。
