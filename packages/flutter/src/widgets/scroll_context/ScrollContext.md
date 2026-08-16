---
title: ScrollContext
slug: ScrollContext-class
---

[Scrollable] 组件为使用 [ScrollPosition] 而实现的接口。

另请参阅：

- [ScrollableState]，此接口最常见的实现类。
- [ScrollPosition]，使用此接口与可滚动组件通信。

## 实例属性

### axisDirection

无 setter
组件滚动的方向。

### devicePixelRatio

无 setter
与该 [ScrollContext] 关联的 [Scrollable] 所绘制到的视图的 [FlutterView.devicePixelRatio]。

### notificationContext

无 setter
分发 [ScrollNotification] 时应使用的 [BuildContext]。

这个 context 通常与可滚动组件自身的 context 不同。例如，[Scrollable] 使用的 context 位于 [Viewport] 之外，但在 [ScrollBehavior.buildOverscrollIndicator] 和 [ScrollBehavior.buildScrollbar] 所创建的组件之内。

### storageContext

无 setter
查找 [PageStorage] 时应使用的 [BuildContext]。

这个 context 通常就是可滚动组件自身的 context。具体来说，它应当包含在创建可滚动组件过程中动态生成的任何 [GlobalKey]，因为这些 key 在每次创建该组件时都会不同。

### vsync

无 setter
为滚动位置做动画时使用的 [TickerProvider]。

## 实例方法

### saveOffset

```dart
void saveOffset(double offset)
```

每当滚动结束时由 [ScrollPosition] 调用，用于持久化保存给定的滚动 `offset`，以供状态恢复使用。

[ScrollContext] 可以在之后的某个时间点，或应用重启后，通过调用 [ScrollPosition.restoreOffset] 把该值传回给某个 [ScrollPosition]，以恢复滚动偏移量。

### setCanDrag

```dart
void setCanDrag(bool value)
```

用户是否可以拖动该组件，例如以此发起一次滚动。

### setIgnorePointer

```dart
void setIgnorePointer(bool value)
```

该组件的内容是否应忽略 [PointerEvent] 输入。

将此值设为 true 会阻止用户通过指针事件与该组件的内容进行交互，但组件本身仍然是可交互的。

例如，如果滚动位置正由某个动画驱动，将此值设为忽略指针事件可能是合适的，这样可以防止用户在动画过程中意外与组件内容发生交互。用户仍然可以触摸该组件，这可能会中止该动画。

### setSemanticsActions

```dart
void setSemanticsActions(Set<SemanticsAction> actions)
```

设置应暴露给语义树（semantics tree）的 [SemanticsAction]。
