---
title: DragGestureRecognizer
slug: DragGestureRecognizer-class
---

识别移动手势。

与 [MultiDragGestureRecognizer] 不同，[DragGestureRecognizer] 为其监听的所有指针识别单一的手势序列，这意味着无论屏幕上有多少个指针接触，该识别器在任意给定时刻最多只有一个拖动序列处于活动状态。

[DragGestureRecognizer] 不应直接使用。请改用其子类之一来识别特定类型的拖动手势。

[DragGestureRecognizer] 只有在至少存在一个非空回调时才会参与指针事件的竞争。如果没有任何回调，它就是一个空操作。

另请参阅：

- [HorizontalDragGestureRecognizer]，用于左右拖动。
- [VerticalDragGestureRecognizer]，用于上下拖动。
- [PanGestureRecognizer]，用于不限定单一轴向的拖动。

## 构造函数

### new

```dart
DragGestureRecognizer({
  Object? debugOwner,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  MultitouchDragStrategy multitouchDragStrategy =
      MultitouchDragStrategy.latestPointer,
  GestureVelocityTrackerBuilder velocityTrackerBuilder = _defaultBuilder,
  bool onlyAcceptDragOnThreshold = false,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter = _defaultButtonAcceptBehavior,
})
```

初始化该对象。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### debugLastPendingEventTimestamp

无设置器
启用断言时，返回该识别器最后一次追踪到的待处理事件时间戳。

否则返回 null。

此获取器仅用于框架单元测试。应用程序不应依赖其值。

### dragStartBehavior

配置传递给 [onStart] 的偏移量的行为。

若设置为 [DragStartBehavior.start]，则在该手势识别器赢得竞技场（arena）的那一刻，[onStart] 回调会以该时刻指针的位置被调用。若设置为 [DragStartBehavior.down]，[onStart] 会以该指针第一次检测到按下事件时的位置被调用。当竞技场中没有其他手势与此手势竞争时，这两种设置的行为没有区别。

关于手势竞技场的更多信息，请参阅：https://flutter.dev/to/gesture-disambiguation

默认情况下，拖动起始行为为 [DragStartBehavior.start]。

## 示例：

[HorizontalDragGestureRecognizer] 与 [VerticalDragGestureRecognizer] 相互竞争。一根手指以偏移量 (500.0, 500.0) 按下屏幕，随后在 [HorizontalDragGestureRecognizer] 赢得竞技场之前移动到位置 (510.0, 500.0)。若 [dragStartBehavior] 设置为 [DragStartBehavior.down]，则 [onStart] 回调会以位置 (500.0, 500.0) 被调用；若改为设置为 [DragStartBehavior.start]，则 [onStart] 会以位置 (510.0, 500.0) 被调用。

### globalDistanceMoved

无设置器
在拖动方向上，指针在屏幕全局坐标空间中移动的距离。

如果拖动仅允许沿某一固定轴进行，该值可能为负数，以区分拖动的方向。

### lastPosition

无设置器
最近收到的指针事件的本地和全局偏移量。

它用于创建 [DragEndDetails]，后者提供有关拖动手势结束时的信息。

### maxFlingVelocity

快速滑动（fling）速度的大小会被限制到此值。

如果为 null，则使用 [kMaxFlingVelocity]。

### minFlingDistance

输入指针拖动被判定为快速滑动（fling）手势所需的最小移动距离。

该值通常与沿滚动轴移动的距离进行比较。如果为 null，则使用 [kTouchSlop]。

### minFlingVelocity

输入指针拖动被判定为快速滑动（fling）所需的最小速度。

该值通常与快速滑动手势沿滚动轴方向的速度大小进行比较。如果为 null，则使用 [kMinFlingVelocity]。

### multitouchDragStrategy

{@template flutter.gestures.monodrag.DragGestureRecognizer.multitouchDragStrategy}
配置多点触控设备上的多指拖动策略。

若设置为 [MultitouchDragStrategy.latestPointer]，拖动手势识别器只会追踪最近一个活动的（被该识别器接受的）指针，效果如同只有一根手指在拖动。

若设置为 [MultitouchDragStrategy.averageBoundaryPointers]，所有活动指针都会被追踪，结果由边界指针计算得出。

若设置为 [MultitouchDragStrategy.sumAllPointers]，所有活动指针会被一起追踪，滚动偏移量为所有活动指针偏移量之和。
{@endtemplate}

默认情况下，策略为 [MultitouchDragStrategy.latestPointer]。

另请参阅：

- [MultitouchDragStrategy]，定义了几种不同的多指拖动策略。

### onCancel

先前触发 [onDown] 的指针未能完成手势。

另请参阅：

- [allowedButtonsFilter]，用于决定允许哪个按钮。

### onDown

某个指针以主按钮接触了屏幕，并可能即将开始移动。

指针的位置会通过回调的 `details` 参数提供，该参数是一个 [DragDownDetails] 对象。

另请参阅：

- [allowedButtonsFilter]，用于决定允许哪个按钮。
- [DragDownDetails]，作为该回调的参数被传入。

### onEnd

{@template flutter.gestures.monodrag.DragGestureRecognizer.onEnd}
先前以主按钮接触屏幕并处于移动状态的指针，已不再接触屏幕，并且在停止接触屏幕时以特定速度移动。
{@endtemplate}

速度会通过回调的 `details` 参数提供，该参数是一个 [DragEndDetails] 对象。

如果该手势识别器识别的是单一轴向上的移动（[VerticalDragGestureRecognizer] 或 [HorizontalDragGestureRecognizer]），则 `details` 只会反映该轴向上的移动，其 [DragEndDetails.primaryVelocity] 为非空值。如果该手势识别器识别所有方向上的移动（[PanGestureRecognizer]），则 `details` 会反映两个轴向上的移动，其 [DragEndDetails.primaryVelocity] 为 null。

另请参阅：

- [allowedButtonsFilter]，用于决定允许哪个按钮。
- [DragEndDetails]，作为该回调的参数被传入。

### onStart

{@template flutter.gestures.monodrag.DragGestureRecognizer.onStart}
某个指针以主按钮接触了屏幕，并已开始移动。
{@endtemplate}

指针的位置会通过回调的 `details` 参数提供，该参数是一个 [DragStartDetails] 对象。此位置由 [dragStartBehavior] 决定。

另请参阅：

- [allowedButtonsFilter]，用于决定允许哪个按钮。
- [DragStartDetails]，作为该回调的参数被传入。

### onUpdate

{@template flutter.gestures.monodrag.DragGestureRecognizer.onUpdate}
以主按钮接触屏幕并处于移动状态的指针，再次发生了移动。
{@endtemplate}

自上次更新以来指针移动的距离会通过回调的 `details` 参数提供，该参数是一个 [DragUpdateDetails] 对象。

如果该手势识别器识别的是单一轴向上的移动（[VerticalDragGestureRecognizer] 或 [HorizontalDragGestureRecognizer]），则 `details` 只会反映该轴向上的移动，其 [DragUpdateDetails.primaryDelta] 为非空值。如果该手势识别器识别所有方向上的移动（[PanGestureRecognizer]），则 `details` 会反映两个轴向上的移动，其 [DragUpdateDetails.primaryDelta] 为 null。

另请参阅：

- [allowedButtonsFilter]，用于决定允许哪个按钮。
- [DragUpdateDetails]，作为该回调的参数被传入。

### onlyAcceptDragOnThreshold

是否要求先达到拖动阈值才能分发任何拖动回调。

当指针移动的全局距离在相关轴向上超过了定义的阈值时，即视为达到拖动阈值——对 [VerticalDragGestureRecognizer] 而言是 y 轴，对 [HorizontalDragGestureRecognizer] 而言是 x 轴，对 [PanGestureRecognizer] 而言则是整个平面。[VerticalDragGestureRecognizer] 与 [HorizontalDragGestureRecognizer] 的阈值均由 [computeHitSlop] 计算得出，而 [PanGestureRecognizer] 则使用 [computePanSlop]。

若为 true，只有当该识别器已赢得竞技场且已达到拖动阈值时，才会分发拖动回调。

若为 false，则该识别器一旦赢得竞技场，就会立即分发拖动回调。

该值默认为 false。

### velocityTrackerBuilder

决定在添加新指针时，针对潜在的拖动手势使用哪种速度估算方法。

为了估算手势的速度，[DragGestureRecognizer] 会在 [addAllowedPointer] 中开始追踪新指针时调用 [velocityTrackerBuilder]，并将该指针后续的更新添加到所得到的速度追踪器中，直至该手势识别器停止追踪该指针为止。通过更改此 [GestureVelocityTrackerBuilder] 所返回的速度追踪器类型，你可以为每个被允许添加的指针指定不同的速度估算策略。

若未指定，默认的 [velocityTrackerBuilder] 会为每个新添加的指针创建一个新的 [VelocityTracker]。

另请参阅：

- [VelocityTracker]，一种速度追踪器，对最近 20 个指针数据样本使用最小二乘估算法。它是一种综合性能良好的速度追踪器，也是默认使用的追踪器。
- [IOSScrollViewFlingVelocityTracker]，一种专用速度追踪器，用于确定 iOS 上 [Scrollable] 的初始快速滑动速度，以匹配该平台的原生行为。

## 实例方法

### considerFling

```dart
DragEndDetails? considerFling(
  VelocityEstimate estimate,
  PointerDeviceKind kind,
)
```

判断某个手势是否为快速滑动（fling），若是，则给出其有效速度。

快速滑动手势会以某个速度调用其手势结束回调，从而让回调的提供者可以据此做出响应，例如以惯性方式延续该手势。

### hasSufficientGlobalDistanceToAccept

```dart
bool hasSufficientGlobalDistanceToAccept(
  PointerDeviceKind pointerDeviceKind,
  double? deviceTouchSlop,
)
```

判断 [globalDistanceMoved] 是否足够大，从而可以接受该手势。

若此方法返回 `true`，意味着该识别器应在手势竞技场中宣告获胜。

### isFlingGesture

```dart
bool isFlingGesture(
  VelocityEstimate estimate,
  PointerDeviceKind kind,
)
```

根据速度判断某个手势是否为快速滑动（fling）。

快速滑动手势会以某个速度调用其手势结束回调，从而让回调的提供者可以据此做出响应，例如以惯性方式延续该手势。
