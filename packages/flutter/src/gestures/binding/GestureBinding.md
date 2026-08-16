---
title: GestureBinding
slug: GestureBinding-mixin
---

手势子系统的绑定。

## 指针事件与手势竞技场的生命周期

### [PointerDownEvent]

当 [GestureBinding] 接收到一个 [PointerDownEvent]（该事件来自 [dart:ui.PlatformDispatcher.onPointerDataPacket]，并经过 [PointerEventConverter] 解释）时，会执行一次 [hitTest]（命中测试），以确定哪些 [HitTestTarget] 节点受到影响。（其他绑定应实现 [hitTest]，将其委托给 [HitTestable] 对象。例如，渲染层将其委托给 [RenderView] 以及其余的渲染对象树。）

随后，受影响的节点会收到该事件并进行处理（[dispatchEvent] 会为每个受影响的节点调用 [HitTestTarget.handleEvent]）。如果其中有相关的 [GestureRecognizer]（手势识别器），则会通过 [GestureRecognizer.addPointer] 把该事件提供给它们。这通常会使识别器向 [PointerRouter] 注册，以接收关于该指针的后续通知。

命中测试和分发逻辑完成后，该事件会被传递给上述的 [PointerRouter]，再由其传递给所有已注册关注该事件的对象。

最后，针对给定指针关闭 [gestureArena]（[GestureArenaManager.close]），从而启动为该指针挑选获胜手势的过程。

### 其他事件

处于 [PointerEvent.down] 状态的指针可能会发送更多后续事件，如 [PointerMoveEvent]、[PointerUpEvent] 或 [PointerCancelEvent]。这些事件会被发送给接收 [PointerDownEvent] 时所找到的同一批 [HitTestTarget] 节点（即使这些节点此后已被释放；相关对象自身有责任意识到这种可能性）。

随后，这些事件会被路由给 [PointerRouter] 中针对该指针仍处于注册状态的所有条目。

当接收到 [PointerUpEvent] 时，会调用 [GestureArenaManager.sweep] 方法，在必要时强制终止手势竞技场的裁决逻辑。

## 静态属性

### instance

无 setter
此对象的单例实例。

用于访问该 mixin 所暴露的功能。在使用此 getter 之前必须先初始化该绑定，通常通过调用 [runApp] 或 [WidgetsFlutterBinding.ensureInitialized] 来完成。

## 实例属性

### debugSamplingClock

无 setter
为调试和测试覆盖采样时钟。

在非调试构建中，此值会被忽略。

### gestureArena

用于消除指针事件序列含义歧义的手势竞技场。

### pointerRouter

负责路由所有从引擎接收到的指针事件的路由器。

### pointerSignalResolver

用于确定哪个组件处理 [PointerSignalEvent] 的解析器。

### resamplingEnabled

将此值设为 true，即可为触摸设备启用指针事件重采样。

重采样能让触摸事件处理更加平滑，但会带来一定的额外延迟。传感器采样频率较低的设备，或采样频率不是显示刷新率整数倍的设备（例如 120 Hz 输入配合 90 Hz 显示），能从中受益。

此属性通常在应用初始化期间设置，但如果应用只想在某段时间内启用重采样，也可以动态调整。

### samplingClock

无 setter
用于访问当前采样所用的 [DateTime] 和 `StopWatch` 对象。

在调试构建和测试中会被 [debugSamplingClock] 覆盖。在测试环境下使用此对象时，会与 [FakeAsync] 保持同步。

### samplingOffset

重采样时应使用的、相对于当前帧时间的偏移量。[samplingOffset] 预期为负值。允许设为非负值，但这实际上会禁用重采样。

## 实例方法

### cancelPointer

```dart
void cancelPointer(int pointer)
```

即将为给定指针分发一个 [PointerCancelEvent]。

该指针事件会在下一个指针事件之前、且在微任务结束之前完成分发，但不会在本次函数调用内完成。

### dispatchEvent

```dart
void dispatchEvent(PointerEvent event, HitTestResult? hitTestResult)
```

覆盖
将事件分发给 [pointerRouter] 以及命中测试结果所对应的路径。

`event` 会被路由给 [pointerRouter]。如果 `hitTestResult` 不为 null，该事件还会被发送给给定 [HitTestResult] 各条目中的每一个 [HitTestTarget]。处理器抛出的任何异常都会被捕获。

`hitTestResult` 参数只有在事件类型为 [PointerAddedEvent] 或 [PointerRemovedEvent] 时才允许为 null。

### handlePointerEvent

```dart
void handlePointerEvent(PointerEvent event)
```

将事件分发给通过对其位置进行命中测试所找到的目标。

此方法根据事件类型，将给定事件发送给 [dispatchEvent]：

- [PointerDownEvent] 和 [PointerSignalEvent] 会被分发给一次新的 [hitTest] 的结果。
- [PointerUpEvent] 和 [PointerMoveEvent] 会被分发给此前 [PointerDownEvent] 命中测试的结果。
- [PointerHoverEvent]、[PointerAddedEvent] 和 [PointerRemovedEvent] 在分发时不带任何命中测试结果。

### hitTestInView

```dart
void hitTestInView(
  HitTestResult result,
  Offset position,
  int viewId,
)
```

覆盖
确定指定视图中，给定位置上有哪些 [HitTestTarget] 对象。

### resetGestureBinding

```dart
void resetGestureBinding()
```

重置 [GestureBinding] 的状态。

这会清空命中测试记录。

此方法通常在各测试之间调用。
