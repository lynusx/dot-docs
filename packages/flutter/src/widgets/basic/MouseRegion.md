---
title: MouseRegion
slug: MouseRegion-class
---

一个跟踪鼠标移动的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=1oF3pI5umck}

当需要比较鼠标指针在本帧和上一帧所悬停的对象列表时，会使用 [MouseRegion]。这包括进入事件、离开事件和鼠标光标。

要监听通用的指针事件，请使用 [Listener]，或者更推荐使用 [GestureDetector]。

## 布局行为

_关于盒模型布局的入门介绍，请参阅 [BoxConstraints]。_

如果该组件有子组件，则由子组件决定尺寸调整行为。如果没有子组件，它会扩展以适应父组件。

{@tool dartpad}
本示例让一个 [Container] 对鼠标指针进入做出反应，显示进入和离开的次数。

** See code in examples/api/lib/widgets/basic/mouse_region.0.dart **
{@end-tool}

另请参阅：

- [Listener]，一个类似的组件，用于在指针按下按钮时跟踪指针事件。

## 构造函数

### new

```dart
const MouseRegion({
  Key? key,
  PointerEnterEventListener? onEnter,
  PointerExitEventListener? onExit,
  PointerHoverEventListener? onHover,
  MouseCursor cursor = MouseCursor.defer,
  bool opaque = true,
  HitTestBehavior? hitTestBehavior,
  Widget? child,
})
```

创建一个将鼠标事件转发给回调的组件。

默认情况下，所有回调都为空，[cursor] 为 [MouseCursor.defer]，[opaque] 为 true。

## 实例属性

### cursor

悬停在该区域上方的鼠标指针所使用的鼠标光标。

当鼠标进入该区域时，其光标会变为 [cursor]。当鼠标离开该区域时，光标由新位置处所在的区域决定。

[cursor] 默认为 [MouseCursor.defer]，将光标的选择权交给命中测试顺序中其后面的下一个区域。

### hitTestBehavior

在命中测试期间应如何表现。

如果为 null，默认为 [HitTestBehavior.opaque]。

### onEnter

当鼠标指针进入该组件时触发。

当指针（无论是否按下按钮）开始被该组件的区域所包含时，会触发这个回调。更具体地说，以下情形会触发该回调：

- 该组件出现在了一个指针下方。
- 该组件移动到了一个指针下方。
- 一个新的指针被添加到了该组件内的某个位置。
- 一个已存在的指针移动进入了该组件。

这个回调不一定总有对应的 [onExit] 与之匹配。如果 [MouseRegion] 在被指针悬停时被卸载，该组件的 [onExit] 回调将永远不会被调用。更多细节请参阅 [onExit]。

{@template flutter.widgets.MouseRegion.onEnter.triggerTime}
这个回调的触发时机总是在帧与帧之间：要么在帧后回调（post-frame callbacks）期间，要么在指针事件的回调期间。
{@endtemplate}

另请参阅：

- [onExit]，当鼠标指针离开该区域时触发。
- [MouseTrackerAnnotation.onEnter]，该回调内部就是通过它实现的。

### onExit

当鼠标指针离开该组件、且该组件仍处于挂载状态时触发。

当指针（无论是否按下按钮）不再被该组件的区域所包含时，会触发这个回调，但如果离开是由该组件消失引起的，则不会触发。更具体地说，以下情形会触发该回调：

- 一个正悬停在该组件上的指针移开了。
- 一个正悬停在该组件上的指针被移除了。
- 该组件（正被某个指针悬停）自身移开了。

而以下情形则__不会__触发该回调：

- 该组件（正被某个指针悬停）自身消失了。

这意味着 [MouseRegion.onExit] 不一定总有对应的 [MouseRegion.onEnter] 与之匹配。

这个限制旨在防止一种常见的误用：如果在 [MouseRegion.onExit] 期间调用 [State.setState] 而没有检查该组件是否仍处于挂载状态，就会发生异常。这是因为该回调是在帧后阶段触发的，此时组件已经被卸载。由于 [State.setState] 是组件专属的，因此这个限制是 [MouseRegion] 特有的，并不适用于其更底层的对应物 [RenderMouseRegion] 和 [MouseTrackerAnnotation]。

有几种方法可以缓解这个限制：

- 如果悬停状态完全被包含在一个无条件创建该 [MouseRegion] 的组件内部，那么这就不是问题，因为在 [MouseRegion] 被卸载之后，这个状态也不再被使用。
- 否则，外层组件很可能可以访问控制该 [MouseRegion] 是否存在的变量。如果是这样，可以在使该条件从 true 变为 false 的事件中调用 [onExit]。
- 在上述方案都不适用的情况下，你始终可以重写 [State.dispose] 并在其中调用 [onExit]，或者使用 [RenderMouseRegion] 创建自己的组件。

{@tool dartpad}
以下示例展示了一个蓝色矩形，悬停时会变为黄色。由于悬停状态完全被包含在一个无条件创建 `MouseRegion` 的组件内部，你可以忽略上述限制。

** See code in examples/api/lib/widgets/basic/mouse_region.on_exit.0.dart **
{@end-tool}

{@tool dartpad}
以下示例展示了一个组件，它在被悬停一秒钟后隐藏其内容，同时也暴露了进入和离开回调。由于该组件是有条件地创建 `MouseRegion`，并泄漏了悬停状态，因此需要考虑上述限制。在这个例子中，由于它能够访问触发 `MouseRegion` 消失的事件，因此也会在该事件中同时触发离开回调。

** See code in examples/api/lib/widgets/basic/mouse_region.on_exit.1.dart **
{@end-tool}

{@macro flutter.widgets.MouseRegion.onEnter.triggerTime}

另请参阅：

- [onEnter]，当鼠标指针进入该区域时触发。
- [RenderMouseRegion] 和 [MouseTrackerAnnotation.onExit]，该回调内部就是通过它们实现的，但没有上述限制。

### onHover

当一个未按下按钮的指针移动到该组件内的某个位置时触发。

通常这只对那些在未按下时也会上报其位置的指针触发（例如鼠标指针）。某些设备在无障碍模式下的单击也会触发这个事件。

该组件自身的移动不会触发这个回调。

该回调的触发时机是在指针事件的回调期间，也就是总是在帧与帧之间。

另请参阅：

- [Listener.onPointerHover]，它执行相同的工作。由于悬停事件与其他常规事件类似，推荐优先使用 [Listener.onPointerHover]。

### opaque

该组件是否应阻止其视觉上位于其后方的其他 [MouseRegion] 检测到指针。

这会改变指针所悬停的区域列表，从而影响它们的 [onHover]、[onEnter]、[onExit] 和 [cursor] 的行为。

如果 [opaque] 为 true，该组件会吸收鼠标指针，阻止其兄弟组件（或任何非该组件祖先或后代的其他组件）检测到鼠标指针，即使指针位于它们的区域内。

如果 [opaque] 为 false，该对象不会影响其后方 [MouseRegion] 的行为，只要指针位于它们的区域内，它们仍会检测到鼠标指针。

默认为 true。
