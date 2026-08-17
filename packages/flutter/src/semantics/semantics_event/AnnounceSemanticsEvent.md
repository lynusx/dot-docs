---
title: AnnounceSemanticsEvent
slug: AnnounceSemanticsEvent-class
---

语义播报事件。

此事件应用于那些不会因 UI 状态变化而被系统无缝播报的通知。

例如，相机应用可以使用此方法，就取景器中的对象发出无障碍播报。

如有可能，应优先使用 [Semantics] 等机制隐式触发播报，而不是使用此事件。

### Android

Android 已经[弃用播报事件][1]，因为它会强制 TalkBack 清空其语音队列并朗读提供的文本，这种行为具有干扰性。请改用 [Semantics] 等机制来隐式触发播报。

[1]: https://developer.android.com/reference/android/view/View#announceForAccessibility(java.lang.CharSequence)

## 构造函数

### new

```dart
const AnnounceSemanticsEvent(
  String message,
  TextDirection textDirection,
  int viewId, {
  Assertiveness assertiveness = Assertiveness.polite,
})
```

构造一个由平台针对给定视图触发播报的事件。

## 实例属性

### assertiveness

决定该播报是应中断现有的播报，还是排在其后。

在 Web 上，此选项使用 aria-live 级别来设置播报的强断言程度；在 iOS、Android、Windows、Linux、macOS 和 Fuchsia 上，此选项目前没有效果。

### message

要播报的消息。

### textDirection

[message] 的文本方向。

### viewId

此播报所针对的视图。
