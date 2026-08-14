---
title: FlutterErrorDetails
slug: FlutterErrorDetails-class
---

用于向 [FlutterExceptionHandler] 回调提供信息的类。

{@tool snippet}
这是调用 [FlutterError.reportError] 时使用 [FlutterErrorDetails] 的示例。

```dart
void main() {
  try {
    // Try to do something!
  } catch (error) {
    // Catch & report error.
    FlutterError.reportError(FlutterErrorDetails(
      exception: error,
      library: 'Flutter test framework',
      context: ErrorSummary('while running async test code'),
    ));
  }
}
```

{@end-tool}

另请参阅：

- [FlutterError.onError]，每当 Flutter 框架捕获到一个错误时会被调用。

## 构造函数

### new

```dart
const FlutterErrorDetails({
  required Object exception,
  StackTrace? stack,
  String? library = 'Flutter framework',
  DiagnosticsNode? context,
  IterableFilter<String>? stackFilter,
  InformationCollector? informationCollector,
  bool silent = false,
})
```

创建一个 [FlutterErrorDetails] 对象，用给定的参数设置该对象的属性。

框架在捕获到一个随后会通过 [FlutterError.onError] 上报的异常时会调用此构造函数。

## 静态属性

### propertiesTransformers

用于将 [DiagnosticPropertiesBuilder] 中的 [DiagnosticsNode] 转换为更具描述性形式的转换器。

有些层会向 [FlutterErrorDetails] 附加某些 [DiagnosticsNode]，这些节点需要借助其他层的知识才能被解析。要正确解读这些 [DiagnosticsNode]，应在掌握相关知识的层中注册转换器。

另请参阅：

- [WidgetsBinding.initInstances]，注册了自己的转换器。

## 实例属性

### context

一个 [DiagnosticsNode]，以人类可读的方式描述错误是在何处被捕获的（而不是在何处被抛出的）。

该节点（例如一个 [ErrorDescription]）的表述形式应当能够自然地接在 "thrown" 一词后面构成通顺的英文，例如 "thrown while obtaining the image from the network"（对应的 context 为 "while obtaining the image from the network"）。

{@tool snippet}
这是调用 [FlutterError.reportError] 时将 [ErrorDescription] 用作 [FlutterErrorDetails.context] 的示例。

```dart
void maybeDoSomething() {
  try {
    // Try to do something!
  } catch (error) {
    // Catch & report error.
    FlutterError.reportError(FlutterErrorDetails(
      exception: error,
      library: 'Flutter test framework',
      context: ErrorDescription('while dispatching notifications for $runtimeType'),
    ));
  }
}
```

{@end-tool}

另请参阅：

- [ErrorDescription]，提供对问题及其原因的解释，包括任何有助于追查问题的信息、背景信息等。
- [ErrorSummary]，提供对已检测到问题的简短（一行）描述。
- [ErrorHint]，提供可能适用的具体、非显而易见的建议。
- [FlutterError]，最常使用 [FlutterErrorDetails] 的地方。

### exception

该异常。

通常这会是一个 [AssertionError]，也可能具体是一个 [FlutterError]。但它实际上可以是任意值。

### informationCollector

一个回调函数，用于提供有助于调试问题的信息。

信息收集器（information collector）回调可能开销较大，因此生成的信息应由调用方缓存，而不是让该回调被多次调用。

该回调预期返回一个 [DiagnosticsNode] 对象的可迭代集合，通常使用 `sync*` 和 `yield` 实现。

{@tool snippet}
在此示例中，信息收集器返回两条信息：一条是关于该错误如何发生的、普遍适用的陈述；另一条则给出了一个具体信息（方法的某个参数），它在某些场景下可能有用，但在大多数情况下可能并不相关。

```dart
void climbElevator(int pid) {
  try {
    // ...
  } catch (error, stack) {
    FlutterError.reportError(FlutterErrorDetails(
      exception: error,
      stack: stack,
      informationCollector: () => <DiagnosticsNode>[
        ErrorDescription('This happened while climbing the space elevator.'),
        ErrorHint('The process ID is: $pid'),
      ],
    ));
  }
}
```

{@end-tool}

以下几个类可能会特别有用：

- [ErrorDescription]，用于对所描述场景普遍适用的信息。
- [ErrorHint]，用于不一定总是适用、但在特定情况下会有帮助的具体信息。
- [DiagnosticsStackTrace]，用于报告堆栈跟踪。
- [ErrorSpacer]，用于在其他条目之间添加空行。

对于实现了 [Diagnosticable] 的对象，可以考虑通过 yield 该对象 [Diagnosticable.toDiagnosticsNode] 方法的输出来提供额外信息。

### library

一个人类可读的简短名称，描述捕获该错误消息的库。

默认错误处理程序会在输出到控制台的头部信息中使用它。

### silent

在发布模式（release mode）下，此错误是否应被默认的错误上报行为忽略。

如果为 false（默认值），则默认错误处理程序总会将此错误输出到控制台。

如果为 true，则默认错误处理程序只会在调试模式下将此错误输出到控制台；在发布模式下，该错误会被忽略。

某些捕获可能由环境条件（而非逻辑错误）触发的错误的异常处理程序会使用此项。例如，HTTP 库会设置此标志，以避免在终端用户设备上把每一个 404 错误都上报到控制台，同时仍允许自定义错误处理程序在发布构建中也能看到这些错误。

### stack

[exception] 被抛出位置（而非被捕获位置）的堆栈跟踪。

StackTrace 对象除了其 [toString] 函数外都是不透明的。

如果此字段不为 null，那么在有 [stackFilter] 回调的情况下，会用对该对象调用 [toString] 并按换行符拆分后的结果来调用该回调。如果没有 [stackFilter] 回调，则改用 [FlutterError.defaultStackFilter]。该函数期望堆栈采用 [StackTrace.toString] 所使用的格式。

### stackFilter

一个用于过滤 [stack] 跟踪的回调。

接收一个字符串的可迭代集合，代表按 [StackTrace.toString()] 提供方式编码的各帧。应返回一个可迭代的输出行集合，用于该堆栈的输出。

如果未提供此项，则 [FlutterError.dumpErrorToConsole] 会改用 [FlutterError.defaultStackFilter]。

如果希望获得 [FlutterError.defaultStackFilter] 的行为，该回调应手动调用该函数。该函数期望传入的列表采用 [StackTrace.toString()] 格式，但其输出并不总是遵循这一格式。

如果 [stack] 为 null，则不会调用此回调。

### summary

no setter
返回对已检测到问题的简短（一行）描述。

如果该异常包含一个 [ErrorSummary]，则使用该摘要；否则会根据该异常的字符串表示推断出摘要。

在发布模式下，此项总是返回一个 [DiagnosticsNode.message]，其中包含该异常的格式化版本。

## 实例方法

### copyWith

```dart
FlutterErrorDetails copyWith({
  DiagnosticsNode? context,
  Object? exception,
  InformationCollector? informationCollector,
  String? library,
  bool? silent,
  StackTrace? stack,
  IterableFilter<String>? stackFilter,
})
```

创建此错误详情的一个副本，并将给定字段替换为新值。

### exceptionAsString

```dart
String exceptionAsString()
```

将 [exception] 转换为字符串。

此方法会应用一些额外的逻辑，以便让 [AssertionError] 异常显示得更美观、处理字符串化后为空字符串的异常、处理不继承自 [Exception] 或 [Error] 的对象，等等。
