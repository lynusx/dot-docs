---
title: ScrollableState
slug: ScrollableState-class
---

[Scrollable] 组件的 State 对象。

要操纵 [Scrollable] 组件的滚动位置，请使用从 [position] 属性获得的对象。

要获知 [Scrollable] 组件何时正在滚动，请使用 [NotificationListener] 来监听 [ScrollNotification] 通知。

此类不应被子类化。要定制 [Scrollable] 的行为，请为其提供一个 [ScrollPhysics]。

## 实例属性

### deltaToScrollOrigin

无设置器（no setter）
一个 [Offset]，表示以相关联的 [Axis] 表达的、[ScrollPosition] 相对于原点（即 0）的绝对距离。

被 [EdgeDraggingAutoScroller] 用来在拖拽手势到达 [Viewport] 边缘时推进位置。

### position

无设置器（no setter）
此 [Scrollable] 组件视口位置的管理器。

要控制为 [Scrollable] 创建哪种 [ScrollPosition]，可以为其提供自定义的 [ScrollController]，并在其 [ScrollController.createScrollPosition] 方法中创建相应的 [ScrollPosition]。

### resolvedPhysics

无设置器（no setter）
[ScrollableState] 解析后得到的 [ScrollPhysics]。
