---
title: AnnounceSemanticsEvent
slug: AnnounceSemanticsEvent-class
---

An event for a semantic announcement.

This should be used for announcement that are not seamlessly announced by the system as a result of a UI state change.

For example a camera application can use this method to make accessibility announcements regarding objects in the viewfinder.

When possible, prefer using mechanisms like [Semantics] to implicitly trigger announcements over using this event.

### Android
Android has [deprecated announcement events][1] due to its disruptive behavior with TalkBack forcing it to clear its speech queue and speak the provided text. Instead, use mechanisms like [Semantics] to implicitly trigger announcements.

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

Constructs an event that triggers an announcement by the platform for the provided view.

## 实例属性

### assertiveness
Determines whether the announcement should interrupt any existing announcement, or queue after it.

On the web this option uses the aria-live level to set the assertiveness of the announcement. On iOS, Android, Windows, Linux, macOS, and Fuchsia this option currently has no effect.

### message
The message to announce.

### textDirection
Text direction for [message].

### viewId
The view that this announcement is on.

