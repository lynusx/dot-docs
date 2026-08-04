---
title: TextEditingValue
slug: TextEditingValue-class
---

The current text, selection, and composing state for editing a run of text.

## 构造函数

### new

```dart
const TextEditingValue({
  String text = '',
  TextSelection selection = const TextSelection.collapsed(offset: -1),
  TextRange composing = TextRange.empty,
})
```

Creates information for editing a run of text.

The selection and composing range must be within the text. This is not checked during construction, and must be guaranteed by the caller.

The default value of [selection] is `TextSelection.collapsed(offset: -1)`. This indicates that there is no selection at all.

### fromJSON

```dart
TextEditingValue.fromJSON(Map<String, dynamic> encoded)
```

Creates an instance of this class from a JSON object.

## 静态属性

### empty
A value that corresponds to the empty string with no selection and no composing range.

## 实例属性

### composing
The range of text that is still being composed.

Composing regions are created by input methods (IMEs) to indicate the text within a certain range is provisional. For instance, the Android Gboard app's English keyboard puts the current word under the caret into a composing region to indicate the word is subject to autocorrect or prediction changes.

Composing regions can also be used for performing multistage input, which is typically used by IMEs designed for phonetic keyboard to enter ideographic symbols. As an example, many CJK keyboards require the user to enter a Latin alphabet sequence and then convert it to CJK characters. On iOS, the default software keyboards do not have a dedicated view to show the unfinished Latin sequence, so it's displayed directly in the text field, inside of a composing region.

On iOS 17 and later, the composing region can also be used to display inline text predictions. The user can accept the predicted text by tapping the Space bar.

The composing region should typically only be changed by the IME, or the user via interacting with the IME.

If the range represented by this property is [TextRange.empty], then the text is not currently being composed.

### isComposingRangeValid
no setter
Whether the [composing] range is a valid range within [text].

Returns true if and only if the [composing] range is normalized, its start is greater than or equal to 0, and its end is less than or equal to [text]'s length.

If this property is false while the [composing] range's `isValid` is true, it usually indicates the current [composing] range is invalid because of a programming error.

### selection
The range of text that is currently selected.

When [selection] is a [TextSelection] that has the same non-negative `baseOffset` and `extentOffset`, the [selection] property represents the caret position.

If the current [selection] has a negative `baseOffset` or `extentOffset`, then the text currently does not have a selection or a caret location, and most text editing operations that rely on the current selection (for instance, insert a character at the caret location) will do nothing.

### text
The current text being edited.

## 实例方法

### copyWith

```dart
TextEditingValue copyWith({
  String? text,
  TextSelection? selection,
  TextRange? composing,
})
```

Creates a copy of this value but with the given fields replaced with the new values.

### replaced

```dart
TextEditingValue replaced(
  TextRange replacementRange,
  String replacementString,
)
```

Returns a new [TextEditingValue], which is this [TextEditingValue] with its [text] partially replaced by the `replacementString`.

The `replacementRange` parameter specifies the range of the [TextEditingValue.text] that needs to be replaced.

The `replacementString` parameter specifies the string to replace the given range of text with.

This method also adjusts the selection range and the composing range of the resulting [TextEditingValue], such that they point to the same substrings as the corresponding ranges in the original [TextEditingValue]. For example, if the original [TextEditingValue] is "Hello world" with the word "world" selected, replacing "Hello" with a different string using this method will not change the selected word.

This method does nothing if the given `replacementRange` is not [TextRange.isValid].

### toJSON

```dart
Map<String, dynamic> toJSON()
```

Returns a representation of this object as a JSON object.

