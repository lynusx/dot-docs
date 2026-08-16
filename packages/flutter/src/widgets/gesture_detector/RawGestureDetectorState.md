---
title: RawGestureDetectorState
slug: RawGestureDetectorState-class
---

[RawGestureDetector] 的状态。

## 实例方法

### replaceGestureRecognizers

```dart
void replaceGestureRecognizers(
  Map<Type, GestureRecognizerFactory> gestures,
)
```

该方法可以在构建阶段之后、手势检测器最近的后代 [RenderObjectWidget] 布局期间调用，用于更新当前生效的手势识别器列表。

典型的使用场景是 [Scrollable]：它把自身的视口（viewport）放在其手势检测器中，随后需要知道该视口及其子组件的尺寸，才能确定是否应启用该手势检测器。

传入的参数应遵循与 [RawGestureDetector.gestures] 相同的约定，其作用相当于对该值的临时替换，直到下一次构建为止。

### replaceSemanticsActions

```dart
void replaceSemanticsActions(Set<SemanticsAction> actions)
```

该方法可以在渲染对象创建之后调用，用于过滤可用的语义操作（semantic action）列表。

实际的过滤发生在下一帧，如果当前没有待处理的帧，则会安排一帧。

[Scrollable] 使用该方法配置系统无障碍工具，使其知晓某个列表可以向哪个方向滚动。

如果从未调用过该方法，则不会对操作进行过滤。若要过滤的操作列表发生变化，必须再次调用该方法。
