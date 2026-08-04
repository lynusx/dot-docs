---
title: ErrorDescription
slug: ErrorDescription-class
---

An explanation of the problem and its cause, any information that may help track down the problem, background information, etc.

Use [ErrorDescription] for any part of an error message where neither [ErrorSummary] or [ErrorHint] is appropriate.

In debug builds, values interpolated into the `message` are expanded and placed into [value], which is of type [List<Object>]. This allows IDEs to examine values interpolated into error messages.

See also:

- [ErrorSummary], which provides a short (one line) description of the problem that was detected.
- [ErrorHint], which provides specific, non-obvious advice that may be applicable.
- [ErrorSpacer], which renders as a blank line.
- [FlutterError], which is the most common place to use an [ErrorDescription].

## 构造函数

### new

```dart
ErrorDescription(String message)
```

A lint enforces that this constructor can only be called with a string literal to match the limitations of the Dart Kernel transformer that optionally extracts out objects referenced using string interpolation in the message passed in.

The message will display with the same text regardless of whether the kernel transformer is used. The kernel transformer is required so that debugging tools can provide interactive displays of objects described by the error.

### _fromParts

```dart
ErrorDescription._fromParts(List<Object> messageParts)
```

Calls to the default constructor may be rewritten to use this constructor in debug mode using a kernel transformer.

