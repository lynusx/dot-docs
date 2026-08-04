---
title: ErrorWidget
slug: ErrorWidget-class
---

A widget that renders an exception's message.

This widget is used when a build method fails, to help with determining where the problem lies. Exceptions are also logged to the console, which you can read using `flutter logs`. The console will also include additional information such as the stack trace for the exception.

It is possible to override this widget.

{@tool dartpad}
This example shows how to override the standard error widget builder in release mode, but use the standard one in debug mode.

The error occurs when you click the "Error Prone" button.

** See code in examples/api/lib/widgets/framework/error_widget.0.dart **
{@end-tool}

See also:

- [FlutterError.onError], which can be set to a method that exits the application if that is preferable to showing an error message.
- <https://docs.flutter.dev/testing/errors>, more information about error handling in Flutter.

## 构造函数

### new

```dart
ErrorWidget(Object exception)
```

Creates a widget that displays the given exception.

The message will be the stringification of the given exception, unless computing that value itself throws an exception, in which case it will be the string "Error".

If this object is inspected from an IDE or the devtools, and the original exception is a [FlutterError] object, the original exception itself will be shown in the inspection output.

### withDetails

```dart
ErrorWidget.withDetails({String message = '', FlutterError? error})
```

Creates a widget that displays the given error message.

An explicit [FlutterError] can be provided to be reported to inspection tools. It need not match the message.

## 静态属性

### builder
The configurable factory for [ErrorWidget].

When an error occurs while building a widget, the broken widget is replaced by the widget returned by this function. By default, an [ErrorWidget] is returned.

The system is typically in an unstable state when this function is called. An exception has just been thrown in the middle of build (and possibly layout), so surrounding widgets and render objects may be in a rather fragile state. The framework itself (especially the [BuildOwner]) may also be confused, and additional exceptions are quite likely to be thrown.

Because of this, it is highly recommended that the widget returned from this function perform the least amount of work possible. A [LeafRenderObjectWidget] is the best choice, especially one that corresponds to a [RenderBox] that can handle the most absurd of incoming constraints. The default constructor maps to a [RenderErrorBox].

The default behavior is to show the exception's message in debug mode, and to show nothing but a gray background in release builds.

See also:

- [FlutterError.onError], which is typically called with the same [FlutterErrorDetails] object immediately prior to this callback being invoked, and which can also be configured to control how errors are reported.
- <https://docs.flutter.dev/testing/errors>, more information about error handling in Flutter.

## 实例属性

### message
The message to display.

