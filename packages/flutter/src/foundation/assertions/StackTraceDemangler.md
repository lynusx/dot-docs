---
title: StackTraceDemangler
slug: StackTraceDemangler-typedef
---

```dart
typedef StackTraceDemangler = StackTrace Function(StackTrace details)
```

Signature for a function that demangles [StackTrace] objects into a format that can be parsed by [StackFrame].

See also:

- [FlutterError.demangleStackTrace], which shows an example implementation.

