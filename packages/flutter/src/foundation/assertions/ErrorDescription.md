---
title: ErrorDescription
slug: ErrorDescription-class
---

对问题及其原因的解释，包括任何有助于追查问题的信息、背景信息等。

对于错误消息中既不适合用 [ErrorSummary] 也不适合用 [ErrorHint] 的部分，使用 [ErrorDescription]。

在调试构建（debug build）中，插入到 `message` 中的值会被展开并放入 [value]（类型为 [List<Object>]）。这使得 IDE 可以检查插入到错误消息中的值。

另请参阅：

- [ErrorSummary]，提供对已检测到问题的简短（一行）描述。
- [ErrorHint]，提供可能适用的具体、非显而易见的建议。
- [ErrorSpacer]，渲染为一个空行。
- [FlutterError]，最常使用 [ErrorDescription] 的地方。

## 构造函数

### new

```dart
ErrorDescription(String message)
```

Lint 规则强制要求此构造函数只能用字符串字面量调用，以匹配 Dart Kernel 转换器的限制——该转换器可选地将传入消息中通过字符串插值引用的对象提取出来。

无论是否使用了该 Kernel 转换器，消息显示的文本都相同。之所以需要该 Kernel 转换器，是为了让调试工具能够对错误所描述的对象提供交互式展示。

### _fromParts

```dart
ErrorDescription._fromParts(List<Object> messageParts)
```

在调试模式下，对默认构造函数的调用可能会通过 Kernel 转换器被重写为调用此构造函数。
