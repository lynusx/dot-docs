---
title: ScrollActivity
slug: ScrollActivity-class
---

拖动、抛掷等滚动活动的基类。

另请参阅：

- [ScrollPosition]：使用 [ScrollActivity] 对象来管理 [Scrollable] 的 [ScrollPosition]。

## 构造函数

### new

```dart
ScrollActivity(ScrollActivityDelegate _delegate)
```

为子类初始化 [delegate]。

## 实例属性

### delegate

无 setter
该活动用于驱动滚动视图的委托对象。

### isScrolling

无 setter
执行该活动是否构成滚动。

例如，可用于判断用户滚动方向（参见 [ScrollPosition.userScrollDirection]）是否为 [ScrollDirection.idle]。

另请参阅：

- [shouldIgnorePointer]：控制该活动进行期间是否允许指针事件。
- [UserScrollNotification]：暴露该状态。

### shouldIgnorePointer

无 setter
执行该活动期间，滚动视图是否应忽略指针事件。

另请参阅：

- [isScrolling]：描述该活动是否被视为代表用户交互。

### velocity

无 setter
如果适用，表示该活动当前滚动偏移量独立变化的速度（即不受拖动手势等外部刺激影响），单位为逻辑像素每秒。

## 实例方法

### applyNewDimensions

```dart
void applyNewDimensions()
```

当正在执行该活动的滚动视图度量发生变化时调用。

### dispatchOverscrollNotification

```dart
void dispatchOverscrollNotification(
  ScrollMetrics metrics,
  BuildContext context,
  double overscroll,
)
```

用给定的度量和 overscroll 值派发一个 [OverscrollNotification]。

### dispatchScrollEndNotification

```dart
void dispatchScrollEndNotification(
  ScrollMetrics metrics,
  BuildContext context,
)
```

用给定的度量和 overscroll 值派发一个 [ScrollEndNotification]。

### dispatchScrollStartNotification

```dart
void dispatchScrollStartNotification(
  ScrollMetrics metrics,
  BuildContext? context,
)
```

用给定的度量派发一个 [ScrollStartNotification]。

### dispatchScrollUpdateNotification

```dart
void dispatchScrollUpdateNotification(
  ScrollMetrics metrics,
  BuildContext context,
  double scrollDelta,
)
```

用给定的度量和滚动增量（scroll delta）派发一个 [ScrollUpdateNotification]。

### dispose

```dart
void dispose()
```

在滚动视图停止执行该活动时调用。

### resetActivity

```dart
void resetActivity()
```

当 [ScrollActivityDelegate] 改变类型时（例如从 Android 风格的滚动位置切换到 iOS 风格的滚动位置）调用。如果该活动在两种模式下的表现有所不同，就应该通知 position 以适当方式重新开始该活动。

例如，[BallisticScrollActivity] 的实现会调用 [ScrollActivityDelegate.goBallistic]。

### updateDelegate

```dart
void updateDelegate(ScrollActivityDelegate value)
```

更新该活动与 [ScrollActivityDelegate] 的关联。

只应在某个活动从一个失效（或即将失效）的 [ScrollActivityDelegate] 对象转移到新对象时调用此方法。
