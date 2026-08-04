---
title: FlutterErrorDetails
slug: FlutterErrorDetails-class
---

Class for information provided to [FlutterExceptionHandler] callbacks.

{@tool snippet}
This is an example of using [FlutterErrorDetails] when calling [FlutterError.reportError].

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

See also:

- [FlutterError.onError], which is called whenever the Flutter framework catches an error.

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

Creates a [FlutterErrorDetails] object with the given arguments setting the object's properties.

The framework calls this constructor when catching an exception that will subsequently be reported using [FlutterError.onError].

## 静态属性

### propertiesTransformers
Transformers to transform [DiagnosticsNode] in [DiagnosticPropertiesBuilder] into a more descriptive form.

There are layers that attach certain [DiagnosticsNode] into [FlutterErrorDetails] that require knowledge from other layers to parse. To correctly interpret those [DiagnosticsNode], register transformers in the layers that possess the knowledge.

See also:

- [WidgetsBinding.initInstances], which registers its transformer.

## 实例属性

### context
A [DiagnosticsNode] that provides a human-readable description of where the error was caught (as opposed to where it was thrown).

The node, e.g. an [ErrorDescription], should be in a form that will make sense in English when following the word "thrown", as in "thrown while obtaining the image from the network" (for the context "while obtaining the image from the network").

{@tool snippet}
This is an example of using and [ErrorDescription] as the [FlutterErrorDetails.context] when calling [FlutterError.reportError].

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

See also:

- [ErrorDescription], which provides an explanation of the problem and its cause, any information that may help track down the problem, background information, etc.
- [ErrorSummary], which provides a short (one line) description of the problem that was detected.
- [ErrorHint], which provides specific, non-obvious advice that may be applicable.
- [FlutterError], which is the most common place to use [FlutterErrorDetails].

### exception
The exception.

Often this will be an [AssertionError], maybe specifically a [FlutterError]. However, this could be any value at all.

### informationCollector
A callback which will provide information that could help with debugging the problem.

Information collector callbacks can be expensive, so the generated information should be cached by the caller, rather than the callback being called multiple times.

The callback is expected to return an iterable of [DiagnosticsNode] objects, typically implemented using `sync*` and `yield`.

{@tool snippet}
In this example, the information collector returns two pieces of information, one broadly-applicable statement regarding how the error happened, and one giving a specific piece of information that may be useful in some cases but may also be irrelevant most of the time (an argument to the method).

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

The following classes may be of particular use:

- [ErrorDescription], for information that is broadly applicable to the situation being described.
- [ErrorHint], for specific information that may not always be applicable but can be helpful in certain situations.
- [DiagnosticsStackTrace], for reporting stack traces.
- [ErrorSpacer], for adding spaces (a blank line) between other items.

For objects that implement [Diagnosticable] one may consider providing additional information by yielding the output of the object's [Diagnosticable.toDiagnosticsNode] method.

### library
A human-readable brief name describing the library that caught the error message.

This is used by the default error handler in the header dumped to the console.

### silent
Whether this error should be ignored by the default error reporting behavior in release mode.

If this is false, the default, then the default error handler will always dump this error to the console.

If this is true, then the default error handler would only dump this error to the console in debug mode. In release mode, the error is ignored.

This is used by certain exception handlers that catch errors that could be triggered by environmental conditions (as opposed to logic errors). For example, the HTTP library sets this flag so as to not report every 404 error to the console on end-user devices, while still allowing a custom error handler to see the errors even in release builds.

### stack
The stack trace from where the [exception] was thrown (as opposed to where it was caught).

StackTrace objects are opaque except for their [toString] function.

If this field is not null, then the [stackFilter] callback, if any, will be called with the result of calling [toString] on this object and splitting that result on line breaks. If there's no [stackFilter] callback, then [FlutterError.defaultStackFilter] is used instead. That function expects the stack to be in the format used by [StackTrace.toString].

### stackFilter
A callback which filters the [stack] trace.

Receives an iterable of strings representing the frames encoded in the way that [StackTrace.toString()] provides. Should return an iterable of lines to output for the stack.

If this is not provided, then [FlutterError.dumpErrorToConsole] will use [FlutterError.defaultStackFilter] instead.

If the [FlutterError.defaultStackFilter] behavior is desired, then the callback should manually call that function. That function expects the incoming list to be in the [StackTrace.toString()] format. The output of that function, however, does not always follow this format.

This won't be called if [stack] is null.

### summary
no setter
Returns a short (one line) description of the problem that was detected.

If the exception contains an [ErrorSummary] that summary is used, otherwise the summary is inferred from the string representation of the exception.

In release mode, this always returns a [DiagnosticsNode.message] with a formatted version of the exception.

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

Creates a copy of the error details but with the given fields replaced with new values.

### exceptionAsString

```dart
String exceptionAsString()
```

Converts the [exception] to a string.

This applies some additional logic to make [AssertionError] exceptions prettier, to handle exceptions that stringify to empty strings, to handle objects that don't inherit from [Exception] or [Error], and so forth.

