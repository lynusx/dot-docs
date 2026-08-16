---
title: SensitiveContentHost
slug: SensitiveContentHost-class
---

承载包含若干个 [SensitiveContent] 组件的组件树当前内容敏感度的宿主。

该功能尚未准备好用于生产环境。

## 静态属性

### instance

该组件树对应的 [SensitiveContentHost] 实例。

## 静态方法

### register

```dart
Future<void> register(ContentSensitivity desiredSensitivity)
```

注册一个 [SensitiveContent] 组件，用于帮助确定该组件树的 [ContentSensitivity]。

### unregister

```dart
Future<void> unregister(ContentSensitivity widgetSensitivity)
```

从追踪组件树内容敏感度的 [_ContentSensitivitySetting] 中注销一个 [SensitiveContent] 组件。

## 实例属性

### calculatedContentSensitivity

无 setter
返回由 [_contentSensitivitySetting] 追踪的当前内容敏感度。
