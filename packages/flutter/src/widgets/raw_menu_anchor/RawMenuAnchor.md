---
title: RawMenuAnchor
slug: RawMenuAnchor-class
---

一个包裹子组件并锚定悬浮菜单的组件。

子组件可以是任意组件，但通常是按钮、文本框，或者在上下文菜单的场景中是整个屏幕。

[RawMenuAnchor] 的菜单浮层通过在已附加的 [MenuController] 上调用 [MenuController.open] 来显示。

当 [RawMenuAnchor] 被打开时，会调用 [overlayBuilder] 在 [Overlay] 内构建菜单内容。[Overlay] 使菜单能够"悬浮"在其他组件之上。传给 [overlayBuilder] 的 `info` 参数提供了锚点的 [Rect]、浮层的 [Size]、菜单系统各成员所用的 [TapRegion.groupId]，以及传给 [MenuController.open] 的 `position` 参数。

如果调用 [MenuController.open] 时带有 `position` 参数，它会被传给 `overlayBuilder` 函数的 `info` 参数。

[RawMenuAnchor] 不管理菜单的语义（semantics）和焦点。

### 为菜单添加动画

[RawMenuAnchor] 对动画一无所知——从其 API 完全不涉及 [AnimationController] 即可看出这一点。它只知道浮层是显示还是隐藏。

如果另一个组件打算实现带打开和关闭过渡效果的菜单，[RawMenuAnchor] 的浮层在整个打开和关闭动画期间都应保持可见。

这意味着传给 [onOpenRequested] 的 `showOverlay` 回调应在打开动画的第一帧之前被调用。反过来，[onCloseRequested] 内的 `hideOverlay` 应只在关闭动画完成之后才被调用。

这也意味着，如果在浮层已经可见时调用 [MenuController.open]，[RawMenuAnchor] 无法得知菜单当前是正在打开、正在关闭，还是稳定显示中。父组件需要自行管理额外信息（例如某个 [AnimationController] 的状态），以确定在这类场景下该如何响应。

要以编程方式控制 [RawMenuAnchor]（例如打开或关闭它，或检查其状态），可以获取其关联的 [MenuController]。使用 `MenuController.maybeOf(BuildContext context)` 来获取给定 `BuildContext` 最近的 [RawMenuAnchor] 祖先对应的控制器。关于 [MenuController] 更详细的用法，请参阅其类文档。

{@tool dartpad}

本示例使用 [RawMenuAnchor] 构建了一个包含四个选项的基础选择菜单。

** See code in examples/api/lib/widgets/raw_menu_anchor/raw_menu_anchor.0.dart **
{@end-tool}

{@tool dartpad}

本示例使用 [RawMenuAnchor.onOpenRequested] 和 [RawMenuAnchor.onCloseRequested] 构建了一个带动画的菜单。

** See code in examples/api/lib/widgets/raw_menu_anchor/raw_menu_anchor.2.dart **
{@end-tool}

{@tool dartpad}

本示例使用 [RawMenuAnchor.onOpenRequested] 和 [RawMenuAnchor.onCloseRequested] 构建了一个带动画的嵌套菜单。

** See code in examples/api/lib/widgets/raw_menu_anchor/raw_menu_anchor.3.dart **
{@end-tool}

## 构造函数

### new

```dart
const RawMenuAnchor({
  Key? key,
  FocusNode? childFocusNode,
  bool consumeOutsideTaps = false,
  VoidCallback? onOpen,
  VoidCallback? onClose,
  RawMenuAnchorOpenRequestedCallback onOpenRequested =
      _defaultOnOpenRequested,
  RawMenuAnchorCloseRequestedCallback onCloseRequested =
      _defaultOnCloseRequested,
  bool useRootOverlay = false,
  RawMenuAnchorChildBuilder? builder,
  required MenuController controller,
  required RawMenuAnchorOverlayBuilder overlayBuilder,
  Widget? child,
})
```

一个将浮层构建委托给 [overlayBuilder] 的 [RawMenuAnchor]。

[overlayBuilder] 不能为 null。

## 实例属性

### builder

用于构建该 [RawMenuAnchor] 所包裹组件的构建器。

通常是一个按钮，通过在传给该构建器的 `controller` 上调用 [MenuController.open] 来打开菜单。

如果未提供，[RawMenuAnchor] 的尺寸将由其父组件分配。

### child

传给 [builder] 的可选子组件。

如果 [builder] 构建的组件树中有一部分不依赖传给 [builder] 的 `controller` 或 `context`，就应该提供此子组件。这样效率更高，因为这些值变化时 Flutter 不需要重建该子组件。

### childFocusNode

附加在组件上的 [FocusNode]，菜单打开或关闭时该组件会获得焦点。

如果未提供，锚点在菜单打开时不会保留焦点。

### consumeOutsideTaps

关闭菜单的点击事件是否被允许继续参与手势竞技场（gesture arena）。

如果为 false，在菜单打开时点击菜单外部既会关闭菜单，也会让该点击参与手势竞技场。

如果为 true，则只会关闭菜单，该点击事件会被消费掉。

默认为 false。

### controller

一个 [MenuController]，允许从其他组件打开和关闭该菜单。

### onClose

菜单浮层被隐藏时调用。

调用 [MenuController.close] 时，会以一个 `hideOverlay` 回调触发 [onCloseRequested]；调用该回调会隐藏菜单浮层并触发 [onClose]。

[onCloseRequested] 的默认实现会同步调用 `hideOverlay`，从而同步调用 [onClose]。在这种情况下，无论菜单浮层是否已经隐藏，[onClose] 都会被调用。

[onCloseRequested] 的自定义实现可以延迟调用 `hideOverlay`，或者根本不调用它，此时 [onClose] 不会被调用。组件销毁后调用 `hideOverlay` 是空操作，不会触发 [onClose]。

### onCloseRequested

发起关闭菜单请求时调用。

该回调可用于在菜单隐藏之前添加延迟或关闭动画。

每次调用 [MenuController.close] 都会触发该回调，即使菜单浮层已经隐藏。

当同级 [RawMenuAnchor] 打开时，也会触发该回调。在这种情况下，该回调可用于在同级菜单打开期间添加延迟或关闭动画。实现此行为时，请考虑禁用交互，以免正在关闭的菜单干扰正在打开的同级菜单；也可以考虑在关闭动画期间为该菜单禁用语义、焦点和命中测试。

触发该回调时，应取消先前调用 [onCloseRequested] 时启动的、尚未完成的计时器或动画，以避免它们在意外的时机关闭菜单。

如果菜单未关闭，那么在根菜单锚点被滚动，以及屏幕尺寸变化时，也会调用该回调。

在关闭请求被拦截、关闭相关行为完成之后，应调用 `hideOverlay` 回调。该回调会将 [MenuController.isOpen] 设为 false，并隐藏菜单浮层组件。如果 [RawMenuAnchor] 用在会播放关闭动画的主题化菜单中，`hideOverlay` 应在关闭动画结束后才调用，因为动画就是在浮层本身上播放的。这意味着关闭动画运行期间，[MenuController.isOpen] 会保持为 true。

组件销毁后调用 `hideOverlay` 是空操作，即不会触发 [onClose]，也不会隐藏菜单浮层。

通常，[onCloseRequested] 由以下步骤组成：

1. 可选地启动关闭动画并等待其完成。2. 调用 `hideOverlay`（其调用链最终会触发 [onClose]）。

在整个关闭过程中，菜单通常都不应该是可获得焦点的或可交互的。

默认是一个立即隐藏菜单的回调。

### onOpen

菜单浮层被显示时调用。

调用 [MenuController.open] 时，会以一个 `showOverlay` 回调触发 [onOpenRequested]；调用该回调会显示菜单浮层并触发 [onOpen]。

[onOpenRequested] 的默认实现会同步调用 `showOverlay`，从而同步调用 [onOpen]。在这种情况下，无论菜单浮层是否已经显示，[onOpen] 都会被调用。

[onOpenRequested] 的自定义实现可以延迟调用 `showOverlay`，或者根本不调用它，此时 [onOpen] 不会被调用。组件销毁后调用 `showOverlay` 是空操作，不会触发 [onOpen]。

一个典型用法是在菜单首次变得可交互时做出响应，例如把焦点设置到某个菜单项上。

### onOpenRequested

发起打开菜单请求时调用。

每次调用 [MenuController.open] 都会触发该回调，即使菜单浮层已经显示。因此，该回调很适合用来启动菜单打开动画，或者观察菜单何时被重新定位。

在打开请求被拦截之后，当菜单浮层（即 [overlayBuilder] 所构建的组件）准备好显示时，应调用 `showOverlay` 回调。这可以立即发生（默认行为），也可以延迟发生。调用 `showOverlay` 会将 [MenuController.isOpen] 设为 true，构建（或重建）浮层组件，并将菜单浮层显示在浮层栈的最前面。

如果不调用 `showOverlay`，菜单会保持隐藏。组件销毁后调用 `showOverlay` 是空操作，即不会触发 [onOpen]，也不会显示菜单浮层。

如果 [RawMenuAnchor] 用在会播放打开动画的主题化菜单中，主题化菜单应在开始打开动画之前先显示浮层，因为动画就是在浮层本身上播放的。

`position` 参数就是调用 [MenuController.open] 时所传入的 `position`。

一个典型的 [onOpenRequested] 由以下步骤组成：

1. 可选的延迟。2. 调用 `showOverlay`（其调用链最终会触发 [onOpen]）。3. 可选地启动打开动画。

默认是一个立即显示菜单的回调。

### overlayBuilder

用于构建并定位菜单浮层。

[overlayBuilder] 函数接收一个 [RawMenuOverlayInfo] 对象，其中定义了锚点的 [Rect]、浮层的 [Size]、菜单系统所用的 [TapRegion.groupId]，以及传给 [MenuController.open] 的位置 [Offset]。

为确保点击事件被正确消费，应将 [RawMenuOverlayInfo.tapRegionGroupId] 传给包裹菜单面板的 [TapRegion] 组件。

```dart
TapRegion(
  groupId: info.tapRegionGroupId,
  onTapOutside: (PointerDownEvent event) {
    MenuController.maybeOf(context)?.close();
  },
  child: Column(children: menuItems),
)
```

### useRootOverlay

{@template flutter.widgets.RawMenuAnchor.useRootOverlay}
菜单面板是否应渲染在根 [Overlay] 中。

为 true 时，菜单挂载在根浮层中。在根浮层中渲染菜单可以防止菜单被其他组件遮挡。

为 false 时，菜单渲染在最近的祖先 [Overlay] 中。

子菜单始终与其顶层祖先使用同一个浮层，因此在子菜单上设置 [useRootOverlay] 值不会产生任何效果。
{@endtemplate}

在浮层菜单上默认为 false。
