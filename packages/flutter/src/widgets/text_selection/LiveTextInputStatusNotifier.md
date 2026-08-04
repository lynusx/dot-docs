---
title: LiveTextInputStatusNotifier
slug: LiveTextInputStatusNotifier-class
---

A [ValueNotifier] whose [value] indicates whether the current device supports the Live Text (OCR) function.

See also:
- [LiveText], where the availability of Live Text input can be obtained.
- [LiveTextInputStatus], an enumeration that indicates whether the current device is available for Live Text input.

Call [update] to asynchronously update [value] if needed.

## 构造函数

### new

```dart
LiveTextInputStatusNotifier({
  LiveTextInputStatus value = LiveTextInputStatus.unknown,
})
```

Create a new LiveTextStatusNotifier.

## 实例方法

### update

```dart
Future<void> update()
```

Check the [LiveTextInputStatus] and update [value] if needed.

