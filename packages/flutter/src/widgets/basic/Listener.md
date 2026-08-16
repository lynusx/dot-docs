---
title: Listener
slug: Listener-class
---

一个响应常见指针事件而调用回调的组件。

它监听可以构成手势的事件，例如指针被按下、移动、然后释放或取消。

它不监听鼠标独有的事件，例如鼠标在未按下任何按钮的情况下进入、离开或悬停在某个区域上方。对于这些事件，请使用 [MouseRegion]。

与其监听原始指针事件，不如考虑使用 [GestureDetector] 来监听更高层级的手势。

## 布局行为

_关于盒模型布局的入门介绍，请参阅 [BoxConstraints]。_

如果该组件有子组件，则由子组件决定尺寸调整行为。如果没有子组件，它会扩展以适应父组件。

{@tool dartpad}
本示例让一个 [Container] 对触摸做出反应，显示指针按下和抬起的次数。

** See code in examples/api/lib/widgets/basic/listener.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const Listener({
  Key? key,
  PointerDownEventListener? onPointerDown,
  PointerMoveEventListener? onPointerMove,
  PointerUpEventListener? onPointerUp,
  PointerHoverEventListener? onPointerHover,
  PointerCancelEventListener? onPointerCancel,
  PointerPanZoomStartEventListener? onPointerPanZoomStart,
  PointerPanZoomUpdateEventListener? onPointerPanZoomUpdate,
  PointerPanZoomEndEventListener? onPointerPanZoomEnd,
  PointerSignalEventListener? onPointerSignal,
  HitTestBehavior behavior = HitTestBehavior.deferToChild,
  Widget? child,
})
```

创建一个将指针事件转发给回调的组件。

[behavior] 参数默认为 [HitTestBehavior.deferToChild]。

## 实例属性

### behavior

在命中测试期间应如何表现。

### onPointerCancel

当触发过 [onPointerDown] 的指针的输入不再指向该接收者时调用。

### onPointerDown

当指针在该组件所在位置接触屏幕（对触摸指针而言），或按下按钮（对鼠标指针而言）时调用。

### onPointerHover

当尚未触发过 [onPointerDown] 的指针改变位置时调用。

这只对那些在未按下时也会上报其位置的指针触发（例如鼠标指针，但大多数触摸指针不会）。

### onPointerMove

当触发过 [onPointerDown] 的指针改变位置时调用。

### onPointerPanZoomEnd

当平移/缩放（pan/zoom）结束时调用。

### onPointerPanZoomStart

当平移/缩放开始时调用，例如触控板手势开始时。

### onPointerPanZoomUpdate

当平移/缩放更新时调用。

### onPointerSignal

当一个指针信号（pointer signal）在该对象上方发生时调用。

另请参阅：

- [PointerSignalEvent]，其中更详细地介绍了指针信号事件。

### onPointerUp

当触发过 [onPointerDown] 的指针不再接触屏幕时调用。
