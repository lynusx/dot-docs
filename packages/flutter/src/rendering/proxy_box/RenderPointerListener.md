---
title: RenderPointerListener
slug: RenderPointerListener-class
---

响应常见的指针事件调用相应回调。

它会响应可以构成手势的事件，例如指针被按下、移动，然后释放或取消的过程。

它不会响应鼠标专属的事件，例如鼠标在未按下任何按键的情况下进入和移出某个区域。对于这类事件，请使用 [RenderMouseRegion]。

如果它有子级，则由子级决定其尺寸行为。

如果它没有子级，则会扩展以适应父级提供的约束。

## 构造函数

### new

```dart
RenderPointerListener({
  PointerDownEventListener? onPointerDown,
  PointerMoveEventListener? onPointerMove,
  PointerUpEventListener? onPointerUp,
  PointerHoverEventListener? onPointerHover,
  PointerCancelEventListener? onPointerCancel,
  PointerPanZoomStartEventListener? onPointerPanZoomStart,
  PointerPanZoomUpdateEventListener? onPointerPanZoomUpdate,
  PointerPanZoomEndEventListener? onPointerPanZoomEnd,
  PointerSignalEventListener? onPointerSignal,
  HitTestBehavior behavior,
  RenderBox? child,
})
```

创建一个将指针事件转发给回调函数的渲染对象。

[behavior] 参数默认为 [HitTestBehavior.deferToChild]。

## 实例属性

### onPointerCancel

当触发了 [onPointerDown] 的指针的输入不再指向此接收者时调用。

### onPointerDown

当指针在此组件所在位置接触屏幕（对于触摸指针），或按下按键（对于鼠标指针）时调用。

### onPointerHover

当尚未触发 [onPointerDown] 的指针改变位置时调用。

### onPointerMove

当触发了 [onPointerDown] 的指针改变位置时调用。

### onPointerPanZoomEnd

当平移/缩放结束时调用。

### onPointerPanZoomStart

当平移/缩放开始时调用，例如触控板手势。

### onPointerPanZoomUpdate

当平移/缩放更新时调用。

### onPointerSignal

当此对象上方发生指针信号时调用。

### onPointerUp

当触发了 [onPointerDown] 的指针不再接触屏幕时调用。
