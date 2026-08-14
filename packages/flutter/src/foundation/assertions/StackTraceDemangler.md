---
title: StackTraceDemangler
slug: StackTraceDemangler-typedef
---

```dart
typedef StackTraceDemangler = StackTrace Function(StackTrace details)
```

用于将 [StackTrace] 对象"解混淆（demangle）"为 [StackFrame] 可解析格式的函数签名。

另请参阅：

- [FlutterError.demangleStackTrace]，展示了一个示例实现。
