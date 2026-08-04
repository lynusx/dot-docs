---
title: DefaultProcessTextService
slug: DefaultProcessTextService-class
---

The service used by default for the text processing feature.

Any widget may use this service to get a list of text processing actions and send requests to activate these text actions.

This is currently only supported on Android and it requires adding the following '<queries>' element to the Android manifest file:

<manifest ...> <application ...> ... </application> <!-- Required to query activities that can process text, see: https://developer.android.com/training/package-visibility and https://developer.android.com/reference/android/content/Intent#ACTION_PROCESS_TEXT.

In particular, this is used by the Flutter engine in io.flutter.plugin.text.ProcessTextPlugin. --> <queries> <intent> <action android:name="android.intent.action.PROCESS_TEXT"/> <data android:mimeType="text/plain"/> </intent> </queries> </manifest>

The '<queries>' element is part of the Android manifest file generated when running the 'flutter create' command.

If the '<queries>' element is not found, `queryTextActions()` will return an empty list of `ProcessTextAction`.

See also:

- [ProcessTextService], the service that this implements.

## 构造函数

### new

```dart
DefaultProcessTextService()
```

Creates the default service to interact with the platform text processing feature via communication over the text processing [MethodChannel].

## 实例方法

### processTextAction

```dart
Future<String?> processTextAction(
  String id,
  String text,
  bool readOnly,
)
```

override
On Android, the readOnly parameter might be used by the targeted activity, see: https://developer.android.com/reference/android/content/Intent#EXTRA_PROCESS_TEXT_READONLY.

### setChannel

```dart
void setChannel(MethodChannel newChannel)
```

Set the [MethodChannel] used to communicate with the engine text processing feature.

This is only meant for testing within the Flutter SDK.

