---
title: LiveText
slug: LiveText-class
---

用于与系统 Live Text 交互的实用方法。

例如，iOS 的 Live Text 输入功能会将键盘转变为摄像头视图，以便将通过 OCR 获取的文本直接插入当前活动的输入框。

另请参阅：

- <https://developer.apple.com/documentation/uikit/uiresponder/3778577-capturetextfromcamera>
- <https://support.apple.com/guide/iphone/use-live-text-iphcf0b71b0e/ios>

## 静态方法

### isLiveTextInputAvailable

```dart
Future<bool> isLiveTextInputAvailable()
```

如果当前设备支持 Live Text 输入功能，则返回 true。

### startLiveTextInput

```dart
Future<void> startLiveTextInput()
```

开始 Live Text 输入。

如果当前有任何 [TextInputConnection] 处于活动状态，调用此方法会通知文本框开始 Live Text 输入。如果当前设备不支持 Live Text 输入，则不会发生任何操作。
