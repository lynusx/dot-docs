---
title: LiveTextInputStatusNotifier
slug: LiveTextInputStatusNotifier-class
---

一个 [ValueNotifier]，其 [value] 表示当前设备是否支持 Live Text（OCR）功能。

另请参阅：

- [LiveText]，可从中获取 Live Text 输入的可用性。
- [LiveTextInputStatus]，表示当前设备是否可用于 Live Text 输入的枚举。

需要时可调用 [update] 异步更新 [value]。

## 构造函数

### new

```dart
LiveTextInputStatusNotifier({
  LiveTextInputStatus value = LiveTextInputStatus.unknown,
})
```

创建一个新的 LiveTextStatusNotifier。

## 实例方法

### update

```dart
Future<void> update()
```

检查 [LiveTextInputStatus] 并在需要时更新 [value]。
