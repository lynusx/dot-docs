---
title: TransitionRoute
slug: TransitionRoute-class
---

一个带有进入和退出过渡效果的路由。

另请参阅：

- [Route],其中记录了 `T` 泛型类型参数的含义。

## 构造函数

### new

```dart
TransitionRoute({RouteSettings? settings, bool? requestFocus})
```

创建一个在被压入或弹出时会为自身播放动画的路由。

## 实例属性

### allowSnapshotting

无 setter
{@template flutter.widgets.TransitionRoute.allowSnapshotting}
该路由过渡是否倾向于对正在进入/退出的路由进行快照动画处理。

当该值为 true 时,某些路由过渡效果（例如 Android 缩放页面过渡）会对正在进入和退出的路由进行快照。随后会对这些快照而不是底层 widget 播放动画,以提升过渡效果的性能。

这通常意味着,在路由动画播放期间,正在进入/退出路由上发生的动画可能会显得静止不动——除非它们是 hero 动画或某种在单独覆盖层中绘制的内容。
{@endtemplate}

### animation

无 setter
驱动该路由过渡效果以及前一个路由正向过渡效果的动画。

### completed

无 setter
只有在过渡本身完成、覆盖层条目已从导航器的覆盖层中移除之后,这个 future 才会完成。

这个 future 会在动画被终止（dismiss）后完成。这会晚于 [popped],因为 [popped] 通常会在路由刚被弹出、动画甚至还没开始时就已完成。

### controller

无 setter
该路由用于驱动过渡效果的动画控制器。

该动画本身通过 [animation] 属性暴露。

### debugLabel

无 setter
该路由的简短描述,用于调试。

### opaque

无 setter
{@template flutter.widgets.TransitionRoute.opaque}
在过渡完成后,该路由是否会遮挡之前的路由。

当一个不透明路由的进入过渡完成后,该路由后面的路由将不再被构建,以节省资源。
{@endtemplate}

### reverseTransitionDuration

无 setter
{@template flutter.widgets.TransitionRoute.reverseTransitionDuration}
反向过渡的持续时间。

默认情况下,反向过渡的持续时间与正向 [transitionDuration] 的值相同。
{@endtemplate}

### secondaryAnimation

无 setter
为压入该路由之上的路由所使用的动画。该动画让该路由能够与压入其上方的路由的进入和退出过渡效果相协调。

### transitionDuration

无 setter
{@template flutter.widgets.TransitionRoute.transitionDuration}
正向过渡的持续时间。

另请参阅：

- [reverseTransitionDuration],用于控制反向过渡的持续时间。
  {@endtemplate}

### willDisposeAnimationController

是否接管由 [createAnimationController] 创建的 [controller]。

如果为 true,当该 [controller] 不再需要时,该路由会调用 [AnimationController.dispose]。如果为 false,该 controller 应由其所有者自行负责销毁。

默认值为 `true`。

## 实例方法

### canTransitionFrom

```dart
bool canTransitionFrom(TransitionRoute<dynamic> previousRoute)
```

当该路由被压入到 [previousRoute] 之上,或该路由从 [previousRoute] 弹出时,如果 [previousRoute] 应该播放动画,则返回 true。

子类可以重写该方法,以限制需要协调过渡效果的路由集合。

如果该值为 true,并且 `previousRoute.canTransitionTo()` 也为 true,那么当该路由被压入到前一个路由之上时,前一个路由的 [ModalRoute.buildTransitions] 中的 `secondaryAnimation` 会从 0.0 运行到 1.0。类似地,如果该路由从 [previousRoute] 弹出,前一个路由的 `secondaryAnimation` 会从 1.0 运行到 0.0。

如果该值为 false,那么前一个路由的 [ModalRoute.buildTransitions] `secondaryAnimation` 值将始终为 kAlwaysDismissedAnimation。换句话说,当该路由被压入到 [previousRoute] 之上,或该路由从 [previousRoute] 弹出时,[previousRoute] 都不会播放动画。

默认返回 true。

另请参阅：

- [canTransitionTo],[previousRoute] 的该值必须为 true,其 [ModalRoute.buildTransitions] 中的 `secondaryAnimation` 才会运行。

### canTransitionTo

```dart
bool canTransitionTo(TransitionRoute<dynamic> nextRoute)
```

当 [nextRoute] 被压入到该路由之上,或 [nextRoute] 从该路由弹出时,如果该路由支持运行过渡动画,则返回 true。

子类可以重写该方法,以限制需要协调过渡效果的路由集合。

如果该值为 true,并且 `nextRoute.canTransitionFrom()` 也为 true,那么当 [nextRoute] 被压入到该路由之上时,[ModalRoute.buildTransitions] 中的 `secondaryAnimation` 会从 0.0 运行到 1.0。类似地,如果 [nextRoute] 从该路由弹出,`secondaryAnimation` 会从 1.0 运行到 0.0。

如果该值为 false,该路由的 [ModalRoute.buildTransitions] `secondaryAnimation` 参数值将为 [kAlwaysDismissedAnimation]。换句话说,当 [nextRoute] 被压入到该路由之上,或 [nextRoute] 从该路由弹出时,该路由都不会播放动画。

默认返回 true。

另请参阅：

- [canTransitionFrom],[nextRoute] 的该值必须为 true,[ModalRoute.buildTransitions] 中的 `secondaryAnimation` 才会运行。

### createAnimation

```dart
Animation<double> createAnimation()
```

用于创建一个动画,该动画暴露由 [createAnimationController()] 创建的动画控制器所控制过渡效果的当前进度。

### createAnimationController

```dart
AnimationController createAnimationController()
```

用于创建驱动该路由从前一个路由过渡进入、以及从该路由回到前一个路由过渡效果的动画控制器。

如果 [willDisposeAnimationController] 为 `true`,返回的 controller 会通过 [AnimationController.dispose] 被销毁。

### createSimulation

```dart
Simulation? createSimulation({required bool forward})
```

创建驱动该路由过渡动画的 simulation。

默认情况下,该方法返回 null,表示该路由不使用 simulation,而是通过 [transitionDuration] 和控制器的曲线,调用 [AnimationController.forward] 或 [AnimationController.reverse] 来启动过渡。

子类可以重写该方法,返回一个非空的 [Simulation]。在这种情况下,[controller] 会改为使用提供的 simulation,通过 [AnimationController.animateWith] 或 [AnimationController.animateBackWith] 来驱动过渡动画,并将 [Simulation.x] 转发给 [animation] 的值。此时 [controller] 的曲线和 [transitionDuration] 会被忽略。

每次导航器压入或弹出该路由时,都会调用该方法。`forward` 参数表示过渡的方向：路由被压入时为 true,被弹出时为 false。

### debugTransitionCompleted

```dart
bool debugTransitionCompleted()
```

如果过渡已完成,则返回 true。

它等价于 [completed] 返回的 future 是否已完成。

该方法只有在启用了断言（assert）时才有效。否则始终返回 false。
