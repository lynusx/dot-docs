---
title: TapGestureRecognizer
slug: TapGestureRecognizer-class
---

识别点击手势。

手势识别器会参与手势竞技场，以便区分各个潜在的手势。此过程由 [GestureArenaManager] 管理。

[TapGestureRecognizer] 会将该指针事件序列中涉及的所有指针都视为属于同一个手势。因此，在一次点击序列过程中出现的额外指针交互不会被识别为额外的点击。例如，按下 1、按下 2、抬起 1、抬起 2 这一序列只会在抬起 1 时产生一次点击。

[TapGestureRecognizer] 只有在至少存在一个非空的 `onTap*` 回调时，才会参与 [kPrimaryButton] 指针事件的竞争；只有在至少存在一个非空的 `onSecondaryTap*` 回调时，才会参与 [kSecondaryButton] 事件的竞争；只有在至少存在一个非空的 `onTertiaryTap*` 回调时，才会参与 [kTertiaryButton] 事件的竞争。如果没有任何回调，它就是一个空操作。

{@template flutter.gestures.tap.TapGestureRecognizer.allowedButtonsFilter}
[allowedButtonsFilter] 参数只能让该识别器限制其接受的按钮，而不能让它识别超出其原本已支持的按钮范围（kPrimaryButton、kSecondaryButton 或 kTertiaryButton）。因此，`kPrimaryButton & kSecondaryButton` 这种组合值会被忽略，但 `kPrimaryButton | kSecondaryButton` 是被允许的，只要每次只选中其中一个即可。
{@endtemplate}

另请参阅：

- [GestureDetector.onTap]，使用了该识别器。
- [MultiTapGestureRecognizer]

## 构造函数

### new

```dart
TapGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
  double? preAcceptSlopTolerance,
  double? postAcceptSlopTolerance,
})
```

创建一个点击手势识别器。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### onSecondaryTap

{@template flutter.gestures.tap.TapGestureRecognizer.onSecondaryTap}
某个指针已停止接触屏幕，该操作被识别为一次次按钮点击。
{@endtemplate}

如果该识别器凭此抬起事件赢得竞技场，或此前已经赢得竞技场，则会在抬起事件发生时触发此回调，紧随 [onSecondaryTapUp] 之后。

如果该识别器未能赢得竞技场，则会改为调用 [onSecondaryTapCancel]。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。
- [onSecondaryTapUp]，时机相同，但带有详情信息。
- [GestureDetector.onSecondaryTap]，暴露了此回调。

### onSecondaryTapCancel

{@template flutter.gestures.tap.TapGestureRecognizer.onSecondaryTapCancel}
先前触发了 [onSecondaryTapDown] 的指针，最终不会导致一次点击。
{@endtemplate}

如果之前已触发过 [onSecondaryTapDown]，则该手势一旦在竞技场中失利，就会触发此回调。

如果该识别器赢得了竞技场，则会改为调用 [onSecondaryTapUp]。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。
- [onTapCancel]，类似的回调，但针对主按钮。
- [onTertiaryTapCancel]，类似的回调，但针对第三按钮。
- [GestureDetector.onSecondaryTapCancel]，暴露了此回调。

### onSecondaryTapDown

{@template flutter.gestures.tap.TapGestureRecognizer.onSecondaryTapDown}
某个指针已在某个位置以次按钮接触了屏幕，这可能是一次次按钮点击的开始。
{@endtemplate}

此回调会在按下事件之后触发，触发时机为短暂超时（[deadline]）结束、或该手势已赢得竞技场，以两者中先发生的为准。

如果该识别器未能赢得竞技场，接下来会调用 [onSecondaryTapCancel]；否则接下来会调用 [onSecondaryTapUp]。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。
- [onTapDown]，类似的回调，但针对主按钮。
- [onTertiaryTapDown]，类似的回调，但针对第三按钮。
- [TapDownDetails]，作为该回调的参数被传入。
- [GestureDetector.onSecondaryTapDown]，暴露了此回调。

### onSecondaryTapUp

{@template flutter.gestures.tap.TapGestureRecognizer.onSecondaryTapUp}
某个指针已在某个位置停止接触屏幕，该操作被识别为一次次按钮点击。
{@endtemplate}

如果该识别器凭此抬起事件赢得竞技场，或此前已经赢得竞技场，则会在抬起事件发生时触发此回调。

如果该识别器未能赢得竞技场，则会改为调用 [onSecondaryTapCancel]。

另请参阅：

- [onSecondaryTap]，紧随此回调之后触发的处理程序，不传递有关该点击的任何详情。
- [kSecondaryButton]，此回调所响应的按钮。
- [onTapUp]，类似的回调，但针对主按钮。
- [onTertiaryTapUp]，类似的回调，但针对第三按钮。
- [TapUpDetails]，作为该回调的参数被传入。
- [GestureDetector.onSecondaryTapUp]，暴露了此回调。

### onTap

某个指针已停止接触屏幕，该操作被识别为一次主按钮点击。

如果该识别器凭此抬起事件赢得竞技场，或此前已经赢得竞技场，则会在抬起事件发生时触发此回调，紧随 [onTapUp] 之后。

如果该识别器未能赢得竞技场，则会改为调用 [onTapCancel]。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [onSecondaryTap]，类似的回调，但针对次按钮。
- [onTapUp]，时机相同，但带有详情信息。
- [GestureDetector.onTap]，暴露了此回调。

### onTapCancel

{@template flutter.gestures.tap.TapGestureRecognizer.onTapCancel}
先前触发了 [onTapDown] 的指针，最终不会导致一次点击。
{@endtemplate}

如果之前已触发过 [onTapDown]，则该手势一旦在竞技场中失利，就会触发此回调。

如果该识别器赢得了竞技场，则会改为调用 [onTapUp] 和 [onTap]。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [onSecondaryTapCancel]，类似的回调，但针对次按钮。
- [onTertiaryTapCancel]，类似的回调，但针对第三按钮。
- [GestureDetector.onTapCancel]，暴露了此回调。

### onTapDown

{@template flutter.gestures.tap.TapGestureRecognizer.onTapDown}
某个指针已在某个位置以主按钮接触了屏幕，这可能是一次点击的开始。
{@endtemplate}

此回调会在按下事件之后触发，触发时机为短暂超时（[deadline]）结束、或该手势已赢得竞技场，以两者中先发生的为准。

如果该识别器未能赢得竞技场，接下来会调用 [onTapCancel]；否则接下来会调用 [onTapUp]。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [onSecondaryTapDown]，类似的回调，但针对次按钮。
- [onTertiaryTapDown]，类似的回调，但针对第三按钮。
- [TapDownDetails]，作为该回调的参数被传入。
- [GestureDetector.onTapDown]，暴露了此回调。

### onTapMove

触发了点击的指针发生了移动。

该点击手势被识别、且指针开始移动之后，会触发此回调。

如果指针移动超出 `postAcceptSlopTolerance` 所定义的距离，该点击就会被取消。若想让 `onTapMove` 更有用，可以考虑将 `postAcceptSlopTolerance` 设置为一个较大的值，或设置为 `null` 以不限制移动距离。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [GestureDetector.onTapMove]，暴露了此回调。

### onTapUp

{@template flutter.gestures.tap.TapGestureRecognizer.onTapUp}
某个指针已在某个位置停止接触屏幕，该操作被识别为一次主按钮点击。
{@endtemplate}

如果该识别器凭此抬起事件赢得竞技场，或此前已经赢得竞技场，则会在抬起事件发生时触发此回调，紧随其后会调用 [onTap]。

如果该识别器未能赢得竞技场，则会改为调用 [onTapCancel]。

另请参阅：

- [kPrimaryButton]，此回调所响应的按钮。
- [onSecondaryTapUp]，类似的回调，但针对次按钮。
- [onTertiaryTapUp]，类似的回调，但针对第三按钮。
- [TapUpDetails]，作为该回调的参数被传入。
- [GestureDetector.onTapUp]，暴露了此回调。

### onTertiaryTapCancel

先前触发了 [onTertiaryTapDown] 的指针，最终不会导致一次点击。

如果之前已触发过 [onTertiaryTapDown]，则该手势一旦在竞技场中失利，就会触发此回调。

如果该识别器赢得了竞技场，则会改为调用 [onTertiaryTapUp]。

另请参阅：

- [kSecondaryButton]，此回调所响应的按钮。
- [onTapCancel]，类似的回调，但针对主按钮。
- [onSecondaryTapCancel]，类似的回调，但针对次按钮。
- [GestureDetector.onTertiaryTapCancel]，暴露了此回调。

### onTertiaryTapDown

某个指针已在某个位置以第三按钮接触了屏幕，这可能是一次第三按钮点击的开始。

此回调会在按下事件之后触发，触发时机为短暂超时（[deadline]）结束、或该手势已赢得竞技场，以两者中先发生的为准。

如果该识别器未能赢得竞技场，接下来会调用 [onTertiaryTapCancel]；否则接下来会调用 [onTertiaryTapUp]。

另请参阅：

- [kTertiaryButton]，此回调所响应的按钮。
- [onTapDown]，类似的回调，但针对主按钮。
- [onSecondaryTapDown]，类似的回调，但针对次按钮。
- [TapDownDetails]，作为该回调的参数被传入。
- [GestureDetector.onTertiaryTapDown]，暴露了此回调。

### onTertiaryTapUp

某个指针已在某个位置停止接触屏幕，该操作被识别为一次第三按钮点击。

如果该识别器凭此抬起事件赢得竞技场，或此前已经赢得竞技场，则会在抬起事件发生时触发此回调。

如果该识别器未能赢得竞技场，则会改为调用 [onTertiaryTapCancel]。

另请参阅：

- [kTertiaryButton]，此回调所响应的按钮。
- [onTapUp]，类似的回调，但针对主按钮。
- [onSecondaryTapUp]，类似的回调，但针对次按钮。
- [TapUpDetails]，作为该回调的参数被传入。
- [GestureDetector.onTertiaryTapUp]，暴露了此回调。
