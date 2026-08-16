---
title: OverlayEntry
slug: OverlayEntry-class
---

[Overlay] 中一个可以容纳某个组件的位置。

overlay 条目通过 [OverlayState.insert] 或 [OverlayState.insertAll] 函数插入到 [Overlay] 中。要为给定的 [BuildContext] 查找最近的外层 overlay，请使用 [Overlay.of] 函数。

一个 overlay 条目在同一时刻最多只能属于一个 overlay。要将某个条目从其所属的 overlay 中移除，请对该 overlay 条目调用 [remove] 函数。

由于 [Overlay] 使用的是 [Stack] 布局，overlay 条目可以使用 [Positioned] 和 [AnimatedPositioned] 来在 overlay 中定位自己。

例如，[Draggable] 使用一个 [OverlayEntry] 来显示拖拽开始后跟随用户手指在屏幕上移动的拖拽头像。借助 overlay 显示拖拽头像，可以让该头像悬浮在应用中其他组件之上。随着用户手指移动，draggable 会在该 overlay 条目上调用 [markNeedsBuild] 使其重新构建。在其 build 过程中，该条目会包含一个设置了 top 和 left 属性的 [Positioned]，用于将拖拽头像定位在用户手指附近。拖拽结束后，[Draggable] 会将该条目从 overlay 中移除，从而使拖拽头像从视图中消失。

默认情况下，如果某个条目上方存在一个完全 [opaque] 的条目，那么该条目就不会被包含在组件树中（具体来说，该 overlay 条目内的有状态组件不会被实例化）。要确保你的 overlay 条目即使不可见也仍会被构建，请将 [maintainState] 设为 true。这样做的开销更大，因此应谨慎使用。特别是，如果一个 [maintainState] 设为 true 的 overlay 条目中的组件反复调用 [State.setState]，会不必要地消耗用户设备的电量。

[OverlayEntry] 是一个 [Listenable]，当 [builder] 构建的组件被挂载或卸载时会发出通知，其确切状态可以通过 [mounted] 查询。在 [OverlayEntry] 的持有者调用 [remove] 后再调用 [dispose]，该组件可能不会立即从组件树中移除。因此，[OverlayEntry] 的监听者可能会在调用 [dispose] 之后，等到该组件最终被卸载时再收到最后一次通知。

{@macro flutter.widgets.overlayPortalVsOverlayEntry}

另请参阅：

- [OverlayPortal]：使用 builder 回调将组件插入到 [Overlay] 中的一种替代 API。
- [Overlay]：一个可以被独立管理的条目栈。
- [OverlayState]：某个 Overlay 的当前状态。
- [WidgetsApp]：一个便捷组件，封装了应用通常所需的若干组件。
- [MaterialApp]：一个便捷组件，封装了 Material Design 应用通常所需的若干组件。

## 构造函数

### new

```dart
OverlayEntry({
  required WidgetBuilder builder,
  bool opaque = false,
  bool maintainState = false,
  bool canSizeOverlay = false,
})
```

创建一个 overlay 条目。

要将该条目插入到某个 [Overlay] 中，先使用 [Overlay.of] 找到对应的 overlay，然后调用 [OverlayState.insert]。要移除该条目，请对该 overlay 条目本身调用 [remove]。

## 实例属性

### builder

该条目会在自身所在位置，把这个 builder 所构建的组件包含进 overlay 中。

要让该 builder 被再次调用，请对该 overlay 条目调用 [markNeedsBuild]。

### canSizeOverlay

该 [OverlayEntry] 的内容是否可以用于确定 [Overlay] 的尺寸。

在大多数情况下，overlay 会依据其传入的约束尽可能调整自身尺寸使其达到最大。但是，如果这样会导致尺寸变为无限大，它就必须依赖其某个子级来确定自身尺寸。在这种情况下，overlay 会查找该属性设为 true 的、位置最靠上的非 [Positioned] overlay 条目，用 overlay 传入的 [BoxConstraints] 对其进行布局，并强制其他所有非 [Positioned] overlay 条目采用相同的尺寸。各 [Positioned] 条目仍会依据 overlay 计算出的尺寸照常进行布局。

将该属性设为 true 的 overlay 条目必须能够处理无约束的 [BoxConstraints]。

如果某个 overlay 条目使用 [Positioned] 组件来在 overlay 中定位自己，那么将该属性设为 true 将不会产生任何效果。

### maintainState

无 setter
即便该条目上方存在一个完全 [opaque] 的条目，该条目是否仍必须被包含在树中。

默认情况下，如果某个条目上方存在一个完全 [opaque] 的条目，那么该条目就不会被包含在组件树中（具体来说，该 overlay 条目内的有状态组件不会被实例化）。要确保你的 overlay 条目即使不可见也仍会被构建，请将 [maintainState] 设为 true。这样做的开销更大，因此应谨慎使用。特别是，如果一个 [maintainState] 设为 true 的 overlay 条目中的组件反复调用 [State.setState]，会不必要地消耗用户设备的电量。

[Navigator] 和 [Route] 对象使用该属性来确保各路由即便处于后台时也会被保留下来，从而使后续路由所承诺的各个 [Future] 在完成时能够被正确处理。

### mounted

无 setter
该 [OverlayEntry] 当前是否已挂载在组件树中。

当该值发生变化时，[OverlayEntry] 会通知其监听者。

### opaque

无 setter
该条目是否遮挡了整个 overlay。

如果某个条目声明自己是不透明的（opaque），出于效率考虑，overlay 会跳过构建该条目下方的其他条目，除非它们设置了 [maintainState]。

## 实例方法

### dispose

```dart
void dispose()
```

释放该 [OverlayEntry] 所使用的所有资源。

如果该 [OverlayEntry] 已插入到某个 [Overlay] 中，必须先调用 [remove] 方法，再调用该方法。

调用该方法之后，该对象将不再处于可用状态，应当被丢弃（对象释放后再调用 [addListener] 将会抛出异常）。不过，已注册的监听者可能不会立即被释放，直到使用该 [OverlayEntry] 构建的组件从组件树中卸载为止。

该方法只应由该对象的持有者调用。

### markNeedsBuild

```dart
void markNeedsBuild()
```

使该条目在下一次管线刷新（pipeline flush）时重新构建。

如果 [builder] 的输出发生了变化，就需要调用该函数。

### remove

```dart
void remove()
```

将该条目从 overlay 中移除。

该方法只应被调用一次。

该方法会立即将该 overlay 条目从 overlay 中移除。如果在本帧 overlay 重建之前调用该方法，界面会在同一帧内更新；否则，界面会在下一帧才更新。这意味着在 build 过程中调用该方法是安全的，但也意味着如果你在 overlay 重建之后才调用它，界面要到下一帧（即几十毫秒之后）才会更新。
