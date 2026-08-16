---
title: RawScrollbarState
slug: RawScrollbarState-class
---

[RawScrollbar] 组件的状态，也被 [Scrollbar] 和 [CupertinoScrollbar] 组件共用。

控制滚动条滑块淡入淡出的动画。

提供了用于拖动滚动条滑块和点击滚动条轨道的默认手势。

## 实例属性

### enableGestures

无 setter
可重写的 getter，用于表示滚动条是否应启用手势。

当为 false 时，滚动条将不响应手势或悬停事件，并允许点击穿透。

子类可以重写此 getter，使其取值依赖于继承的主题。

当 [RawScrollbar.interactive] 为 null 时，默认值为 true。

另请参阅：

- [RawScrollbar.interactive]，会覆盖默认行为。

### scrollbarPainter

用于绘制滚动条。

子类可以通过重写 [updateScrollbarPainter] 来自定义滚动条行为。

### showScrollbar

无 setter
可重写的 getter，用于表示滚动条应始终可见，即使当前没有正在进行的滚动。

子类可以重写此 getter，使其取值依赖于继承的主题。

当 [RawScrollbar.thumbVisibility] 为 null 时，默认值为 false。

## 实例方法

### getScrollbarDirection

```dart
Axis? getScrollbarDirection()
```

返回子级滚动视图的 [Axis]，如果尚未收到 ScrollMetrics 通知，则返回 null。

### handleHover

```dart
void handleHover(PointerHoverEvent event)
```

取消淡出动画，使滚动条保持可见以便交互。

子类可以重写此方法以响应 [PointerHoverEvent]。

可以使用辅助方法 [isPointerOverScrollbar]、[isPointerOverThumb] 和 [isPointerOverTrack] 来判断指针相对于滚动条绘制元素的位置。

### handleHoverExit

```dart
void handleHoverExit(PointerExitEvent event)
```

启动淡出动画。

子类可以重写此方法以响应 [PointerExitEvent]。

### handleThumbPress

```dart
void handleThumbPress()
```

识别到对滚动条滑块的按压时调用的处理函数。

取消与滚动条淡出动画关联的 [Timer]。

### handleThumbPressEnd

```dart
void handleThumbPressEnd(Offset localPosition, Velocity velocity)
```

长按结束时调用的处理函数。

### handleThumbPressStart

```dart
void handleThumbPressStart(Offset localPosition)
```

长按手势开始时调用的处理函数。

启动淡出动画，并为滑块创建 DragScrollController。

### handleThumbPressUpdate

```dart
void handleThumbPressUpdate(Offset localPosition)
```

当前活跃的长按手势发生移动时调用的处理函数。

通过 _drag ScrollDragController 更新子级可滚动组件的位置。

### handleTrackTapDown

```dart
void handleTrackTapDown(TapDownDetails details)
```

轨道被点击时调用的处理函数，用于沿点击方向翻页。

### isPointerOverScrollbar

```dart
bool isPointerOverScrollbar(
  Offset position,
  PointerDeviceKind kind, {
  bool forHover = false,
})
```

如果给定的 [Offset] 位于 [RawScrollbar] 的轨道或滑块上方，则返回 true。

鼠标悬停在滚动条上时，其命中测试区域比常规命中测试更大。这是为了更方便与滚动条交互，使其能基于接近程度就响应鼠标。当 `forHover` 为 true 时，将使用这一更大的命中测试区域。

### isPointerOverThumb

```dart
bool isPointerOverThumb(Offset position, PointerDeviceKind kind)
```

如果给定的 [Offset] 位于 [RawScrollbar] 的滑块上方，则返回 true。

### isPointerOverTrack

```dart
bool isPointerOverTrack(Offset position, PointerDeviceKind kind)
```

如果给定的 [Offset] 位于 [RawScrollbar] 的轨道上方，则返回 true。

不包括 [RawScrollbar] 的滑块。

### updateScrollbarPainter

```dart
void updateScrollbarPainter()
```

该方法负责根据 [widget] 的属性以及绘制器所依赖的继承组件（如 [Directionality] 和 [MediaQuery]）来配置 [scrollbarPainter]。

子类可以重写此方法来配置 [scrollbarPainter]。
