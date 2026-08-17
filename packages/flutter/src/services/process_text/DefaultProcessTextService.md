---
title: DefaultProcessTextService
slug: DefaultProcessTextService-class
---

文本处理功能默认使用的服务。

任何组件都可以使用此服务获取文本处理操作列表，并发送请求以激活这些文本操作。

目前仅在 Android 上受支持，且要求在 Android manifest 文件中添加以下 `<queries>` 元素：

<manifest ...> <application ...> ... </application> <!-- Required to query activities that can process text, see: https://developer.android.com/training/package-visibility and https://developer.android.com/reference/android/content/Intent#ACTION_PROCESS_TEXT.

In particular, this is used by the Flutter engine in io.flutter.plugin.text.ProcessTextPlugin. --> <queries> <intent> <action android:name="android.intent.action.PROCESS_TEXT"/> <data android:mimeType="text/plain"/> </intent> </queries> </manifest>

`<queries>` 元素是运行 `flutter create` 命令时生成的 Android manifest 文件的一部分。

如果找不到 `<queries>` 元素，`queryTextActions()` 将返回一个空的 `ProcessTextAction` 列表。

另请参阅：

- [ProcessTextService]，此类实现的服务接口。

## 构造函数

### new

```dart
DefaultProcessTextService()
```

创建默认服务，通过文本处理 [MethodChannel] 上的通信与平台的文本处理功能交互。

## 实例方法

### processTextAction

```dart
Future<String?> processTextAction(
  String id,
  String text,
  bool readOnly,
)
```

重写
在 Android 上，目标 Activity 可能会用到 readOnly 参数，详见：https://developer.android.com/reference/android/content/Intent#EXTRA_PROCESS_TEXT_READONLY。

### setChannel

```dart
void setChannel(MethodChannel newChannel)
```

设置用于与引擎文本处理功能通信的 [MethodChannel]。

这仅用于 Flutter SDK 内部的测试。

