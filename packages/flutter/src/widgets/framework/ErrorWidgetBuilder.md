---
title: ErrorWidgetBuilder
slug: ErrorWidgetBuilder-typedef
---

```dart
typedef ErrorWidgetBuilder = Widget Function(FlutterErrorDetails details)
```

构建组件过程中发生错误时所调用的构造函数的函数签名。

参数提供了关于错误原因的信息。

另请参阅：

- [ErrorWidget.builder]：可以设置它来覆盖默认的 [ErrorWidget] 构建器。
- [FlutterError.reportError]：通常会在调用 [ErrorWidget.builder] 之前，使用同一个 [FlutterErrorDetails] 对象调用它。
