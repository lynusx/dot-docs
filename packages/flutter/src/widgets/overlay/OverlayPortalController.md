---
title: OverlayPortalController
slug: OverlayPortalController-class
---

用于在目标 [Overlay] 中显示、隐藏以及将 [OverlayPortal] 的浮层子组件置于最顶层的类。

一个 [OverlayPortalController] 同一时刻最多只能赋给一个 [OverlayPortal]。当一个 [OverlayPortalController] 从一个 [OverlayPortal] 转移到另一个 [OverlayPortal] 时，其 [isShowing] 状态不会一并转移。

[OverlayPortalController.show] 和 [OverlayPortalController.hide] 甚至可以在该控制器被赋给任何 [OverlayPortal] 之前调用，但通常不应在组件树重建期间调用它们。

## 构造函数

### new

```dart
OverlayPortalController({String? debugLabel})
```

创建一个 [OverlayPortalController]，可以选择性地提供一个字符串标识符 `debugLabel`。

## 实例属性

### isShowing

无 setter
关联的 [OverlayPortal] 是否应该使用其 `overlayChildBuilder` 构建并显示其浮层子组件。

## 实例方法

### hide

```dart
void hide()
```

隐藏 [OverlayPortal] 的浮层子组件。

一旦隐藏，浮层子组件会在组件树下一次重建时从组件树中移除，其中的有状态组件可能因此丢失状态。

通常不应在组件树重建期间调用此方法。

### show

```dart
void show()
```

在目标 [Overlay] 的最顶层，显示该控制器所附加的 [OverlayPortal] 的浮层子组件。

当有多个 [OverlayPortal] 以同一个 [Overlay] 为目标时，最后一个调用 [show] 的 [OverlayPortal] 的浮层子组件会显示在最顶层，不被遮挡。

如果 [isShowing] 已经为 true，调用此方法会将其控制的浮层子组件带到最顶层。

通常不应在组件树重建期间调用此方法。

### toggle

```dart
void toggle()
```

用于切换当前 [isShowing] 状态的便捷方法。

通常不应在组件树重建期间调用此方法。
