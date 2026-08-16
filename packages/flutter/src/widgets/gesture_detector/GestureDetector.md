---
title: GestureDetector
slug: GestureDetector-class
---

检测手势的组件。

尝试识别与其非空回调对应的手势。

如果该组件有子组件，它会依据子组件来确定自身的尺寸行为；如果没有子组件，它则会扩展以填满父组件。

{@youtube 560 315 https://www.youtube.com/watch?v=WhVXkCFPmK4}

默认情况下，带有不可见子组件的 GestureDetector 会忽略触摸；可以通过 [behavior] 来控制这一行为。

GestureDetector 同时也会监听无障碍（accessibility）事件并将其映射到相应的回调。若要忽略无障碍事件，可将 [excludeFromSemantics] 设为 true。

更多信息参见 <http://flutter.dev/to/gestures>。

Material Design 应用通常以水波纹（ink splash）效果响应触摸。[InkWell] 类实现了这一效果，可用来代替 [GestureDetector] 处理点击操作。

{@tool dartpad}
这个示例包含一个用 [GestureDetector] 包裹的黑色灯泡。点击“TURN LIGHT ON”按钮时，通过设置 `_lights` 字段将灯泡变为黄色；再次点击“TURN LIGHT OFF”时又变回原样。

** See code in examples/api/lib/widgets/gesture_detector/gesture_detector.0.dart **
{@end-tool}

{@tool dartpad}
这个示例使用一个 [Container] 包裹一个用于检测点击的 [GestureDetector] 组件。

由于该 [GestureDetector] 没有子组件，它会采用父组件的尺寸，使外层 [Container] 的整个区域都可点击。点击时，通过设置 `_color` 字段将 [Container] 变为黄色；再次点击则恢复为白色。

** See code in examples/api/lib/widgets/gesture_detector/gesture_detector.1.dart **
{@end-tool}

### 故障排查

为什么父级的 [GestureDetector.onTap] 方法没有被调用？

假设有一个带 onTap 回调的父级 [GestureDetector]，以及一个同样定义了 onTap 回调的子级 GestureDetector：当点击内层的 GestureDetector 时，两个 GestureDetector 都会向手势竞技场（gesture arena）中发送一个 [GestureRecognizer]，这是因为指针坐标同时落在两个 GestureDetector 的边界范围内。在这种情况下子级 GestureDetector 会获胜，因为它是最先进入竞技场的，遵循先到先得的规则。于是子级的 onTap 被调用，而父级的则不会被调用，因为该手势已被消耗。关于手势消歧的更多信息参见：[手势消歧](https://flutter.dev/to/gesture-disambiguation)。

将 [GestureDetector.behavior] 设为 [HitTestBehavior.opaque] 或 [HitTestBehavior.translucent] 对父子关系没有影响：两个 GestureDetector 仍会各自向手势竞技场发送一个 GestureRecognizer，只有一个能获胜。

有些回调（例如 onTapDown）可能在识别器赢得竞技场之前就已触发，而另一些回调（例如 onTapCancel）即使识别器在竞技场中落败也依然会触发。因此上面例子中的父级检测器即便在竞技场中落败，也可能仍会调用其部分回调。

{@tool dartpad}
这个示例中，一个 [GestureDetector] 包裹了一个绿色的 [Container]，另一个 GestureDetector 包裹了一个黄色的 Container，后者是绿色 Container 的子组件。两个 GestureDetector 都定义了 onTap 回调，回调被调用时会给对应的 Container 加上红色边框。

点击绿色 Container 时，其父级 GestureDetector 进入手势竞技场。由于没有与之竞争的 GestureDetector，它获胜，绿色 Container 随即显示红色边框。点击黄色 Container 时，其父级 GestureDetector 进入手势竞技场，同时包裹绿色 Container 的 GestureDetector 也会进入竞技场（因为指针事件坐标同时位于两个 GestureDetector 的边界内）。包裹黄色 Container 的 GestureDetector 获胜，因为它是最先进入竞技场的检测器。

这个示例将 [debugPrintGestureArenaDiagnostics] 设为 true，该标志位会打印出与手势竞技场相关的有用信息。

将 [GestureDetector.behavior] 属性改为 [HitTestBehavior.translucent] 或 [HitTestBehavior.opaque] 没有影响：两个 GestureDetector 仍会各自向手势竞技场发送一个 [GestureRecognizer]，只有一个能获胜。

** See code in examples/api/lib/widgets/gesture_detector/gesture_detector.2.dart **
{@end-tool}

## 调试

出于调试目的，若要查看 [GestureDetector] 的命中测试（hit test）区域有多大，可将 [debugPaintPointersEnabled] 设为 true。

另请参阅：

- [Listener]，用于监听更底层原始指针事件的组件。
- [MouseRegion]，用于跟踪鼠标移动的组件，即使没有按下任何按键也能跟踪。
- [RawGestureDetector]，用于检测自定义手势的组件。

## 构造函数

### new

```dart
GestureDetector({
  Key? key,
  Widget? child,
  GestureTapDownCallback? onTapDown,
  GestureTapUpCallback? onTapUp,
  GestureTapCallback? onTap,
  GestureTapMoveCallback? onTapMove,
  GestureTapCancelCallback? onTapCancel,
  GestureTapCallback? onSecondaryTap,
  GestureTapDownCallback? onSecondaryTapDown,
  GestureTapUpCallback? onSecondaryTapUp,
  GestureTapCancelCallback? onSecondaryTapCancel,
  GestureTapDownCallback? onTertiaryTapDown,
  GestureTapUpCallback? onTertiaryTapUp,
  GestureTapCancelCallback? onTertiaryTapCancel,
  GestureTapDownCallback? onDoubleTapDown,
  GestureTapCallback? onDoubleTap,
  GestureTapCancelCallback? onDoubleTapCancel,
  GestureLongPressDownCallback? onLongPressDown,
  GestureLongPressCancelCallback? onLongPressCancel,
  GestureLongPressCallback? onLongPress,
  GestureLongPressStartCallback? onLongPressStart,
  GestureLongPressMoveUpdateCallback? onLongPressMoveUpdate,
  GestureLongPressUpCallback? onLongPressUp,
  GestureLongPressEndCallback? onLongPressEnd,
  GestureLongPressDownCallback? onSecondaryLongPressDown,
  GestureLongPressCancelCallback? onSecondaryLongPressCancel,
  GestureLongPressCallback? onSecondaryLongPress,
  GestureLongPressStartCallback? onSecondaryLongPressStart,
  GestureLongPressMoveUpdateCallback? onSecondaryLongPressMoveUpdate,
  GestureLongPressUpCallback? onSecondaryLongPressUp,
  GestureLongPressEndCallback? onSecondaryLongPressEnd,
  GestureLongPressDownCallback? onTertiaryLongPressDown,
  GestureLongPressCancelCallback? onTertiaryLongPressCancel,
  GestureLongPressCallback? onTertiaryLongPress,
  GestureLongPressStartCallback? onTertiaryLongPressStart,
  GestureLongPressMoveUpdateCallback? onTertiaryLongPressMoveUpdate,
  GestureLongPressUpCallback? onTertiaryLongPressUp,
  GestureLongPressEndCallback? onTertiaryLongPressEnd,
  GestureDragDownCallback? onVerticalDragDown,
  GestureDragStartCallback? onVerticalDragStart,
  GestureDragUpdateCallback? onVerticalDragUpdate,
  GestureDragEndCallback? onVerticalDragEnd,
  GestureDragCancelCallback? onVerticalDragCancel,
  GestureDragDownCallback? onHorizontalDragDown,
  GestureDragStartCallback? onHorizontalDragStart,
  GestureDragUpdateCallback? onHorizontalDragUpdate,
  GestureDragEndCallback? onHorizontalDragEnd,
  GestureDragCancelCallback? onHorizontalDragCancel,
  GestureForcePressStartCallback? onForcePressStart,
  GestureForcePressPeakCallback? onForcePressPeak,
  GestureForcePressUpdateCallback? onForcePressUpdate,
  GestureForcePressEndCallback? onForcePressEnd,
  GestureDragDownCallback? onPanDown,
  GestureDragStartCallback? onPanStart,
  GestureDragUpdateCallback? onPanUpdate,
  GestureDragEndCallback? onPanEnd,
  GestureDragCancelCallback? onPanCancel,
  GestureScaleStartCallback? onScaleStart,
  GestureScaleUpdateCallback? onScaleUpdate,
  GestureScaleEndCallback? onScaleEnd,
  HitTestBehavior? behavior,
  bool excludeFromSemantics = false,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  bool trackpadScrollCausesScale = false,
  Offset trackpadScrollToScaleFactor = kDefaultTrackpadScrollToScaleFactor,
  Set<PointerDeviceKind>? supportedDevices,
})
```

创建一个检测手势的组件。

平移（pan）和缩放（scale）回调不能同时使用，因为缩放是平移的超集。请改用缩放回调。

水平和垂直拖动回调不能同时使用，因为水平和垂直拖动的组合就是平移。请改用平移回调。

{@youtube 560 315 https://www.youtube.com/watch?v=WhVXkCFPmK4}

默认情况下，手势检测器会向组件树贡献语义信息，供辅助技术使用。

## 实例属性

### behavior

决定命中测试时该手势检测器应表现出的行为：命中测试如何向子组件传播，以及是否要考虑位于该组件后面的目标。

若 [child] 不为空，默认值为 [HitTestBehavior.deferToChild]；若 child 为空，默认值为 [HitTestBehavior.translucent]。

可选值及其含义参见 [HitTestBehavior]。

### child

组件树中位于该组件下方的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### dragStartBehavior

决定拖动起始行为的处理方式。

若设为 [DragStartBehavior.start]，拖动手势的行为将从其赢得竞技场的位置开始；若设为 [DragStartBehavior.down]，则从首次检测到按下事件的位置开始。

一般而言，设为 [DragStartBehavior.start] 会让拖动动画更平滑，设为 [DragStartBehavior.down] 则会让拖动行为的响应感稍强一些。

默认的拖动起始行为是 [DragStartBehavior.start]。

该设置只影响 [VerticalDragGestureRecognizer]、[HorizontalDragGestureRecognizer] 和 [PanGestureRecognizer] 的 [DragGestureRecognizer.onStart] 回调。

另请参阅：

- [DragGestureRecognizer.dragStartBehavior]，其中给出了不同行为的示例。

### excludeFromSemantics

是否将这些手势排除在语义树之外。例如，用于显示工具提示（tooltip）的长按手势会被排除，因为工具提示本身已经直接包含在语义树中，若再加上一个用于显示它的手势会导致信息重复。

### onDoubleTap

用户用主按键在同一位置快速连续点击了屏幕两次。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onDoubleTapCancel

之前触发 [onDoubleTapDown] 的指针最终不会引发双击。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onDoubleTapDown

一个可能引发双击的指针已在特定位置接触屏幕。

在第二次点击的按下事件之后立即触发。

如果用户完成双击且该手势获胜，[onDoubleTap] 会在此回调之后被调用；否则 [onDoubleTapCancel] 会在此回调之后被调用。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onForcePressEnd

由 [onForcePressStart] 跟踪的指针不再接触屏幕。

该回调仅会在支持压力检测的屏幕设备上触发。

### onForcePressPeak

指针接触屏幕并以最大力度按压。力度大小至少为 [ForcePressGestureRecognizer.peakPressure]。

该回调仅会在支持压力检测的屏幕设备上触发。

### onForcePressStart

指针接触屏幕并以足够的力度按压，从而引发一次力度按压（force press）。力度大小至少为 [ForcePressGestureRecognizer.startPressure]。

该回调仅会在支持压力检测的屏幕设备上触发。

### onForcePressUpdate

指针接触屏幕，此前已超过 [ForcePressGestureRecognizer.startPressure]，并且正在屏幕平面上移动、以变化的力度按压屏幕，或两者同时发生。

该回调仅会在支持压力检测的屏幕设备上触发。

### onHorizontalDragCancel

之前触发 [onHorizontalDragDown] 的指针没有完成手势。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onHorizontalDragDown

指针已用主按键接触屏幕，并可能开始水平移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onHorizontalDragEnd

之前用主按键接触屏幕并水平移动的指针已不再接触屏幕，且在停止接触屏幕时正以特定速度移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onHorizontalDragStart

指针已用主按键接触屏幕，并已开始水平移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onHorizontalDragUpdate

指针正用主按键接触屏幕并水平移动，且沿水平方向发生了新的移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onLongPress

当识别到使用主按键的长按手势时调用。

在指针于同一位置持续接触屏幕较长时间后触发。

这与 [onLongPressStart] 等效（且紧接在其后被调用）。两者唯一的区别在于，该回调不包含指针最初接触屏幕位置的详细信息。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onLongPress]，它在手势层暴露了这个回调。

### onLongPressCancel

之前触发 [onLongPressDown] 的指针最终不会引发长按。

若此前已触发过 [onLongPressDown]，则该手势在竞技场中落败时会触发本回调。

如果用户完成了长按并且该手势获胜，则改为调用 [onLongPressStart] 和 [onLongPress]。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onLongPressCancel]，它在手势层暴露了这个回调。

### onLongPressDown

指针已用主按键接触屏幕，这可能是长按的开始。

在指针按下事件之后触发。

如果用户完成长按且该手势获胜，[onLongPressStart] 会在此回调之后被调用；否则 [onLongPressCancel] 会在此回调之后被调用。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。
- [onSecondaryLongPressDown]，用于次按键的类似回调。
- [onTertiaryLongPressDown]，用于第三按键的类似回调。
- [LongPressGestureRecognizer.onLongPressDown]，它在手势层暴露了这个回调。

### onLongPressEnd

之前用主按键触发长按的指针已停止接触屏幕。

这与 [onLongPressUp] 等效（且紧接在其之前被调用）。两者唯一的区别在于，该回调包含指针停止接触屏幕时的状态详情，而 [onLongPressUp] 不包含。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onLongPressEnd]，它在手势层暴露了这个回调。

### onLongPressMoveUpdate

指针在以主按键长按之后被拖动移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onLongPressMoveUpdate]，它在手势层暴露了这个回调。

### onLongPressStart

当识别到使用主按键的长按手势时调用。

在指针于同一位置持续接触屏幕较长时间后触发。

这与 [onLongPress] 等效（且紧接在其之前被调用）。两者唯一的区别在于，该回调包含指针最初接触屏幕位置的详细信息，而 [onLongPress] 不包含。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onLongPressStart]，它在手势层暴露了这个回调。

### onLongPressUp

之前用主按键触发长按的指针已停止接触屏幕。

这与 [onLongPressEnd] 等效（且紧接在其后被调用）。两者唯一的区别在于，该回调不包含指针停止接触屏幕时的状态详情。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onLongPressUp]，它在手势层暴露了这个回调。

### onPanCancel

之前触发 [onPanDown] 的指针没有完成手势。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onPanDown

指针已用主按键接触屏幕，并可能开始移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onPanEnd

之前用主按键接触屏幕并正在移动的指针已不再接触屏幕，且在停止接触屏幕时正以特定速度移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onPanStart

指针已用主按键接触屏幕，并已开始移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onPanUpdate

正用主按键接触屏幕并移动的指针又发生了新的移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onScaleEnd

这些指针都已不再接触屏幕。

### onScaleStart

接触屏幕的这些指针已确立一个焦点，且初始缩放比例为 1.0。

### onScaleUpdate

接触屏幕的这些指针已指示出新的焦点和/或缩放比例。

### onSecondaryLongPress

当识别到使用次按键的长按手势时调用。

在指针于同一位置持续接触屏幕较长时间后触发。

这与 [onSecondaryLongPressStart] 等效（且紧接在其后被调用）。两者唯一的区别在于，该回调不包含指针最初接触屏幕位置的详细信息。

另请参阅：

- [kSecondaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onSecondaryLongPress]，它在手势层暴露了这个回调。

### onSecondaryLongPressCancel

之前触发 [onSecondaryLongPressDown] 的指针最终不会引发长按。

若此前已触发过 [onSecondaryLongPressDown]，则该手势在竞技场中落败时会触发本回调。

如果用户完成了长按并且该手势获胜，则改为调用 [onSecondaryLongPressStart] 和 [onSecondaryLongPress]。

另请参阅：

- [kSecondaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onSecondaryLongPressCancel]，它在手势层暴露了这个回调。

### onSecondaryLongPressDown

指针已用次按键接触屏幕，这可能是长按的开始。

在指针按下事件之后触发。

如果用户完成长按且该手势获胜，[onSecondaryLongPressStart] 会在此回调之后被调用；否则 [onSecondaryLongPressCancel] 会在此回调之后被调用。

另请参阅：

- [kSecondaryButton]，该回调所响应的按键。
- [onLongPressDown]，用于主按键的类似回调。
- [onTertiaryLongPressDown]，用于第三按键的类似回调。
- [LongPressGestureRecognizer.onSecondaryLongPressDown]，它在手势层暴露了这个回调。

### onSecondaryLongPressEnd

之前用次按键触发长按的指针已停止接触屏幕。

这与 [onSecondaryLongPressUp] 等效（且紧接在其之前被调用）。两者唯一的区别在于，该回调包含指针停止接触屏幕时的状态详情，而 [onSecondaryLongPressUp] 不包含。

另请参阅：

- [kSecondaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onSecondaryLongPressEnd]，它在手势层暴露了这个回调。

### onSecondaryLongPressMoveUpdate

指针在以次按键长按之后被拖动移动。

另请参阅：

- [kSecondaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onSecondaryLongPressMoveUpdate]，它在手势层暴露了这个回调。

### onSecondaryLongPressStart

当识别到使用次按键的长按手势时调用。

在指针于同一位置持续接触屏幕较长时间后触发。

这与 [onSecondaryLongPress] 等效（且紧接在其之前被调用）。两者唯一的区别在于，该回调包含指针最初接触屏幕位置的详细信息，而 [onSecondaryLongPress] 不包含。

另请参阅：

- [kSecondaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onSecondaryLongPressStart]，它在手势层暴露了这个回调。

### onSecondaryLongPressUp

之前用次按键触发长按的指针已停止接触屏幕。

这与 [onSecondaryLongPressEnd] 等效（且紧接在其后被调用）。两者唯一的区别在于，该回调不包含指针停止接触屏幕时的状态详情。

另请参阅：

- [kSecondaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onSecondaryLongPressUp]，它在手势层暴露了这个回调。

### onSecondaryTap

发生了一次使用次按键的点击。

在点击手势获胜时触发。如果点击手势未获胜，则改为调用 [onSecondaryTapCancel]。

另请参阅：

- [kSecondaryButton]，该回调所响应的按键。
- [onSecondaryTapUp]，与本回调同时被调用，但包含指针位置的详细信息。

### onSecondaryTapCancel

之前触发 [onSecondaryTapDown] 的指针最终不会引发点击。

若点击手势未获胜，会在 [onSecondaryTapDown] 之后调用本回调，而不是调用 [onSecondaryTapUp]。

另请参阅：

- [kSecondaryButton]，该回调所响应的按键。

### onSecondaryTapDown

一个可能引发次按键点击的指针已在特定位置接触屏幕。

即使获胜手势尚未选出，本回调也会在短暂超时后被调用。如果点击手势获胜，将调用 [onSecondaryTapUp]；否则调用 [onSecondaryTapCancel]。

另请参阅：

- [kSecondaryButton]，该回调所响应的按键。

### onSecondaryTapUp

将要引发次按键点击的指针已在特定位置停止接触屏幕。

在点击手势获胜的情况下触发。如果点击手势未获胜，则改为调用 [onSecondaryTapCancel]。

另请参阅：

- [onSecondaryTap]，紧随本回调之后触发的处理程序，不传递任何关于点击的详细信息。
- [kSecondaryButton]，该回调所响应的按键。

### onTap

发生了一次使用主按键的点击。

在点击手势获胜时触发。如果点击手势未获胜，则改为调用 [onTapCancel]。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。
- [onTapUp]，与本回调同时被调用，但包含指针位置的详细信息。

### onTapCancel

之前触发 [onTapDown] 的指针最终不会引发点击。

若点击手势未获胜，会在 [onTapDown] 之后调用本回调，而不是调用 [onTapUp] 和 [onTap]。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onTapDown

一个可能引发主按键点击的指针已在特定位置接触屏幕。

即使获胜手势尚未选出，本回调也会在短暂超时后被调用。如果点击手势获胜，将调用 [onTapUp]；否则调用 [onTapCancel]。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onTapMove

触发点击的指针发生了移动。

在点击手势被识别后指针发生移动时触发。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onTapUp

将要引发主按键点击的指针已在特定位置停止接触屏幕。

在点击手势获胜的情况下，会紧接在 [onTap] 之前触发。如果点击手势未获胜，则改为调用 [onTapCancel]。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onTertiaryLongPress

当识别到使用第三按键的长按手势时调用。

在指针于同一位置持续接触屏幕较长时间后触发。

这与 [onTertiaryLongPressStart] 等效（且紧接在其后被调用）。两者唯一的区别在于，该回调不包含指针最初接触屏幕位置的详细信息。

另请参阅：

- [kTertiaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onTertiaryLongPress]，它在手势层暴露了这个回调。

### onTertiaryLongPressCancel

之前触发 [onTertiaryLongPressDown] 的指针最终不会引发长按。

若此前已触发过 [onTertiaryLongPressDown]，则该手势在竞技场中落败时会触发本回调。

如果用户完成了长按并且该手势获胜，则改为调用 [onTertiaryLongPressStart] 和 [onTertiaryLongPress]。

另请参阅：

- [kTertiaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onTertiaryLongPressCancel]，它在手势层暴露了这个回调。

### onTertiaryLongPressDown

指针已用第三按键接触屏幕，这可能是长按的开始。

在指针按下事件之后触发。

如果用户完成长按且该手势获胜，[onTertiaryLongPressStart] 会在此回调之后被调用；否则 [onTertiaryLongPressCancel] 会在此回调之后被调用。

另请参阅：

- [kTertiaryButton]，该回调所响应的按键。
- [onLongPressDown]，用于主按键的类似回调。
- [onSecondaryLongPressDown]，用于次按键的类似回调。
- [LongPressGestureRecognizer.onTertiaryLongPressDown]，它在手势层暴露了这个回调。

### onTertiaryLongPressEnd

之前用第三按键触发长按的指针已停止接触屏幕。

这与 [onTertiaryLongPressUp] 等效（且紧接在其之前被调用）。两者唯一的区别在于，该回调包含指针停止接触屏幕时的状态详情，而 [onTertiaryLongPressUp] 不包含。

另请参阅：

- [kTertiaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onTertiaryLongPressEnd]，它在手势层暴露了这个回调。

### onTertiaryLongPressMoveUpdate

指针在以第三按键长按之后被拖动移动。

另请参阅：

- [kTertiaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onTertiaryLongPressMoveUpdate]，它在手势层暴露了这个回调。

### onTertiaryLongPressStart

当识别到使用第三按键的长按手势时调用。

在指针于同一位置持续接触屏幕较长时间后触发。

这与 [onTertiaryLongPress] 等效（且紧接在其之前被调用）。两者唯一的区别在于，该回调包含指针最初接触屏幕位置的详细信息，而 [onTertiaryLongPress] 不包含。

另请参阅：

- [kTertiaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onTertiaryLongPressStart]，它在手势层暴露了这个回调。

### onTertiaryLongPressUp

之前用第三按键触发长按的指针已停止接触屏幕。

这与 [onTertiaryLongPressEnd] 等效（且紧接在其后被调用）。两者唯一的区别在于，该回调不包含指针停止接触屏幕时的状态详情。

另请参阅：

- [kTertiaryButton]，该回调所响应的按键。
- [LongPressGestureRecognizer.onTertiaryLongPressUp]，它在手势层暴露了这个回调。

### onTertiaryTapCancel

之前触发 [onTertiaryTapDown] 的指针最终不会引发点击。

若点击手势未获胜，会在 [onTertiaryTapDown] 之后调用本回调，而不是调用 [onTertiaryTapUp]。

另请参阅：

- [kTertiaryButton]，该回调所响应的按键。

### onTertiaryTapDown

一个可能引发第三按键点击的指针已在特定位置接触屏幕。

即使获胜手势尚未选出，本回调也会在短暂超时后被调用。如果点击手势获胜，将调用 [onTertiaryTapUp]；否则调用 [onTertiaryTapCancel]。

另请参阅：

- [kTertiaryButton]，该回调所响应的按键。

### onTertiaryTapUp

将要引发第三按键点击的指针已在特定位置停止接触屏幕。

在点击手势获胜的情况下触发。如果点击手势未获胜，则改为调用 [onTertiaryTapCancel]。

另请参阅：

- [kTertiaryButton]，该回调所响应的按键。

### onVerticalDragCancel

之前触发 [onVerticalDragDown] 的指针没有完成手势。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onVerticalDragDown

指针已用主按键接触屏幕，并可能开始垂直移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onVerticalDragEnd

之前用主按键接触屏幕并垂直移动的指针已不再接触屏幕，且在停止接触屏幕时正以特定速度移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onVerticalDragStart

指针已用主按键接触屏幕，并已开始垂直移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### onVerticalDragUpdate

正用主按键接触屏幕并垂直移动的指针沿垂直方向发生了新的移动。

另请参阅：

- [kPrimaryButton]，该回调所响应的按键。

### supportedDevices

允许被识别的设备种类。

若设为 null，则所有设备类型的事件都会被识别。默认为 null。

### trackpadScrollCausesScale

{@macro flutter.gestures.scale.trackpadScrollCausesScale}

### trackpadScrollToScaleFactor

{@macro flutter.gestures.scale.trackpadScrollToScaleFactor}
