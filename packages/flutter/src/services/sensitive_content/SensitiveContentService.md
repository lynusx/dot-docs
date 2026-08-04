---
title: SensitiveContentService
slug: SensitiveContentService-class
---

Service for setting the content sensitivity of the native app window (Android `View`) that contains the app's widget tree.

This service is only currently supported on Android API 35+.

## 构造函数

### new

```dart
SensitiveContentService()
```

Creates service to set content sensitivity of an app window (Android `View`) via communication over the sensitive content [MethodChannel].

## 实例属性

### sensitiveContentChannel
The channel used to communicate with the shell side to get and set the content sensitivity of an app window (Android `View`).

## 实例方法

### getContentSensitivity

```dart
Future<ContentSensitivity> getContentSensitivity()
```

Gets content sensitivity level of the app window (Android `View`) that contains the app's widget tree.

### isSupported

```dart
Future<bool> isSupported()
```

Returns whether or not setting content sensitivity levels is supported by the device.

This method must be called before attempting to call [getContentSensitivity] or [setContentSensitivity].

This feature is only supported on Android 35+ currently. Its return value will not change and thus, is safe to cache.

### setContentSensitivity

```dart
Future<void> setContentSensitivity(
  ContentSensitivity contentSensitivity,
)
```

Sets content sensitivity level of the app window (Android `View`) that contains the app's widget tree to the level specified by [contentSensitivity] via a call to the native embedder.

