---
title: RouteTransitionRecord
slug: RouteTransitionRecord-class
---

一个 [Route] 包装接口，可以暂存起来，供 [TransitionDelegate] 决定其内部的 [Route] 应该如何过渡进入或离开屏幕。

## 实例属性

### isWaitingForEnteringDecision

无 setter
该路由是否正在等待关于如何进入屏幕的决策。

如果此属性为 true，该路由就需要一个关于如何过渡进入屏幕的明确决策。这一决策应该在 [TransitionDelegate.resolve] 中做出。

### isWaitingForExitingDecision

无 setter
该路由是否正在等待关于如何离开屏幕的决策。

如果此属性为 true，该路由就需要一个关于如何过渡离开屏幕的明确决策。这一决策应该在 [TransitionDelegate.resolve] 中做出。

### route

无 setter
获取被包装的 [Route]。

## 实例方法

### markForAdd

```dart
void markForAdd()
```

将 [route] 标记为不带过渡直接添加。

在 [TransitionDelegate.resolve] 期间，可以对一个正在进入的路由（即 [RouteTransitionRecord.isWaitingForEnteringDecision] 为 true 的路由）调用此方法，表示该路由应该不带动画过渡地被添加到 [Navigator] 上。

### markForComplete

```dart
void markForComplete([dynamic result])
```

将 [route] 标记为不带过渡直接完成。

在 [TransitionDelegate.resolve] 期间，可以对一个正在退出的路由调用此方法，表示该路由应该以提供的结果完成，并不带动画过渡地从 [Navigator] 中移除。

### markForPop

```dart
void markForPop([dynamic result])
```

将 [route] 标记为带过渡出栈。

在 [TransitionDelegate.resolve] 期间，可以对一个正在退出的路由调用此方法，表示该路由应该带动画过渡地从 [Navigator] 中出栈。

### markForPush

```dart
void markForPush()
```

将 [route] 标记为带过渡压入。

在 [TransitionDelegate.resolve] 期间，可以对一个正在进入的路由（即 [RouteTransitionRecord.isWaitingForEnteringDecision] 为 true 的路由）调用此方法，表示该路由应该带动画过渡地被压入 [Navigator]。

### markForRemove

```dart
void markForRemove()
```

将 [route] 标记为不带过渡直接移除。

在 [TransitionDelegate.resolve] 期间，可以对一个正在退出的路由调用此方法，表示该路由应该在不完成、也不带动画过渡的情况下从 [Navigator] 中移除。
