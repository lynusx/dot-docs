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

Wraps the given string at the given width.

The `message` should not contain newlines (`\n`, U+000A). Strings that may contain newlines should be [String.split] before being wrapped.

Wrapping occurs at space characters (U+0020). Lines that start with an octothorpe ("#", U+0023) are not wrapped (so for example, Dart stack traces won't be wrapped).

Subsequent lines attempt to duplicate the indentation of the first line, for example if the first line starts with multiple spaces. In addition, if a `wrapIndent` argument is provided, each line after the first is prefixed by that string.

This is not suitable for use with arbitrary Unicode text. For example, it doesn't implement UAX #14, can't handle ideographic text, doesn't hyphenate, and so forth. It is only intended for formatting error messages.

The default [debugPrint] implementation uses this for its line wrapping.

