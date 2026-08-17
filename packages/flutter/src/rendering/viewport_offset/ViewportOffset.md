---
title: ViewportOffset
slug: ViewportOffset-class
---

视口内应显示内容的哪一部分。

[pixels] 值决定了视口用于选择要显示哪部分内容的滚动偏移量。当用户滚动视口时，此值会发生变化，从而改变所显示的内容。

此对象是一个 [Listenable]，当 [pixels] 变化时会通知其监听器。

另请参阅：

- [ScrollPosition]，一个常用的具体子类。
- [RenderViewportBase]，一个使用视口偏移量的渲染对象。

## 构造函数

### new

```dart
ViewportOffset()
```

默认构造函数。

允许子类直接构造此对象。

### fixed

```dart
ViewportOffset.fixed(double value)
```

使用给定的 [pixels] 值创建一个视口偏移量。

除非视口发出修正，否则 [pixels] 值不会改变。

### zero

```dart
ViewportOffset.zero()
```

创建一个 [pixels] 值为 0.0 的视口偏移量。

除非视口发出修正，否则 [pixels] 值不会改变。

## 实例属性

### allowImplicitScrolling

无设置器
是否允许视口隐式地改变 [pixels]，以响应对 [RenderObject.showOnScreen] 的调用。

举例来说，[RenderObject.showOnScreen] 用于在文本框获得焦点后将其完全带入屏幕内。此属性控制与此偏移量关联的视口是否允许改变该偏移量的 [pixels] 值来满足这类请求。

### hasPixels

无设置器
[pixels] 属性是否可用。

### pixels

无设置器
沿轴方向相反方向偏移子组件的像素数。

举例来说，如果轴方向为向下，则该像素值表示将子组件向屏幕*上方*移动的逻辑像素数。类似地，如果轴方向为向左，则该像素值表示将子组件向*右*移动的逻辑像素数。

当此值变化时（因 [correctBy] 而变化的情况除外），此对象会通知其监听器。

### userScrollDirection

无设置器
用户正试图改变 [pixels] 的方向，相对于视口的 [RenderViewportBase.axisDirection] 而言。

如果*用户*没有在滚动，即使（例如）当前有 [ScrollActivity] 正在为位置设置动画，此属性也会返回 [ScrollDirection.idle]。

此属性通过 [SliverConstraints.userScrollDirection] 暴露出来，供某些 Sliver 用于确定应如何响应滚动偏移的变化。举例来说，[RenderSliverFloatingPersistentHeader] 只有当 [userScrollDirection] 处于滚动偏移的正方向时，才会展开浮动应用栏。

{@macro flutter.rendering.ScrollDirection.sample}

## 实例方法

### animateTo

```dart
Future<void> animateTo(
  double to, {
  required Duration duration,
  required Curve curve,
})
```

将 [pixels] 从当前值以动画形式变化到给定值。

返回的 [Future] 会在动画结束时完成，无论动画是成功完成还是被提前中断。

`duration` 不能为零。要在不使用动画的情况下直接跳转到某个值，请使用 [jumpTo]。

### applyContentDimensions

```dart
bool applyContentDimensions(
  double minScrollExtent,
  double maxScrollExtent,
)
```

在视口内容范围确定时调用。

参数分别是最小和最大滚动范围。最小值应小于或等于最大值。对于 Sliver 而言，最小值应小于或等于零，最大值应大于或等于零。

最大滚动范围是从中减去了视口尺寸的值。举例来说，如果有 100.0 像素的可滚动内容，而视口高 80.0 像素，那么最小滚动范围通常为 0.0，最大滚动范围通常为 20.0，因为实际的滚动余量只有 20.0 像素。

如果应用内容范围改变了滚动偏移量，则返回 false。否则返回 true。如果返回 false，[RenderViewport] 将使用新的滚动偏移量重新进行布局，这一操作开销较大。（返回值回答的问题是"是否无条件接受了这些内容范围？"；如果新的范围改变了 [ViewportOffset] 实际的 [pixels] 值，那么视口就需要重新布局。）

每次 [RenderViewport] 进行布局时，此方法至少会被调用一次，即使各值均未改变。如果滚动偏移量被修正（即此方法返回 false），此方法可能会被多次调用。如果调用了 [applyViewportDimension]，此方法总是在其之后被调用。

### applyViewportDimension

```dart
bool applyViewportDimension(double viewportDimension)
```

在视口范围确定时调用。

参数是 [RenderViewport] 在主轴方向上的尺寸（例如，对垂直视口而言是高度）。

每一帧此方法都可能以相同的值被冗余调用。此方法在 [RenderViewport] 布局期间被调用。如果视口被配置为收缩包裹其内容，由于每次修正滚动偏移量时都会重复布局，此方法可能会被调用多次。

如果调用了此方法，它会在 [applyContentDimensions] 之前被调用；如果调用了此方法，[applyContentDimensions] 会在同一布局阶段中很快随后被调用。如果视口未被配置为收缩包裹其内容，则此方法只会在视口重新计算其尺寸时（即其父组件进行布局时）被调用，而不会在正常滚动期间被调用。

如果应用视口尺寸改变了滚动偏移量，则返回 false。否则返回 true。如果返回 false，[RenderViewport] 将使用新的滚动偏移量重新进行布局，这一操作开销较大。（返回值回答的问题是"是否无条件接受了这些视口尺寸？"；如果新的尺寸改变了 [ViewportOffset] 实际的 [pixels] 值，那么视口就需要重新布局。）

### correctBy

```dart
void correctBy(double correction)
```

对滚动偏移量应用一次布局期修正。

此方法应将 [pixels] 值改变 `correction`，但不应调用 [notifyListeners]。此方法在布局期间由 [RenderViewport] 调用，且在 [applyContentDimensions] 之前调用。此方法调用后，布局将被重新计算，这可能导致此方法被再次调用，不过这种情况应该非常少见。

另请参阅：

- [jumpTo]，用于在非布局期间改变滚动位置。[jumpTo] 会立即应用变化并通知其监听器。

### debugFillDescription

```dart
void debugFillDescription(List<String> description)
```

为供 [toString] 使用的给定描述添加额外信息。

此方法使子类更容易协同提供高质量的 [toString] 实现。[State] 基类上的 [toString] 实现会调用 [debugFillDescription]，从子类收集有用信息并纳入其返回值。

此方法的实现应以调用继承的方法开始，即 `super.debugFillDescription(description)`。

### jumpTo

```dart
void jumpTo(double pixels)
```

将 [pixels] 从当前值直接跳转到给定值，不使用动画，也不检查新值是否在有效范围内。

另请参阅：

- [correctBy]，用于在布局过程中改变当前偏移量，并将监听器通知延迟到布局结束之后。

### moveTo

```dart
Future<void> moveTo(
  double to, {
  Duration? duration,
  Curve? curve,
  bool? clamp,
})
```

如果 `duration` 为 null 或 [Duration.zero]，则调用 [jumpTo]；否则调用 [animateTo]。

如果调用了 [animateTo]，则 `curve` 默认为 [Curves.ease]。此存根实现会忽略 `clamp` 参数，但像 [ScrollPosition] 这样的子类会通过调整 `to` 来处理它，以防止过度滚动或滚动不足。
