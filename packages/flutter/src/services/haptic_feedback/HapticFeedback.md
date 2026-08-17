---
title: HapticFeedback
slug: HapticFeedback-class
---

允许访问设备上的触感反馈接口。

此 API 有意设计得十分简洁，因为它调用的是平台默认行为，不适合用于对系统触感反馈模块进行精细控制。

另请参阅：

- [Human Interface Haptics Guidelines](https://developer.apple.com/design/human-interface-guidelines/playing-haptics)

## 静态方法

### errorNotification

```dart
Future<void> errorNotification()
```

提供一次触感反馈，表示某个任务或操作已失败。

在 iOS 上，使用带有 `UINotificationFeedbackTypeError` 的 `UINotificationFeedbackGenerator`。

在 Android 上，在 API 30 及以上级别使用 `HapticFeedbackConstants.REJECT`。在 30 以下的 Android API 级别调用此方法没有效果。

{@macro flutter.services.HapticFeedback.notification}

### heavyImpact

```dart
Future<void> heavyImpact()
```

提供一次对应重物碰撞冲击的触感反馈。

在 iOS 10 及以上版本，使用带有 `UIImpactFeedbackStyleHeavy` 的 `UIImpactFeedbackGenerator`。在 10 以下的 iOS 版本调用此方法没有效果。

在 Android 上，在 API 23 及以上级别使用 `HapticFeedbackConstants.CONTEXT_CLICK`。在 23 以下的 Android API 级别调用此方法没有效果。

{@macro flutter.services.HapticFeedback.impact}

### lightImpact

```dart
Future<void> lightImpact()
```

提供一次对应轻物碰撞冲击的触感反馈。

在 iOS 10 及以上版本，使用带有 `UIImpactFeedbackStyleLight` 的 `UIImpactFeedbackGenerator`。在 10 以下的 iOS 版本调用此方法没有效果。

在 Android 上，使用 `HapticFeedbackConstants.VIRTUAL_KEY`。

{@template flutter.services.HapticFeedback.impact}
另请参阅：

- [Human Interface Selection Playing Impact Haptic](https://developer.apple.com/design/human-interface-guidelines/playing-haptics#Impact)
  {@endtemplate}

### mediumImpact

```dart
Future<void> mediumImpact()
```

提供一次对应中等物体碰撞冲击的触感反馈。

在 iOS 10 及以上版本，使用带有 `UIImpactFeedbackStyleMedium` 的 `UIImpactFeedbackGenerator`。在 10 以下的 iOS 版本调用此方法没有效果。

在 Android 上，使用 `HapticFeedbackConstants.KEYBOARD_TAP`。

{@macro flutter.services.HapticFeedback.impact}

### selectionClick

```dart
Future<void> selectionClick()
```

提供一次触感反馈，表示选择正在通过离散值发生变化。

在 iOS 10 及以上版本，使用 `UISelectionFeedbackGenerator`。在 10 以下的 iOS 版本调用此方法没有效果。

在 Android 上，使用 `HapticFeedbackConstants.CLOCK_TICK`。

另请参阅：

- [Human Interface Selection Playing Selection Haptics](https://developer.apple.com/design/human-interface-guidelines/playing-haptics#Selection)

### successNotification

```dart
Future<void> successNotification()
```

提供一次触感反馈，表示某个任务或操作已成功完成。

在 iOS 上，使用带有 `UINotificationFeedbackTypeSuccess` 的 `UINotificationFeedbackGenerator`。

在 Android 上，在 API 30 及以上级别使用 `HapticFeedbackConstants.CONFIRM`。在 30 以下的 Android API 级别调用此方法没有效果。

{@template flutter.services.HapticFeedback.notification}
另请参阅：

- [Human Interface Guidelines Playing Haptics](https://developer.apple.com/design/human-interface-guidelines/playing-haptics#Notification)
  {@endtemplate}

### vibrate

```dart
Future<void> vibrate()
```

为用户提供一次短时间的振动触感反馈。

在支持触感反馈的 iOS 设备上，使用默认的系统振动值（`kSystemSoundID_Vibrate`）。

在 Android 上，使用平台触感反馈 API 模拟长按响应（`HapticFeedbackConstants.LONG_PRESS`）。

### warningNotification

```dart
Future<void> warningNotification()
```

提供一次触感反馈，表示某个任务或操作产生了警告。

在 iOS 上，使用带有 `UINotificationFeedbackTypeWarning` 的 `UINotificationFeedbackGenerator`。

在 Android 上，在 API 30 及以上级别使用 `HapticFeedbackConstants.KEYBOARD_TAP`。在 30 以下的 Android API 级别调用此方法没有效果。

{@macro flutter.services.HapticFeedback.notification}
</content>
