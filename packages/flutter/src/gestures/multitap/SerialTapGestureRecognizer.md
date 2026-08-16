---
title: SerialTapGestureRecognizer
slug: SerialTapGestureRecognizer-class
---

识别连续点击（一系列点击）。

如果一组点击在同一位置（允许一定容差）快速连续发生，则这组点击被视为“同属一个系列”。该系列中的点击次数即为其计数。例如，双击就是计数为二的点击系列的一种特殊情况。

### Gesture arena behavior

[SerialTapGestureRecognizer] 会针对所有指针事件展开竞争（不论按钮）。如果判定某个手势不是点击（例如指针在接触屏幕期间拖动距离过大），它会宣告落败；而对于每次识别出的点击，它都会立即宣告胜出。

每当指针接触屏幕，此识别器都会将该手势加入竞技场。这意味着随着一个点击系列的推进，此识别器会在竞技场中产生多个获胜条目。

如果在指针接触屏幕期间此识别器在竞技场中落败（无论是自行宣告落败，还是被其他识别器宣告胜出），它会触发 [onSerialTapCancel]，且不会触发 [onSerialTapUp]。

### Button behavior

一个点击系列被定义为所有点击都使用相同的按钮。如果在系列进行中出现按钮组合不同的点击，它会“抢占”该系列并开启一个新系列，计数重新开始。

### Interleaving tap behavior

只有当一次点击*已完成*，后续点击才能被视为与其“同属一个系列”。因此，如果点击 A 正在进行中（已收到按下事件，但尚未收到对应的抬起事件），此时点击 B 开始（另一个指针接触屏幕），则点击 A 会触发 [onSerialTapCancel]，而点击 B 会开启一个新系列（点击 B 的 [SerialTapDownDetails.count] 将为 1）。

### Relation to `TapGestureRecognizer` and `DoubleTapGestureRecognizer`

[SerialTapGestureRecognizer] 会为每次识别出的点击触发 [onSerialTapDown] 和 [onSerialTapUp]（并在详情中传递计数），无论该点击是单击、双击等哪一种。这使它在需要响应系列中每一次点击的场景中格外有用。相比之下，[DoubleTapGestureRecognizer] 只有在用户完成双击时才会触发；而 [TapGestureRecognizer] 在与 `DoubleTapGestureRecognizer` 竞争、且用户执行了双击时则*不会*触发。

例如，考虑这样一个列表项：第一次点击时应*被选中*，双击时应*打开编辑对话框*。如果同时使用 [TapGestureRecognizer] 和 [DoubleTapGestureRecognizer]，会出现以下几个问题：

1. 如果用户单击列表项，要等到足够长的时间过去、排除双击的可能性后，才会选中该列表项。2. 如果用户双击列表项，该列表项则完全不会被选中。

解决方案是使用 [SerialTapGestureRecognizer]，并根据点击次数来选择是选中列表项还是打开编辑对话框。

### When competing with `TapGestureRecognizer` and `DoubleTapGestureRecognizer`

与 [TapGestureRecognizer] 和 [DoubleTapGestureRecognizer] 不同，[SerialTapGestureRecognizer] 在检测到点击时会主动宣告胜出，因此当它与那些手势识别器竞争时，无论哪个识别器先进入竞技场，它都会胜出。

## 构造函数

### new

```dart
SerialTapGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

创建一个连续点击手势识别器。

## 实例属性

### isTrackingPointer

无设置器
指示此识别器当前是否正在追踪一个与屏幕保持接触的指针。

如果为 true，则意味着 [onSerialTapDown] 已触发，但 [onSerialTapCancel] 和 [onSerialTapUp] 均尚未触发。

### onSerialTapCancel

此前触发过 [onSerialTapDown] 的指针最终不会触发对应的 [onSerialTapUp]。

如果用户完成了连续点击，则改为调用 [onSerialTapUp]。

传递给此回调的 [SerialTapCancelDetails.count] 与传递给 [onSerialTapDown] 回调的 [SerialTapDownDetails.count] 一致。

### onSerialTapDown

指针接触了屏幕上的某个位置，这可能是连续点击的开始。

如果此识别器在连续点击完成前于竞技场中落败（无论是因为该手势最终不是点击，还是因为其他识别器胜出），接下来会调用 [onSerialTapCancel]；否则接下来会调用 [onSerialTapUp]。

传递给此回调的 [SerialTapDownDetails.count] 指定了该系列的点击次数。

### onSerialTapUp

指针在屏幕上某个位置停止了接触，表示完成了一次连续点击。

如果用户未完成该次点击，或其他识别器在竞技场中胜出，则改为调用 [onSerialTapCancel]。

传递给此回调的 [SerialTapUpDetails.count] 指定了该系列的点击次数，且与传递给 [onSerialTapDown] 回调的 [SerialTapDownDetails.count] 一致。
