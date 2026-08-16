---
title: ScrollPhysics
slug: ScrollPhysics-class
---

决定一个 [Scrollable] 组件的物理效果。

例如，决定当用户到达最大滚动范围时，或用户停止滚动时，[Scrollable] 的行为方式。

在启动物理 [Simulation] 时，当前的滚动位置和速度会作为模拟中粒子的初始条件。随后模拟中粒子的运动会被用来确定该组件的滚动位置。

不必创建自己的子类，可以使用 [parent] 来组合不同类型的 [ScrollPhysics] 对象，以获得所需的滚动物理效果。例如：

```dart
const BouncingScrollPhysics(parent: AlwaysScrollableScrollPhysics())
```

你也可以使用 `applyTo`，当你已经拥有一个 [ScrollPhysics] 实例时，这个方法很有用：

```dart
ScrollPhysics physics = const BouncingScrollPhysics();
// ...
final ScrollPhysics mergedPhysics = physics.applyTo(const AlwaysScrollableScrollPhysics());
```

在实现子类时，你必须重写 [applyTo]，使其返回你子类的合适实例。否则，像 [Scrollable] 这样通知 [ScrollPosition] 的类，会将其与默认的 [ScrollPhysics] 对象组合，而不是你的自定义子类。

## 构造函数

### new

```dart
const ScrollPhysics({ScrollPhysics? parent})
```

创建一个具有默认滚动物理效果的对象。

## 实例属性

### allowImplicitScrolling

无 setter
视口是否允许在响应对 [RenderObject.showOnScreen] 的调用时隐式改变其滚动位置。

例如，[RenderObject.showOnScreen] 用于在文本字段获得焦点后将其完整地显示在屏幕上。此属性控制与该对象关联的视口是否允许改变滚动位置以满足此类请求。

### allowUserScrolling

无 setter
视口是否允许因用户输入而改变滚动位置。

### dragStartDistanceMotionThreshold

无 setter
拖动手势首次开始运动，或每次拖动运动停止后再次开始运动时，所必须移动的最小像素距离。

如果为 null，则不强制要求任何最小阈值。

### maxFlingVelocity

无 setter
滚动快速滑动（fling）速度的大小会被限制在此值以内。

### minFlingDistance

无 setter
输入指针的拖动被视为滚动快速滑动（fling）手势所必须移动的最小距离。

这个值通常会与沿滚动轴方向移动的距离进行比较。

另请参阅：

- [VelocityTracker.getVelocityEstimate]，用于计算按下-拖动-释放手势的速度。

### minFlingVelocity

无 setter
输入指针的拖动被视为滚动快速滑动所需的最小速度。

这个值通常会与快速滑动手势沿滚动轴方向的速度大小进行比较。

另请参阅：

- [VelocityTracker.getVelocityEstimate]，用于计算按下-拖动-释放手势的速度。

### parent

如果非空，则决定每个方法的默认行为。

如果 [ScrollPhysics] 的某个子类没有重写某个方法，该子类会从这个基类继承一个委托给 [parent] 的实现。这一机制让你可以在运行时组装 [ScrollPhysics] 子类的新颖组合。例如：

```dart
const BouncingScrollPhysics(parent: AlwaysScrollableScrollPhysics())
```

最终会得到一个具有 [BouncingScrollPhysics] 与 [AlwaysScrollableScrollPhysics] 组合行为的 [ScrollPhysics]：[BouncingScrollPhysics] 中未指定的行为（例如 [shouldAcceptUserOffset]）会委托给 [AlwaysScrollableScrollPhysics]。

### spring

无 setter
用于弹道（ballistic）模拟的弹簧。

### tolerance

无 setter
已弃用。请改为调用 [toleranceFor]。

## 实例方法

### adjustPositionForNewDimensions

```dart
double adjustPositionForNewDimensions({
  required ScrollMetrics oldPosition,
  required ScrollMetrics newPosition,
  required bool isScrolling,
  required double velocity,
})
```

描述在视口尺寸发生新变化时，滚动位置应当是多少。

此方法由 [ScrollPosition.correctForNewDimensions] 调用。

参数包括上一帧的滚动度量（scroll metrics）以及最近一次布局之后目前的滚动度量（包括位置以及最小、最大滚动范围）；一个标志位，指示当前的 [ScrollActivity] 是否认为用户正在主动滚动（参见 [ScrollActivity.isScrolling]）；以及滚动位置当前的速度，如果它是由滚动活动驱动的（在用户手势期间该值为 0.0）（参见 [ScrollActivity.velocity]）。

这两组滚动度量除 [ScrollMetrics.minScrollExtent] 和 [ScrollMetrics.maxScrollExtent] 外都是相同的。它们被分别称为 `oldPosition` 和 `newPosition`（尽管从技术上讲，它们的"位置"，即 [ScrollMetrics.pixels]，是相同的），是因为它们分别是在更新滚动范围之前和之后从 [ScrollPosition] 生成的。

如果返回值与 `newPosition` 参数给出的滚动偏移量（参见 [ScrollMetrics.pixels]）不完全一致，[ScrollPosition] 就会调用 [ScrollPosition.correctPixels] 将新的滚动位置更新为该返回值，并重新执行布局。这个过程开销较大。新值随后还会由 [applyBoundaryConditions] 做进一步处理。

如果返回值与 `newPosition.pixels` 滚动偏移量*完全*一致，接下来会调用 [ScrollPosition.applyNewDimensions]。在这种情况下，返回值不会经过 [applyBoundaryConditions] 处理。

给定的 [ScrollMetrics] 仅在此方法调用期间有效。不要保留其引用留待以后使用，因为这些值可能更新、可能不更新，也可能更新为反映完全无关的另一个可滚动对象。

默认实现返回 `newPosition` 的 [ScrollMetrics.pixels]，表示当前滚动偏移量是可以接受的。

另请参阅：

- [RangeMaintainingScrollPhysics]，默认启用，用于防止内容尺寸的意外变化导致滚动位置进一步超出边界。

### applyBoundaryConditions

```dart
double applyBoundaryConditions(ScrollMetrics position, double value)
```

通过应用边界条件来确定越界滚动量。

由 [ScrollPosition.applyBoundaryConditions] 调用，而后者又由 [ScrollPosition.setPixels] 在 [ScrollPosition.pixels] 值更新前调用，用于确定偏移量中有多少应被限制掉并发送给 [ScrollPosition.didOverscrollBy]。

调用此方法时，`value` 参数保证不等于 `position` 参数的 [ScrollMetrics.pixels]。

此方法有可能在 `position` 描述的位置已经超出边界时被调用。在这种情况下，边界条件通常应只阻止超出边界程度进一步增大，而允许成功应用一个减小的量，从而（例如）使动画能够平滑地将超出边界的位置吸附回边界内。参见 [BallisticScrollActivity]。

此方法不得限制那些完全处于给定 `position` 所描述边界内的偏移量部分。

给定的 `position` 仅在此方法调用期间有效。不要保留其引用留待以后使用，因为这些值可能更新、可能不更新，也可能更新为反映完全无关的另一个可滚动对象。

## 示例

[BouncingScrollPhysics] 返回零。换句话说，它允许无阻碍地滚动超过边界。

[ClampingScrollPhysics] 返回该值超出位置或边界（取离内容更远的那个）的量。换句话说，它不允许滚动超过边界，但如果由于某种原因位置最终处于越界滚动状态，则允许从该状态往回滚动。

### applyPhysicsToUserOffset

```dart
double applyPhysicsToUserOffset(
  ScrollMetrics position,
  double offset,
)
```

供 [DragScrollActivity] 及其他用户驱动的活动使用，用于将 [DragUpdateDetails] 提供的以逻辑像素表示的偏移量，转换为要通过 [ScrollActivityDelegate.setPixels] 应用（从当前位置中减去）的增量。

部分 [ScrollPosition] 子类会用它在越界滚动情况下施加摩擦力。

此方法不得调整那些完全处于给定 `position` 所描述边界内的偏移量部分。

给定的 `position` 仅在此方法调用期间有效。不要保留其引用留待以后使用，因为这些值可能更新、可能不更新，也可能更新为反映完全无关的另一个可滚动对象。

### applyTo

```dart
ScrollPhysics applyTo(ScrollPhysics? ancestor)
```

将此 [ScrollPhysics] 实例与给定的物理效果组合。

返回的对象在本实例的物理效果有明确行为时使用本实例的效果，在没有明确行为时则委托给给定的 `ancestor` 对象的物理效果。

如果 [parent] 为 null，则此方法返回一个 [runtimeType] 相同的 [ScrollPhysics]，但其 [parent] 已被替换为 `ancestor`。

如果这个滚动物理效果对象已经有一个 parent，则此方法会递归应用，`ancestor` 会出现在现有 parent 链的末尾。

使用 null 参数调用此方法会复制当前对象。这样做效率不高。

{@tool snippet}

在下面的示例中，[applyTo] 方法用于组合两个 [ScrollPhysics] 对象的滚动物理效果。得到的 [ScrollPhysics] `x` 与 `y` 具有相同的行为。

```dart
final FooScrollPhysics x = const FooScrollPhysics().applyTo(const BarScrollPhysics());
const FooScrollPhysics y = FooScrollPhysics(parent: BarScrollPhysics());
```

{@end-tool}

## 实现 [applyTo]

创建自定义 [ScrollPhysics] 子类时，必须实现此方法。如果该物理效果类没有构造函数参数，那么实现此方法只需用 [buildParent] 构造出的 [parent] 调用构造函数即可，如下所示：

```dart
class MyScrollPhysics extends ScrollPhysics {
  const MyScrollPhysics({ super.parent });

  @override
  MyScrollPhysics applyTo(ScrollPhysics? ancestor) {
    return MyScrollPhysics(parent: buildParent(ancestor));
  }

  // ...
}
```

如果该物理效果类拥有构造函数参数，也必须在这里一并传给构造函数，以便创建出一个克隆对象。

另请参阅：

- [buildParent]，这是一个常用于为 [ScrollPhysics] 子类定义 [applyTo] 方法的实用方法。

### buildParent

```dart
ScrollPhysics? buildParent(ScrollPhysics? ancestor)
```

如果 [parent] 为 null，则返回 ancestor；否则递归构建一个以 [ancestor] 为 parent 的 ScrollPhysics。

此方法通常用于定义如下形式的 [applyTo] 方法：

```dart
class MyScrollPhysics extends ScrollPhysics {
  const MyScrollPhysics({ super.parent });

  @override
  MyScrollPhysics applyTo(ScrollPhysics? ancestor) {
    return MyScrollPhysics(parent: buildParent(ancestor));
  }

  // ...
}
```

### carriedMomentum

```dart
double carriedMomentum(double existingVelocity)
```

返回在重复快速滑动（fling）时所延续的速度。

当在同一方向再次施加一次滚动拖动时，这个函数会作用于已有的滚动速度上。

默认情况下，除 iOS 外的其他平台的物理效果不会延续动量。

### createBallisticSimulation

```dart
Simulation? createBallisticSimulation(
  ScrollMetrics position,
  double velocity,
)
```

返回一个从给定位置、以给定速度开始的弹道（ballistic）滚动模拟。

[ScrollPositionWithSingleContext] 在其 [ScrollPositionWithSingleContext.goBallistic] 方法中使用此方法。如果结果非空，[ScrollPositionWithSingleContext] 会用返回值开始一个 [BallisticScrollActivity]；否则会转而开始一个空闲活动。

给定的 `position` 仅在此方法调用期间有效。不要保留其引用留待以后使用，因为这些值可能更新、可能不更新，也可能更新为反映完全无关的另一个可滚动对象。

即使在用户看来是同一次弹道滚动的过程中，此方法也有可能在每一帧都被调用。例如，在 [ListView] 中，当先前处于屏幕外的条目进入视野并完成布局时，此方法可能会带着一个新的 [ScrollMetrics.maxScrollExtent] 被调用。方法的实现应确保：只要打算延续的仍是同一个弹道滚动运动，这些调用除了延续该运动之外，不应对物理效果产生其他副作用。

通常可以通过让 [Simulation] 符合"弹道飞行中的粒子"这一物理隐喻来确保这一点：作用在粒子上的力仅取决于其位置、速度和环境，而与当前时间或任何内部状态无关。这意味着 [Simulation.dx] 对时间的导数，应当能够被写成一个仅由 [Simulation.x]、[Simulation.dx] 以及构造 [Simulation] 时所用参数决定的数学函数，与时间本身无关。

### recommendDeferredLoading

```dart
bool recommendDeferredLoading(
  double velocity,
  ScrollMetrics metrics,
  BuildContext context,
)
```

提供一种启发式方法，用于判断是否应推迟执行开销较大的帧绑定任务。

`velocity` 参数可以是正数、负数或零。

`context` 参数通常指发起调用的 widget 的 [BuildContext]，例如 [ListView] 中某个 [Image] 组件的上下文。

这可用于判断是否应推迟对 viewport 中当前可见部分进行复杂数据的解码或获取，以避免执行那些在新一帧渲染完成前根本没有机会显示出来的工作。

例如，图片列表可以利用这一逻辑，将图片解码推迟到滚动速度足够慢、解码后的图片确实能够渲染到屏幕上时再进行。

默认实现是一种启发式方法：将当前滚动速度（以本地逻辑像素为单位）与窗口最长边（以物理像素为单位）进行比较。实现者可以通过重写此方法，并为可滚动 widget 提供自定义物理效果来改变这一启发式逻辑。例如，某个应用如果通过较大的透视变换改变了本地坐标系，就可以根据该变换是增大还是缩小了全局屏幕坐标系与本地可滚动坐标系之间的整体比例，来提供或激进或保守的启发式方法。

默认实现是无状态的，只提供某一时刻关于可滚动对象滚动速度的即时判断。对于一个以高速循环往复播放动画的可滚动对象，它总会返回 true。调用方应自行处理这种情况，或者编写一个跟踪连续调用中速度符号变化的自定义有状态实现。

此方法返回 true 表示当前滚动速度足够快，应当推迟那些会影响 UI 的高开销操作。

### shouldAcceptUserOffset

```dart
bool shouldAcceptUserOffset(ScrollMetrics position)
```

该可滚动对象是否应该允许用户调整滚动偏移量，例如通过拖动。如果 [allowUserScrolling] 为 false，则可滚动对象永远不允许用户输入改变滚动位置。

默认情况下，只有当 viewport 之外确实存在可显示的内容时，用户才能操纵滚动偏移量。

给定的 `position` 仅在此方法调用期间有效。不要保留其引用留待以后使用，因为这些值可能更新、可能不更新，也可能更新为反映完全无关的另一个可滚动对象。

### toleranceFor

```dart
Tolerance toleranceFor(ScrollMetrics metrics)
```

用于弹道模拟的容差（tolerance）。
