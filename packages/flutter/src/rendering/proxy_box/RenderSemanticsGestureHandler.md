---
title: RenderSemanticsGestureHandler
slug: RenderSemanticsGestureHandler-class
---

监听来自语义服务（例如无障碍工具）的指定手势。

## 构造函数

### new

```dart
RenderSemanticsGestureHandler({
  RenderBox? child,
  GestureTapCallback? onTap,
  GestureLongPressCallback? onLongPress,
  GestureDragUpdateCallback? onHorizontalDragUpdate,
  GestureDragUpdateCallback? onVerticalDragUpdate,
  double scrollFactor = 0.8,
  HitTestBehavior behavior,
})
```

创建一个监听特定语义手势的渲染对象。

## 实例属性

### onHorizontalDragUpdate

无设置器
用户向左或向右滚动时调用。

### onLongPress

无设置器
用户在该渲染对象上长按时调用。

### onTap

无设置器
用户点击该渲染对象时调用。

### onVerticalDragUpdate

无设置器
用户向上或向下滚动时调用。

### scrollFactor

滚动时使用的该渲染盒尺寸的比例。例如，如果此值为 0.8 且该盒宽 200 像素，那么当从无障碍系统接收到向左滚动操作时，会转化为一次 160 像素的向左拖动。

### validActions

无设置器
如果不为 null，则表示允许的操作集合。其他操作即使提供了对应的回调也会被忽略。

例如，如果 [onTap] 不为 null，但 [validActions] 不包含 [SemanticsAction.tap]，那么此节点的语义描述就不会声称支持点击。

此属性通常用于过滤 [onHorizontalDragUpdate] 和 [onVerticalDragUpdate] 所提供的操作。通常情况下，这两者会同时提供左右或上下两个方向的操作。例如，如果设置了 [onHorizontalDragUpdate]，但 [validActions] 只包含 [SemanticsAction.scrollLeft]，那么 [SemanticsAction.scrollRight] 操作就会被忽略。
