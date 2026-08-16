---
title: BaseTapGestureRecognizer
slug: BaseTapGestureRecognizer-class
---

识别点击手势的手势识别器的基类。

手势识别器会参与手势竞技场，以便区分各个潜在的手势。此过程由 [GestureArenaManager] 管理。

点击（tap）被定义为一段事件序列：以按下开始，随后可能有若干次移动，最后以抬起结束。所有移动事件都必须包含与按下事件相同的 `buttons`，且不能离初始位置太远。只要出现任何违反上述条件的情况、出现取消事件，或有其他识别器赢得竞技场，该手势就会被拒绝。只有当它成为竞技场中最后剩下的成员时，才会被接受。

[BaseTapGestureRecognizer] 会将该指针事件序列中涉及的所有指针都视为属于同一个手势。因此，在一次点击序列过程中出现的额外指针交互不会被识别为额外的点击。例如，按下 1、按下 2、抬起 1、抬起 2 这一序列只会在抬起 1 时产生一次点击。

[BaseTapGestureRecognizer] 不能直接使用，因为它没有定义要接受哪些按钮，也没有定义点击发生时该做什么。如果你想构建一个自定义的点击识别器，可以通过重写 [isPointerAllowed] 及各处理方法来扩展此类。

另请参阅：

- [TapGestureRecognizer]，一个开箱即用的点击识别器，可识别主按钮和次按钮的点击。
- [ModalBarrier]，一个使用自定义点击识别器的组件，接受任意按钮。

## 构造函数

### new

```dart
BaseTapGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
  double? preAcceptSlopTolerance,
  double? postAcceptSlopTolerance,
})
```

创建一个点击手势识别器。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例方法

### handleTapCancel

```dart
void handleTapCancel({
  required PointerDownEvent down,
  PointerCancelEvent? cancel,
  required String reason,
})
```

先前触发了 [handleTapDown] 的指针，最终不会导致一次点击。

如果之前已触发过 [handleTapDown]，则该手势一旦在竞技场中失利，就会触发此方法。

参数 `down` 是启动该点击序列的主指针的按下事件；`cancel` 是取消事件，可能为 null；如果 `cancel` 为 null，则 `reason` 是对原因的简短描述，如果是其他手势赢得了竞技场，可能为 "forced"，否则为 "spontaneous"。

如果该识别器赢得了竞技场，则会改为调用 [handleTapUp]。

### handleTapDown

```dart
void handleTapDown({required PointerDownEvent down})
```

某个指针已接触屏幕，这可能是一次点击的开始。

此方法会在按下事件之后触发，触发时机为短暂超时（[deadline]）结束、或该手势已赢得竞技场，以两者中先发生的为准。

参数 `down` 是启动该点击序列的主指针的按下事件。

如果该识别器未能赢得竞技场，接下来会调用 [handleTapCancel]；否则接下来会调用 [handleTapUp]。

### handleTapMove

```dart
void handleTapMove({required PointerMoveEvent move})
```

触发了点击的指针发生了移动。

如果该识别器已识别出点击手势，则会在移动事件发生时触发此方法。

参数 `move` 是启动该点击序列的主指针的移动事件。

### handleTapUp

```dart
void handleTapUp({
  required PointerDownEvent down,
  required PointerUpEvent up,
})
```

某个指针已停止接触屏幕，并被识别为一次点击。

如果该识别器凭此抬起事件赢得竞技场，或此前已经赢得竞技场，则会在抬起事件发生时触发此方法。

参数 `down` 是启动该点击序列的主指针的按下事件，`up` 是结束该点击序列的抬起事件。

如果该识别器未能赢得竞技场，则会改为调用 [handleTapCancel]。
