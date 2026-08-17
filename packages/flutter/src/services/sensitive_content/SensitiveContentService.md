---
title: SensitiveContentService
slug: SensitiveContentService-class
---

用于设置承载应用组件树的原生应用窗口（Android `View`）内容敏感度的服务。

此服务目前仅在 Android API 35 及以上版本上受支持。

## 构造函数

### new

```dart
SensitiveContentService()
```

创建一个服务，通过 sensitive content [MethodChannel] 进行通信，设置应用窗口（Android `View`）的内容敏感度。

## 实例属性

### sensitiveContentChannel

用于与 shell 端通信、获取和设置应用窗口（Android `View`）内容敏感度的通道。

## 实例方法

### getContentSensitivity

```dart
Future<ContentSensitivity> getContentSensitivity()
```

获取承载应用组件树的应用窗口（Android `View`）的内容敏感度级别。

### isSupported

```dart
Future<bool> isSupported()
```

返回设备是否支持设置内容敏感度级别。

在尝试调用 [getContentSensitivity] 或 [setContentSensitivity] 之前，必须先调用此方法。

此功能目前仅在 Android 35 及以上版本上受支持。其返回值不会发生变化，因此可以安全地缓存。

### setContentSensitivity

```dart
Future<void> setContentSensitivity(
  ContentSensitivity contentSensitivity,
)
```

通过调用原生嵌入层，将承载应用组件树的应用窗口（Android `View`）的内容敏感度级别设置为 [contentSensitivity] 指定的级别。
