---
title: RenderMouseRegion
slug: RenderMouseRegion-class
---

调用回调函数以响应鼠标专属的指针事件。

它响应与悬停相关的事件，即当鼠标进入、离开（无论是否按下按钮）某个区域，或在不按下按钮的情况下在该区域内移动时。

它不响应构成手势的常见事件，例如指针按下、移动，然后释放或取消。对于这些事件，请使用 [RenderPointerListener]。

如果它有子组件，会将尺寸调整行为交由该子组件处理。

如果它没有子组件，则会扩展以适配父组件提供的约束。

另请参阅：

- [MouseRegion]，一个使用 [RenderMouseRegion] 监听悬停事件的组件。

## 构造函数

### new

```dart
RenderMouseRegion({
  PointerEnterEventListener? onEnter,
  PointerHoverEventListener? onHover,
  PointerExitEventListener? onExit,
  MouseCursor cursor = MouseCursor.defer,
  bool validForMouseTracker = true,
  bool opaque = true,
  RenderBox? child,
  HitTestBehavior? hitTestBehavior = HitTestBehavior.opaque,
})
```

创建一个将指针事件转发给回调函数的渲染对象。

所有参数都是可选的。默认情况下，此方法会创建一个不透明的鼠标区域，不带任何回调，光标为 [MouseCursor.defer]。

## 实例属性

### hitTestBehavior

无设置器
在命中测试期间应表现出的行为。

如果为 null，默认值为 [HitTestBehavior.opaque]。

### onHover

当指针在未按下按钮的情况下移入该区域或在其中移动时触发。

该对象自身的移动不会触发此回调。

### opaque

无设置器
此对象是否应阻止视觉上位于其后方的 [RenderMouseRegion] 检测到指针，从而影响它们的 [onHover]、[onEnter] 和 [onExit] 的行为。

如果 [opaque] 为 true，此对象会吸收鼠标指针，阻止其兄弟对象（或任何非其祖先或后代的其他对象）检测到鼠标指针，即使指针位于它们的区域内也是如此。

如果 [opaque] 为 false，此对象不会影响其后方 [RenderMouseRegion] 的行为，只要指针位于它们的区域内，它们仍会检测到该指针。

默认值为 true。
