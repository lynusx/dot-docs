---
title: MultiTapGestureRecognizer
slug: MultiTapGestureRecognizer-class
---

以每个指针为单位识别点击手势。

[MultiTapGestureRecognizer] 会独立于其他指针，单独考察每个可能构成点击的指针事件序列。例如，down-1、down-2、up-1、up-2 会产生两次点击，分别在 up-1 和 up-2 处。

另请参阅：

- [TapGestureRecognizer]

## 构造函数

### new

```dart
MultiTapGestureRecognizer({
  Duration longTapDelay = Duration.zero,
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

创建一个多点点击手势识别器。

[longTapDelay] 默认值为 [Duration.zero]，这意味着 [onLongTapDown] 会在 [onTapDown] 之后立即被调用。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### longTapDelay

[onTapDown] 与 [onLongTapDown] 之间的时间间隔。

### onLongTapDown

经过 [longTapDelay] 后，可能引发点击的指针仍在屏幕上某个位置保持接触。

### onTap

发生了一次点击。

### onTapCancel

此前触发过 [onTapDown] 的指针最终不会导致点击。

### onTapDown

可能引发点击的指针接触了屏幕上的某个位置。

### onTapUp

将触发点击的指针在屏幕上某个位置停止了接触。
