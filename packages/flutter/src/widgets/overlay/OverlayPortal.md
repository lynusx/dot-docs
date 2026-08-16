---
title: OverlayPortal
slug: OverlayPortal-class
---

在 [Overlay] 上渲染其浮层子组件的组件。

浮层子组件最初处于隐藏状态，直到在关联的 [controller] 上调用 [OverlayPortalController.show] 为止。[OverlayPortal] 使用 [overlayChildBuilder] 构建其浮层子组件，并将其渲染到指定的 [Overlay] 上，效果就像是通过 [OverlayEntry] 插入的一样，同时它可以依赖与该组件本身相同的一组 [InheritedWidget]（例如 [Theme]）。

当其浮层子组件显示时，该组件要求组件树中存在一个 [Overlay] 祖先。浮层子组件由该 [Overlay] 祖先渲染，而不是由该组件自身渲染。这使得浮层子组件可以悬浮在其他组件之上，而不受其在组件树中所处位置的限制。

调用 [OverlayPortalController.hide] 后，使用 [overlayChildBuilder] 构建的组件会在该组件下一次重建时从组件树中移除。因此，浮层子组件子树中的有状态后代组件可能会丢失其状态。

{@tool dartpad}
本示例使用 [OverlayPortal] 构建一个提示框（tooltip），当用户点击 [child] 组件时该提示框会变为可见。在 [OverlayPortal] 上方有一个 [DefaultTextStyle]，用于同时控制 [child] 组件和 [overlayChildBuilder] 所构建组件的 [TextStyle]；如果该提示框是以 [OverlayEntry] 的形式添加的，则无法实现这种效果。

** See code in examples/api/lib/widgets/overlay/overlay_portal.0.dart **
{@end-tool}

### 绘制顺序

在 [Overlay] 中，浮层子组件会在与其 [OverlayPortal] 关联的 [OverlayEntry]（即组件树中离该 [OverlayPortal] 最近的 [OverlayEntry]，通常代表其所在的 [Route]）之后绘制，并在下一个 [OverlayEntry] 之前绘制。

当一个 [OverlayEntry] 关联多个 [OverlayPortal] 时，它们的浮层子组件之间的绘制顺序取决于调用 [OverlayPortalController.show] 的先后顺序。最后一个调用 `show` 的 [OverlayPortal] 会将其浮层子组件绘制在最前面。

### 语义

浮层子组件生成的语义子树被视为附加在 [OverlayPortal] 上，而不是目标 [Overlay] 上。当 [OverlayPortal] 因不可见而从语义树中被移除时，即使浮层子组件仍然可见，其语义子树也可能被一并移除（例如，当 [OverlayPortal] 在 [ListView] 中完全不可见，但由于 [KeepAlive] 组件而保持存活状态时）。这种情况发生时，浮层子组件生成的语义子树也会被一并移除，即使该浮层子组件在屏幕上仍然可见。

{@template flutter.widgets.overlayPortalVsOverlayEntry}

### [OverlayPortal] 与 [OverlayEntry] 的区别

[OverlayEntry] 与 [OverlayPortal] 的主要区别在于：[OverlayEntry] 将其组件子树构建为目标 [Overlay] 的子组件，而 [OverlayPortal] 使用 [OverlayPortal.overlayChildBuilder] 构建自身的子组件。这使得 [OverlayPortal] 的浮层子组件可以依赖与 [OverlayPortal] 相同的一组 [InheritedWidget]，同时也能保证浮层子组件的生命周期不会超出其 [OverlayPortal]。

另一方面，[OverlayPortal] 的实现更为复杂。例如，在进行全局 key 的重新挂载（reparenting）时，它比普通组件要多做一些工作。如果要在 [Overlay] 上显示的内容并不需要作为 [OverlayPortal] 子树的一部分，可以考虑改用 [OverlayEntry]。
{@endtemplate}

另请参阅：

- [OverlayEntry]，一种向 [Overlay] 中插入组件的替代 API。
- [Positioned]，可用于相对于目标 [Overlay] 的边界来设置浮层子组件的大小和位置。
- [CompositedTransformFollower]，可用于相对于关联的 [CompositedTransformTarget] 组件来定位浮层子组件。

## 构造函数

### new

```dart
const OverlayPortal({
  Key? key,
  required OverlayPortalController controller,
  required WidgetBuilder overlayChildBuilder,
  OverlayChildLocation overlayLocation = OverlayChildLocation.nearestOverlay,
  Widget? child,
})
```

创建一个 [OverlayPortal]，当调用 [OverlayPortalController.show] 时，会将 [overlayChildBuilder] 构建的组件渲染到最近的 [Overlay] 上。

[overlayLocation] 用于设置该组件将 [overlayChildBuilder] 返回的组件附加到哪个 [Overlay] 上。默认值为 [OverlayChildLocation.nearestOverlay]。

### overlayChildLayoutBuilder

```dart
OverlayPortal.overlayChildLayoutBuilder({
  Key? key,
  required OverlayPortalController controller,
  required OverlayChildLayoutBuilder overlayChildBuilder,
  OverlayChildLocation overlayLocation = OverlayChildLocation.nearestOverlay,
  required Widget? child,
})
```

创建一个 [OverlayPortal]，当调用 [OverlayPortalController.show] 时，会将 `overlayChildBuilder` 构建的组件渲染到最近的 [Overlay] 上。

开发者可以使用 `overlayChildBuilder`，根据 [OverlayPortal.child] 在目标 [Overlay] 中的大小和位置，以及 [Overlay] 自身的大小，来配置浮层子组件。这样一来，浮层子组件就可以做到诸如始终跟随 [OverlayPortal.child]，同时根据自身与 [Overlay] 边缘的距离来调整大小之类的效果。

{@tool dartpad}
本示例使用 [OverlayPortal.overlayChildLayoutBuilder] 构建一个提示框，当用户点击 [child] 组件时该提示框会变为可见。

** See code in examples/api/lib/widgets/overlay/overlay_portal.1.dart **
{@end-tool}

`overlayChildBuilder` 回调会在布局（layout）阶段被调用。为确保届时 [OverlayPortal.child] 相对于目标 [Overlay] 的绘制变换（paint transform）是最新的，从 [OverlayPortal] 到目标 [Overlay] 之间的所有 [RenderObject] 都必须在布局阶段建立各自的绘制变换，大多数 [RenderObject] 都是这样做的。一个例外是 [CompositedTransformFollower] 组件，其 [RenderObject] 只在合成（composited）时才建立绘制变换。如果在 [OverlayPortal] 与 [Overlay] 之间放置了 [CompositedTransformFollower]，可能会导致提供给 `overlayChildBuilder` 的子组件绘制变换不正确，并会在调试模式下触发断言。

[overlayLocation] 用于设置该组件将 `overlayChildBuilder` 返回的组件附加到哪个 [Overlay] 上。默认值为 [OverlayChildLocation.nearestOverlay]。

### targetsRootOverlay

```dart
const OverlayPortal.targetsRootOverlay({
  Key? key,
  required OverlayPortalController controller,
  required WidgetBuilder overlayChildBuilder,
  Widget? child,
})
```

创建一个 [OverlayPortal]，当调用 [OverlayPortalController.show] 时，会将 [overlayChildBuilder] 构建的组件渲染到根 [Overlay] 上。

## 实例属性

### child

组件树中位于该组件之下的一个组件。

### controller

用于显示、隐藏浮层子组件，以及将其置于最顶层的控制器。

### overlayChildBuilder

一个 [WidgetBuilder]，用于构建组件树中位于该组件之下、并渲染在最近的 [Overlay] 上的组件。

只有在关联的 [controller] 上调用 [OverlayPortalController.show] 之后，该组件才会被构建并显示在最近的 [Overlay] 中。它会被绘制在组件树中离该组件最近的 [OverlayEntry]（通常代表其所在的 [Route]）之前。

构建出的浮层子组件会被插入到组件树中该组件之下的位置，使其可以依赖其上方的 [InheritedWidget]，并在这些 [InheritedWidget] 发生变化时收到通知。

与 [child] 不同的是，构建出的浮层子组件可以在视觉上延伸到该组件的边界之外而不被裁剪，并且只要不超出其渲染所在的 [Overlay] 的范围，就可以在该组件边界之外接收命中测试（hit-test）事件。

### overlayLocation

[overlayChildBuilder] 返回的组件所附加到的 [Overlay]。
