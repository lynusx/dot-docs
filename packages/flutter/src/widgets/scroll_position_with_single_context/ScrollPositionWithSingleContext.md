---
title: ScrollPositionWithSingleContext
slug: ScrollPositionWithSingleContext-class
---

管理单个 [ScrollContext] 滚动活动的滚动位置。

这个类是 [ScrollPosition] 逻辑的具体子类，处理单个 [ScrollContext](例如 [Scrollable])。该类的实例会管理 [ScrollActivity] 实例，这些实例决定了 [Scrollable] 的 [Viewport] 中哪些内容可见。

{@macro flutter.widgets.scrollPosition.listening}

另请参阅：

- [ScrollPosition]，它定义了 [Scrollable] 内位置的底层模型，但不关心该位置是如何变化的。
- [ScrollView] 及其子类（例如 [ListView]），它们使用 [ScrollPositionWithSingleContext] 来管理各自的滚动位置。
- [ScrollController]，它可以操控一个或多个 [ScrollPosition]，并将 [ScrollPositionWithSingleContext] 作为滚动位置的默认类。

## 构造函数

### new

```dart
ScrollPositionWithSingleContext({
  required ScrollPhysics physics,
  required ScrollContext context,
  double? initialPixels = 0.0,
  bool keepScrollOffset,
  ScrollPosition? oldPosition,
  String? debugLabel,
})
```

创建一个使用 [ScrollActivity] 对象来管理自身行为的 [ScrollPosition] 对象。

`initialPixels` 参数可以为 null，但在这种情况下，必须在调用 [applyNewDimensions] 时立即使用 [correctPixels] 设置该值，然后再调用该方法的继承实现。

如果 [keepScrollOffset] 为 true（默认值），当前滚动偏移量会通过 [PageStorage] 保存，并在该滚动位置对应的可滚动组件被重新创建时恢复。

## 实例方法

### goBallistic

```dart
void goBallistic(double velocity)
```

override
启动一个由物理效果驱动的模拟，以某个特定速度开始，使 [pixels] 位置稳定下来。

该方法委托给 [ScrollPhysics.createBallisticSimulation]，当当前位置超出边界时，通常会提供一个回弹模拟；当位置在边界内但速度不为零时，则提供一个摩擦力模拟。

速度的单位应为逻辑像素每秒。

### updateUserScrollDirection

```dart
void updateUserScrollDirection(ScrollDirection value)
```

将 [userScrollDirection] 设置为给定的值。

如果该值发生了变化，则会派发一个 [UserScrollNotification]。
