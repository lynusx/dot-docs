---
title: SensitiveContentHost
slug: SensitiveContentHost-class
---

Host of the current content sensitivity for the widget tree that contains some number [SensitiveContent] widgets.

This is not ready for production.

## 静态属性

### instance
[SensitiveContentHost] instance for the widget tree.

## 静态方法

### register

```dart
Future<void> register(ContentSensitivity desiredSensitivity)
```

Registers a [SensitiveContent] widget that will help determine the [ContentSensitivity] for the widget tree.

### unregister

```dart
Future<void> unregister(ContentSensitivity widgetSensitivity)
```

Unregisters a [SensitiveContent] widget from the [_ContentSensitivitySetting] tracking the content sensitivity of the widget tree.

## 实例属性

### calculatedContentSensitivity
no setter
Returns the current content sensitivity as tracked by [_contentSensitivitySetting].

