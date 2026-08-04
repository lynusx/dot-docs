---
title: TextInputFormatter
slug: TextInputFormatter-class
---

A [TextInputFormatter] can be optionally injected into an [EditableText] to provide as-you-type validation and formatting of the text being edited.

Text modification should only be applied when text is being committed by the IME and not on text under composition (i.e., only when [TextEditingValue.composing] is collapsed).

See also the [FilteringTextInputFormatter], a subclass that removes characters that the user tries to enter if they do, or do not, match a given pattern (as applicable).

To create custom formatters, extend the [TextInputFormatter] class and implement the [formatEditUpdate] method.

## Handling emojis and other complex characters
{@macro flutter.widgets.EditableText.onChanged}

See also:

- [EditableText] on which the formatting apply.
- [FilteringTextInputFormatter], a provided formatter for filtering characters.

## 构造函数

### new

```dart
const TextInputFormatter()
```

This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

### withFunction

```dart
const TextInputFormatter.withFunction(TextInputFormatFunction formatFunction)
```

A shorthand to creating a custom [TextInputFormatter] which formats incoming text input changes with the given function.

## 实例方法

### formatEditUpdate

```dart
TextEditingValue formatEditUpdate(
  TextEditingValue oldValue,
  TextEditingValue newValue,
)
```

Called when text is being typed or cut/copy/pasted in the [EditableText].

You can override the resulting text based on the previous text value and the incoming new text value.

When formatters are chained, `oldValue` reflects the initial value of [TextEditingValue] at the beginning of the chain.

