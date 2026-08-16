---
title: ValueListenableBuilder
slug: ValueListenableBuilder-class
---

一个内容始终与 [ValueListenable] 保持同步的组件。

给定一个 [ValueListenable<T>] 和一个根据 `T` 的具体值构建组件的 [builder]，此类会自动将自身注册为该 [ValueListenable] 的监听器，并在值发生变化时用更新后的值调用 [builder]。

{@youtube 560 315 https://www.youtube.com/watch?v=s-ZG-jS5QHQ}

## 性能优化

如果你的 [builder] 函数中包含一个不依赖于 [ValueListenable] 值的子树，那么只构建该子树一次，而不是在每个动画帧都重建它，会更高效。

如果你将预先构建好的子树作为 [child] 参数传入，[ValueListenableBuilder] 会将它传回给你的 [builder] 函数，以便你将其纳入构建结果中。

使用这种预构建子组件完全是可选的，但在某些情况下可以显著提升性能，因此是一种值得推荐的做法。

{@tool dartpad}
此示例展示了在一个计数器应用中，如何使用 [ValueListenableBuilder] 来替代对整个 [Scaffold] 调用 setState。

** See code in examples/api/lib/widgets/value_listenable_builder/value_listenable_builder.0.dart **
{@end-tool}

另请参阅：

- [AnimatedBuilder]，它同样可以基于 [Listenable] 触发重建，但不会像 [ValueListenable] 那样回传一个具体的值。
- [NotificationListener]，它让你可以根据来自后代组件的 [Notification] 来重建，而不是根据你直接持有引用的 [ValueListenable]。
- [StreamBuilder]，在更高级的使用场景中，builder 可以依赖于 [Stream] 而不是 [ValueListenable]。
- [TweenAnimationBuilder]，它可以基于 [Tween] 为组件中的值添加动画。

## 构造函数

### new

```dart
const ValueListenableBuilder({
  Key? key,
  required ValueListenable<T> valueListenable,
  required ValueWidgetBuilder<T> builder,
  Widget? child,
})
```

创建一个 [ValueListenableBuilder]。

[child] 是可选的，但如果组件子树中有部分不依赖于 [valueListenable] 的值，使用它是一种值得推荐的做法。

## 实例属性

### builder

一个 [ValueWidgetBuilder]，根据 [valueListenable] 的值构建组件。

可以将来自 [child] 参数、不依赖于 [valueListenable] 值的组件子树，纳入返回的组件树中。

### child

一个不依赖于 [valueListenable] 的组件，会被传回给 [builder]。

此参数是可选的，如果 [builder] 构建的整个组件子树都依赖于 [valueListenable] 的值，则可以为 null。例如，当 [valueListenable] 是一个 [String]，而 [builder] 返回一个显示当前 [String] 值的 [Text] 组件时，[child] 就没有什么用处。

### valueListenable

构建时所依赖的 [ValueListenable]，其值决定了构建结果。

此组件并不保证 [ValueListenable] 的值不为 null，因此你的 [builder] 可能需要处理 null 值的情况。
