---
title: Visibility
slug: Visibility-class
---

是否显示或隐藏子组件。

默认情况下，[visible] 属性控制 [child] 是否包含在子树中；当它不 [visible] 时，会改为包含 [replacement] 子组件（通常是一个零尺寸的盒子）。

可以使用多种标志来精细调整子组件被隐藏的具体方式。（不建议动态更改这些标志，因为这可能导致 [child] 子树被重建，从而丢弃子树中的任何状态。通常只应动态更改 [visible] 标志。）

以下这些组件各自提供了此组件部分方面的功能：

- [Opacity]，可以阻止其子组件被绘制。
- [Offstage]，可以阻止其子组件参与布局或被绘制。
- [TickerMode]，可以阻止其子组件参与动画。
- [ExcludeSemantics]，可以将子组件对无障碍工具隐藏。
- [IgnorePointer]，可以禁用与子组件的触摸交互。

隐藏子组件并不一定需要使用此组件。隐藏子组件最简单的方式就是干脆不包含它；如果*必须*提供一个子组件（例如因为父组件是 [StatelessWidget]），则可以用 [SizedBox.shrink] 替代原本要包含的子组件。

另请参阅：

- [AnimatedSwitcher]，可以在子树变化时从一个子组件淡入淡出到下一个。
- [AnimatedCrossFade]，可以在两个特定子组件之间淡入淡出。
- [SliverVisibility]，此组件对应的 sliver 版本。

## 构造函数

### new

```dart
const Visibility({
  Key? key,
  required Widget child,
  Widget replacement = const SizedBox.shrink(),
  bool visible = true,
  bool maintainState = false,
  bool maintainAnimation = false,
  bool maintainSize = false,
  bool maintainSemantics = false,
  bool maintainInteractivity = false,
  bool maintainFocusability = false,
})
```

控制给定的 [child] 是否 [visible]。

只有在设置了 [maintainSize] 的情况下，才能设置 [maintainSemantics] 和 [maintainInteractivity] 参数。

只有在设置了 [maintainAnimation] 的情况下，才能设置 [maintainSize] 参数。

只有在设置了 [maintainState] 的情况下，才能设置 [maintainAnimation] 参数。

### maintain

```dart
const Visibility.maintain({
  Key? key,
  required Widget child,
  bool visible = true,
})
```

控制给定的 [child] 是否 [visible]。

这等价于默认的 [Visibility] 构造函数，并将所有 "maintain" 字段都设置为 true。此构造函数应该用来替代仅取值 `0.0` 或 `1.0` 的 [Opacity] 组件，因为它在完全不透明时可以避免额外的合成开销。

## 静态方法

### of

```dart
bool of(BuildContext context)
```

根据组件树中祖先的 [Visibility] 元素，判断树中某个元素的可见性状态。

如果祖先树中存在一个或多个 [Visibility] 组件，只有当所有这些组件的 [visible] 都设置为 true 时，此方法才会返回 true。如果在指定 build context 的祖先树中不存在 [Visibility] 组件，此方法将返回 true。

此调用会为指定的 context 注册一个对祖先树中任何 [Visibility] 元素的依赖，这样一来，一旦其中任何一个的可见性发生变化，指定的 context 就会被重建。

## 实例属性

### child

根据 [visible] 控制的、用于显示或隐藏的组件。

{@macro flutter.widgets.ProxyWidget.child}

### maintainAnimation

在 [child] 子树不 [visible] 时，是否维持其内部的动画。

要设置此项，也必须设置 [maintainState]。

在组件不可见时保持动画运行，比仅仅维持状态开销更大。

一个有用的场景是：子树正在配合 [AnimationController] 对其布局进行同步动画，并且该布局的结果被用来影响其他逻辑。如果此标志为 false，则 [child] 子树内托管的任何 [AnimationController] 都会在 [visible] 为 false 期间被静默。

如果此属性为 true，则不会使用 [TickerMode] 组件。

如果此属性为 false，则 [maintainSize] 也必须为 false。

动态更改此值可能导致子树的当前状态丢失（如果 [visible] 为 true，则会立即创建一个带有新 [State] 对象的新子树实例）。

### maintainFocusability

是否允许组件在隐藏时接收焦点。仅在 [visible] 为 false 时生效。

要将其设置为 true，也必须将 [maintainState] 设置为 true。

默认情况下，[maintainFocusability] 为 false，此时当此组件不 [visible] 时，焦点事件无法到达 [child]，因为会使用 [ExcludeFocus] 组件将子树从焦点树中排除。如果将此标志设置为 true，则焦点事件会到达子树。

### maintainInteractivity

是否允许组件在隐藏时具有交互性。

要设置此项，也必须设置 [maintainSize]。

默认情况下，[maintainInteractivity] 为 false，此时当组件对用户隐藏时，触摸事件无法到达 [child]。如果将此标志设置为 true，触摸事件仍会被传递过去。

### maintainSemantics

在组件隐藏时（例如出于无障碍需要），是否维持其语义信息。

要设置此项，也必须设置 [maintainSize]。

默认情况下，[maintainSemantics] 为 false，此时当 [child] 对用户隐藏时，无障碍工具无法感知到它。如果将此标志设置为 true，无障碍工具会将该组件报告为仍然存在。

### maintainSize

是否为组件原本所在的位置维持空间占位。

要设置此项，也必须设置 [maintainAnimation] 和 [maintainState]。

在组件不 [visible] 时维持其尺寸，开销并不比仅保持动画运行（而不维持尺寸）明显更高；在某些情况下，如果子树结构简单且 [visible] 属性频繁切换，这样做甚至可能开销更低一些，因为它避免了在 [visible] 属性切换时触发布局变化。如果 [child] 子树并不简单，那么干脆不维持状态（参见 [maintainState]）的开销会显著更低。

如果此属性为 false，则会使用 [Offstage]。

如果此属性为 false，则 [maintainSemantics] 和 [maintainInteractivity] 也必须为 false。

动态更改此值可能导致子树的当前状态丢失（如果 [visible] 为 true，则会立即创建一个带有新 [State] 对象的新子树实例）。

另请参阅：

- [AnimatedOpacity] 和 [FadeTransition]，它们对透明度应用动画，可实现更细腻的效果。

### maintainState

在 [child] 子树不 [visible] 时，是否维持其 [State] 对象。

维持子树的状态可能开销较大（因为这意味着所有对象仍留在内存中，其资源不会被释放）。只有在无法按需重新创建状态时，才应维持它。一个需要维持状态的例子是：如果子树包含一个 [Navigator]，因为该组件维护着复杂的状态，无法即时重新创建。

如果此属性为 true，则会使用 [Offstage] 组件来隐藏子组件，而不是用 [replacement] 替换它。

如果此属性为 false，则 [maintainAnimation] 也必须为 false。

如果此属性为 false，则 [maintainFocusability] 也必须为 false。

动态更改此值可能导致子树的当前状态丢失（如果 [visible] 为 true，则会立即创建一个带有新 [State] 对象的新子树实例）。

### replacement

在子组件不 [visible] 时使用的组件，前提是没有设置任何 `maintain` 标志（特别是 [maintainState]）。

正常行为是用一个零尺寸的盒子（[SizedBox.shrink]）替换该组件。

另请参阅：

- [AnimatedCrossFade]，它可以在两个子组件之间做动画过渡。

### visible

在显示或隐藏 [child] 之间切换。

无论 [visible] 属性处于什么状态，`maintain` 标志都应设置为相同的值，否则它们将无法正常工作（具体来说，一旦任何 `maintain` 标志发生变化，无论 [maintainState] 的状态如何，状态都会丢失，因为这样做会导致子树结构发生变化）。

除非设置了 [maintainState]，否则 [child] 子树在隐藏期间会被销毁（从树中移除）。
