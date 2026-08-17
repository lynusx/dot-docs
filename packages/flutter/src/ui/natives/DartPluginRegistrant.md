---
title: DartPluginRegistrant
slug: DartPluginRegistrant-class
---

用于 Dart 插件注册器（Dart Plugin Registrant）的辅助函数。

## 静态方法

### ensureInitialized

```dart
void ensureInitialized()
```

确保此 isolate 已调用过 Dart 插件注册器。在同一个 isolate 上多次执行此方法是安全的，但不应在根（Root）isolate 上调用。
