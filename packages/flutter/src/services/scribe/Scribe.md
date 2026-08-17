---
title: Scribe
slug: Scribe-class
---

Android 触控笔手写文本输入的接口。

支持使用触控笔直接在文本输入框上方书写手写内容。

另请参阅：

- [EditableText.stylusHandwritingEnabled]，控制 Flutter 内置文本框是否支持手写输入。
- [SystemChannels.scribe]，此类所使用的 [MethodChannel]，其中列出了此类所处理的方法。
- <https://developer.android.com/develop/ui/views/touch-and-input/stylus-input/stylus-input-in-text-fields>，解释 Scribe 功能的 Android 官方文档。

## 静态方法

### isFeatureAvailable

```dart
Future<bool> isFeatureAvailable()
```

一个便捷方法，用于检查设备当前是否支持 Scribe 触控笔手写输入。

每次调用 [startStylusHandwriting] 之前都应调用此方法，以确保该功能可用。

{@tool snippet}
下面的示例展示了如何使用 [isFeatureAvailable] 来确认可以调用 [startStylusHandwriting]。

```dart
if (!await Scribe.isFeatureAvailable()) {
  // The device doesn't support stylus input right now, or maybe at all.
  return;
}

// Scribe is supported, so start it.
Scribe.startStylusHandwriting();
```

{@end-tool}

另请参阅：

- [isStylusHandwritingAvailable]，与此方法类似，但在不受支持的 API 级别上调用时会抛出错误。它直接对应底层的 Android API <https://developer.android.com/reference/android/view/inputmethod/InputMethodManager#isStylusHandwritingAvailable()>。
- [EditableText.stylusHandwritingEnabled]，控制 Flutter 内置文本框是否支持手写输入。

### isStylusHandwritingAvailable

```dart
Future<bool> isStylusHandwritingAvailable()
```

如果 InputMethodManager 支持 Scribe 触控笔手写输入，则返回 true，否则返回 false。

每次调用 [startStylusHandwriting] 之前都应调用此方法，以确保该功能可用。

支持 Android API 34 及以上版本。如果在不受支持的 API 级别上调用，将抛出 [PlatformException]。若要避免处理错误，可改用便捷方法 [isFeatureAvailable]。

{@tool snippet}
下面的示例展示了如何使用 [isStylusHandwritingAvailable] 来确认可以调用 [startStylusHandwriting]。

```dart
try {
  if (!await Scribe.isStylusHandwritingAvailable()) {
    // If isStylusHandwritingAvailable returns false then the device's API level
    // supports Scribe, but for some other reason it's not able to accept stylus
    // input right now.
    return;
  }
} on PlatformException catch (exception) {
  if (exception.message == 'Requires API level 34 or higher.') {
    // The device's API level is too low to support Scribe.
    return;
  }
  // Any other exception is unexpected and should not be caught here.
  rethrow;
}

// Scribe is supported, so start it.
Scribe.startStylusHandwriting();
```

{@end-tool}

另请参阅：

- <https://developer.android.com/reference/android/view/inputmethod/InputMethodManager#isStylusHandwritingAvailable()>，此方法试图对应的 Android 底层 API。

### startStylusHandwriting

```dart
Future<void> startStylusHandwriting()
```

通知 Android 开始接收触控笔手写输入。

通常在检测到活动文本框上来自 [PointerDeviceKind.stylus] 的 [PointerDownEvent]、表示触控笔手写输入开始时调用此方法。如果没有活动的 [TextInputConnection]，此调用将被忽略。

每次调用此方法之前都应调用 [isFeatureAvailable]，以确保触控笔手写输入受支持且可用。

支持 Android API 33 及以上版本。

另请参阅：

- <https://developer.android.com/reference/android/view/inputmethod/InputMethodManager#startStylusHandwriting(android.view.View)>，此方法试图对应的 Android 底层 API。
- [EditableText.stylusHandwritingEnabled]，控制 Flutter 内置文本框是否支持手写输入。
