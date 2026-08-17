---
title: PlatformException
slug: PlatformException-class
---

当平台交互在平台插件中失败时抛出。

另请参阅：

- [MethodCodec]，如果收到的结果信封（envelope）表示一个错误，它会抛出 [PlatformException]。
- [MethodChannel.invokeMethod]，如果调用平台插件方法产生了错误信封，它会以 [PlatformException] 完成返回的 future。
- [EventChannel.receiveBroadcastStream]，每当从平台插件收到的事件被包装在错误信封中时，它都会以 [PlatformException] 的形式发出错误事件。

## 构造函数

### new

```dart
PlatformException({
  required String code,
  String? message,
  dynamic details,
  String? stacktrace,
})
```

创建一个 [PlatformException]，包含指定的错误码 [code] 和可选的错误消息 [message]，以及可选的错误详情 [details]（该详情必须是本次交互所用 [MethodCodec] 的有效值）。

## 实例属性

### code

错误码。

### details

错误详情，可能为 null。

此属性为 `dynamic` 类型，这意味着访问该属性时会跳过类型检查。为了将运行时类型错误的风险降到最低，访问该值时应将其转换为 `Object?`。

### message

一条人类可读的错误消息，可能为 null。

### stacktrace

该错误的原生堆栈跟踪，可能为 null。

此字段包含的是原生平台的堆栈跟踪，而不是 Dart 的堆栈跟踪。

Dart 异常的堆栈跟踪可以通过 try-catch 代码块获取，例如：

```dart
try {
  // ...
} catch (e, stacktrace) {
  print(stacktrace);
}
```

在 Android 上，当方法调用处理程序中抛出 `RuntimeException` 或其子类时，会填充此字段，如以下示例所示：

```kotlin
import androidx.annotation.NonNull
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel

class MainActivity: FlutterActivity() {
  private val CHANNEL = "channel_name"

  override fun configureFlutterEngine(@NonNull flutterEngine: FlutterEngine) {
    super.configureFlutterEngine(flutterEngine)
    MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL).setMethodCallHandler {
      call, result -> throw RuntimeException("Oh no")
    }
  }
}
```

如果方法通道的结果不可序列化，Android 上也会填充此字段。如果结果不可序列化，序列化过程中会抛出异常，如以下示例所示：

```kotlin
import androidx.annotation.NonNull
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel

class MainActivity: FlutterActivity() {
  private val CHANNEL = "channel_name"

  override fun configureFlutterEngine(@NonNull flutterEngine: FlutterEngine) {
    super.configureFlutterEngine(flutterEngine)
    MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL).setMethodCallHandler {
      call, result -> result.success(Object())
    }
  }
}
```

在上述情况下，[stacktrace] 的内容将是对该异常调用 `toString()` 后未经处理的输出。

macOS、iOS、Linux 和 Windows 不支持查询原生堆栈跟踪。

在自定义 Flutter 嵌入器（embedder）上，如果平台不支持查询调用栈，则此值将为 null。
