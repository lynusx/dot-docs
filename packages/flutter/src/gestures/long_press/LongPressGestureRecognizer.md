---
title: LongPressGestureRecognizer
slug: LongPressGestureRecognizer-class
---

识别用户在同一位置按下并保持较长时间的手势。

在被识别之前，手势的位置在 500ms 内不得偏离触摸按下点。一旦手势被接受，手指便可以移动，从而触发 [onLongPressMoveUpdate] 回调，除非指定了 [postAcceptSlopTolerance] 构造函数参数。

只要 [kPrimaryButton]、[kSecondaryButton] 和/或 [kTertiaryButton] 中至少有一个对应的回调非空，[LongPressGestureRecognizer] 就可能针对这些按钮的指针事件展开竞争。如果没有任何回调，则不执行任何操作。

## 构造函数

### new

```dart
LongPressGestureRecognizer({
  Duration? duration,
  double? postAcceptSlopTolerance = null,
  Set<PointerDeviceKind>? supportedDevices,
  Object? debugOwner,
  AllowedButtonsFilter? allowedButtonsFilter,
})
```

创建一个长按手势识别器。

建议在创建此对象后设置 [onLongPressStart] 回调。

[postAcceptSlopTolerance] 参数用于指定长按触发后，手势相对起始点可允许偏离的最大距离。若手势偏离超过该距离，后续的回调（[onLongPressMoveUpdate]、[onLongPressUp]、[onLongPressEnd]）将不再触发。默认值为 null，即长按被接受后手势可以无限制地移动。

[duration] 参数可用于覆盖识别长按所需的默认时长。

{@macro flutter.gestures.tap.TapGestureRecognizer.allowedButtonsFilter}

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### onLongPress

当识别出主按钮的长按手势时调用。

此回调与 [onLongPressStart] 等效（并紧随其后调用），二者唯一的区别在于此回调不包含指针最初接触屏幕位置的详情。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。

### onLongPressCancel

当此前触发过 [onLongPressDown] 的指针最终不会导致长按时调用。

如果此前已触发过 [onLongPressDown]，则该手势在竞技场中落败后即会触发此回调。

如果此识别器在竞技场中胜出，则改为调用 [onLongPressStart] 和 [onLongPress]。

如果手势因超出 [postAcceptSlopTolerance] 而被停用，则不会调用此回调，因为此时手势已经在竞技场中胜出。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。

### onLongPressDown

当指针使用主按钮在屏幕上的某个位置接触时调用，这可能是长按的开始。

此回调在指针按下事件之后触发。

如果此识别器未能在竞技场中胜出，接下来会调用 [onLongPressCancel]；否则接下来会调用 [onLongPressStart]。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [onSecondaryLongPressDown]，与此类似但针对次按钮的回调。
- [onTertiaryLongPressDown]，与此类似但针对第三按钮的回调。
- [LongPressDownDetails]，作为参数传递给此回调。
- [GestureDetector.onLongPressDown]，在组件中暴露此回调。

### onLongPressEnd

当主按钮的长按手势结束、指针不再接触屏幕时调用。

此回调与 [onLongPressUp] 等效（并紧随其前调用），二者唯一的区别在于此回调包含指针停止接触屏幕时的状态详情，而 [onLongPressUp] 不包含。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [LongPressEndDetails]，作为参数传递给此回调。

### onLongPressMoveUpdate

当主按钮的长按手势被识别后发生移动时调用。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [LongPressMoveUpdateDetails]，作为参数传递给此回调。

### onLongPressStart

当识别出主按钮的长按手势时调用。

此回调与 [onLongPress] 等效（并紧随其前调用），二者唯一的区别在于此回调包含指针最初接触屏幕位置的详情，而 [onLongPress] 不包含。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [LongPressStartDetails]，作为参数传递给此回调。

### onLongPressUp

当主按钮的长按手势结束、指针不再接触屏幕时调用。

此回调与 [onLongPressEnd] 等效（并紧随其后调用），二者唯一的区别在于此回调不包含指针停止接触屏幕时的状态详情。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。

### onSecondaryLongPress

当识别出次按钮的长按手势时调用。

此回调与 [onSecondaryLongPressStart] 等效（并紧随其后调用），二者唯一的区别在于此回调不包含指针最初接触屏幕位置的详情。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。

### onSecondaryLongPressCancel

当此前触发过 [onSecondaryLongPressDown] 的指针最终不会导致长按时调用。

如果此前已触发过 [onSecondaryLongPressDown]，则该手势在竞技场中落败后即会触发此回调。

如果此识别器在竞技场中胜出，则改为调用 [onSecondaryLongPressStart] 和 [onSecondaryLongPress]。

如果手势因超出 [postAcceptSlopTolerance] 而被停用，则不会调用此回调，因为此时手势已经在竞技场中胜出。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。

### onSecondaryLongPressDown

当指针使用次按钮在屏幕上的某个位置接触时调用，这可能是长按的开始。

此回调在指针按下事件之后触发。

如果此识别器未能在竞技场中胜出，接下来会调用 [onSecondaryLongPressCancel]；否则接下来会调用 [onSecondaryLongPressStart]。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。
- [onLongPressDown]，与此类似但针对主按钮的回调。
- [onTertiaryLongPressDown]，与此类似但针对第三按钮的回调。
- [LongPressDownDetails]，作为参数传递给此回调。
- [GestureDetector.onSecondaryLongPressDown]，在组件中暴露此回调。

### onSecondaryLongPressEnd

当次按钮的长按手势结束、指针不再接触屏幕时调用。

此回调与 [onSecondaryLongPressUp] 等效（并紧随其前调用），二者唯一的区别在于此回调包含指针停止接触屏幕时的状态详情，而 [onSecondaryLongPressUp] 不包含。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。
- [LongPressEndDetails]，作为参数传递给此回调。

### onSecondaryLongPressMoveUpdate

当次按钮的长按手势被识别后发生移动时调用。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。
- [LongPressMoveUpdateDetails]，作为参数传递给此回调。

### onSecondaryLongPressStart

当识别出次按钮的长按手势时调用。

此回调与 [onSecondaryLongPress] 等效（并紧随其前调用），二者唯一的区别在于此回调包含指针最初接触屏幕位置的详情，而 [onSecondaryLongPress] 不包含。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。
- [LongPressStartDetails]，作为参数传递给此回调。

### onSecondaryLongPressUp

当次按钮的长按手势结束、指针不再接触屏幕时调用。

此回调与 [onSecondaryLongPressEnd] 等效（并紧随其后调用），二者唯一的区别在于此回调不包含指针停止接触屏幕时的状态详情。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。

### onTertiaryLongPress

当识别出第三按钮的长按手势时调用。

此回调与 [onTertiaryLongPressStart] 等效（并紧随其后调用），二者唯一的区别在于此回调不包含指针最初接触屏幕位置的详情。

另请参阅：

- [kTertiaryButton]，此回调所响应的按钮。

### onTertiaryLongPressCancel

当此前触发过 [onTertiaryLongPressDown] 的指针最终不会导致长按时调用。

如果此前已触发过 [onTertiaryLongPressDown]，则该手势在竞技场中落败后即会触发此回调。

如果此识别器在竞技场中胜出，则改为调用 [onTertiaryLongPressStart] 和 [onTertiaryLongPress]。

如果手势因超出 [postAcceptSlopTolerance] 而被停用，则不会调用此回调，因为此时手势已经在竞技场中胜出。

另请参阅：

- [kTertiaryButton]，此回调所响应的按钮。

### onTertiaryLongPressDown

当指针使用第三按钮在屏幕上的某个位置接触时调用，这可能是长按的开始。

此回调在指针按下事件之后触发。

如果此识别器未能在竞技场中胜出，接下来会调用 [onTertiaryLongPressCancel]；否则接下来会调用 [onTertiaryLongPressStart]。

另请参阅：

- [kTertiaryButton]，此回调所响应的按钮。
- [onLongPressDown]，与此类似但针对主按钮的回调。
- [onSecondaryLongPressDown]，与此类似但针对次按钮的回调。
- [LongPressDownDetails]，作为参数传递给此回调。
- [GestureDetector.onTertiaryLongPressDown]，在组件中暴露此回调。

### onTertiaryLongPressEnd

当第三按钮的长按手势结束、指针不再接触屏幕时调用。

此回调与 [onTertiaryLongPressUp] 等效（并紧随其前调用），二者唯一的区别在于此回调包含指针停止接触屏幕时的状态详情，而 [onTertiaryLongPressUp] 不包含。

另请参阅：

- [kTertiaryButton]，此回调所响应的按钮。
- [LongPressEndDetails]，作为参数传递给此回调。

### onTertiaryLongPressMoveUpdate

当第三按钮的长按手势被识别后发生移动时调用。

另请参阅：

- [kTertiaryButton]，此回调所响应的按钮。
- [LongPressMoveUpdateDetails]，作为参数传递给此回调。

### onTertiaryLongPressStart

当识别出第三按钮的长按手势时调用。

此回调与 [onTertiaryLongPress] 等效（并紧随其前调用），二者唯一的区别在于此回调包含指针最初接触屏幕位置的详情，而 [onTertiaryLongPress] 不包含。

另请参阅：

- [kTertiaryButton]，此回调所响应的按钮。
- [LongPressStartDetails]，作为参数传递给此回调。

### onTertiaryLongPressUp

当第三按钮的长按手势结束、指针不再接触屏幕时调用。

此回调与 [onTertiaryLongPressEnd] 等效（并紧随其后调用），二者唯一的区别在于此回调不包含指针停止接触屏幕时的状态详情。

另请参阅：

- [kTertiaryButton]，此回调所响应的按钮。
