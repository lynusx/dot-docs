---
title: ErrorWidget
slug: ErrorWidget-class
---

用于渲染异常消息的组件。

当 build 方法失败时会使用这个组件，以帮助确定问题所在。异常同时也会被记录到控制台，可以用 `flutter logs` 查看。控制台还会包含额外信息，例如该异常的堆栈跟踪。

这个组件是可以被覆盖的。

{@tool dartpad}
这个示例展示了如何在 release 模式下覆盖标准的错误组件构建器，同时在 debug 模式下仍使用标准的构建器。

点击“Error Prone”按钮即可触发该错误。

** See code in examples/api/lib/widgets/framework/error_widget.0.dart **
{@end-tool}

另请参阅：

- [FlutterError.onError]：如果比起显示错误消息更希望直接退出应用，可以将其设置为执行退出操作的方法。
- <https://docs.flutter.dev/testing/errors>：关于 Flutter 中错误处理的更多信息。

## 构造函数

### new

```dart
ErrorWidget(Object exception)
```

创建一个显示给定异常的组件。

显示的消息将是给定异常的字符串化结果，除非计算该值本身也抛出了异常，在这种情况下消息将是字符串 "Error"。

如果从 IDE 或 devtools 检查该对象，且原始异常是一个 [FlutterError] 对象，则检查输出中会显示原始异常本身。

### withDetails

```dart
ErrorWidget.withDetails({String message = '', FlutterError? error})
```

创建一个显示给定错误消息的组件。

可以提供一个显式的 [FlutterError]，以便报告给检查工具。它不必与消息内容一致。

## 静态属性

### builder

[ErrorWidget] 的可配置工厂。

当构建组件的过程中发生错误时，出问题的组件会被这个函数返回的组件替换。默认情况下会返回一个 [ErrorWidget]。

调用这个函数时，系统通常处于不稳定状态：在 build（可能还有 layout）过程中刚刚抛出了一个异常，因此周围的组件和渲染对象可能处于相当脆弱的状态。框架本身（尤其是 [BuildOwner]）也可能处于混乱状态，很有可能再抛出额外的异常。

正因如此，强烈建议这个函数返回的组件尽可能少做工作。[LeafRenderObjectWidget] 是最佳选择，尤其是对应能够处理各种离谱输入约束的 [RenderBox] 的那种。默认构造函数对应的是 [RenderErrorBox]。

默认行为是：在 debug 模式下显示异常消息，而在 release 构建中则只显示一个灰色背景、不显示任何内容。

另请参阅：

- [FlutterError.onError]：通常会在调用这个回调之前，用同一个 [FlutterErrorDetails] 对象调用它，它同样可以配置来控制错误的报告方式。
- <https://docs.flutter.dev/testing/errors>：关于 Flutter 中错误处理的更多信息。

## 实例属性

### message

要显示的消息。
