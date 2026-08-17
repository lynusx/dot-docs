---
title: SemanticsService
slug: SemanticsService-class
---

提供对平台无障碍服务的访问。

由此服务发送的事件由 Flutter 引擎中平台特定的无障碍桥接层处理。

如有可能，应优先使用 [Semantics] 等机制隐式触发播报，而不是使用此事件。

## 静态方法

### announce

```dart
Future<void> announce(
  String message,
  TextDirection textDirection, {
  Assertiveness assertiveness = Assertiveness.polite,
})
```

发送一次语义播报。

此方法已弃用，请改用 [sendAnnouncement]。

{@template flutter.semantics.service.announce}
此事件应用于那些不会因 UI 状态变化而被系统无缝播报的通知。

例如，相机应用可以使用此方法，就取景器中的对象发出无障碍播报。

播报的强断言级别由 [assertiveness] 决定。目前，此设置仅在 Web 引擎上受支持，对其他平台没有效果。默认模式为 [Assertiveness.polite]。

并非所有平台都支持播报功能。调用此方法前，请使用 [MediaQuery.supportsAnnounceOf] 检查是否受支持。

### Android

Android 已经[弃用播报事件][1]，因为它会强制 TalkBack 清空其语音队列并朗读提供的文本，这种行为具有干扰性。请改用 [Semantics] 等机制来隐式触发播报。

[1]: https://developer.android.com/reference/android/view/View#announceForAccessibility(java.lang.CharSequence)

{@endtemplate}

### sendAnnouncement

```dart
Future<void> sendAnnouncement(
  FlutterView view,
  String message,
  TextDirection textDirection, {
  Assertiveness assertiveness = Assertiveness.polite,
})
```

为特定视图发送一次语义播报。

可以使用 [View.of] 获取当前的 [FlutterView]。

{@macro flutter.semantics.service.announce}

### tooltip

```dart
Future<void> tooltip(String message)
```

发送一次工具提示的语义播报。

目前仅在 Android 上生效。[message] 的内容会由 TalkBack 朗读。
