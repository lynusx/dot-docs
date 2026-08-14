---
title: debugWordWrap
slug: debugWordWrap-function
---

```dart
Iterable<String> debugWordWrap(
  String message,
  int width, {
  String wrapIndent = '',
})
```

将给定的字符串按给定宽度换行。

`message` 不应包含换行符（`\n`，U+000A）。可能包含换行符的字符串应先经过 [String.split] 处理，再进行换行。

换行发生在空格字符（U+0020）处。以井号（"#"，U+0023）开头的行不会被换行（因此，例如 Dart 堆栈跟踪不会被换行）。

后续各行会尝试复现首行的缩进，例如首行以多个空格开头时。此外，如果提供了 `wrapIndent` 参数，首行之后的每一行都会加上该字符串作为前缀。

此方法不适用于任意 Unicode 文本。例如，它没有实现 UAX #14，无法处理表意文字，也不会做连字符断行等处理。它仅用于格式化错误消息。

默认的 [debugPrint] 实现使用此方法进行换行处理。
