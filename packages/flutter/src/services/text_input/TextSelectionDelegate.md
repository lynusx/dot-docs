---
title: TextSelectionDelegate
slug: TextSelectionDelegate-mixin
---

A mixin for manipulating the selection, provided for toolbar or shortcut keys.

## 实例属性

### copyEnabled
no setter
Whether copy is enabled.

### cutEnabled
no setter
Whether cut is enabled.

### liveTextInputEnabled
no setter
Whether Live Text input is enabled.

See also:
- [LiveText], where the availability of Live Text input can be obtained.
- [LiveTextInputStatusNotifier], where the status of Live Text can be listened to.

### lookUpEnabled
no setter
Whether look up is enabled.

### pasteEnabled
no setter
Whether paste is enabled.

### searchWebEnabled
no setter
Whether search web is enabled.

### selectAllEnabled
no setter
Whether select all is enabled.

### shareEnabled
no setter
Whether share is enabled.

### textEditingValue
no setter
Gets the current text input.

## 实例方法

### bringIntoView

```dart
void bringIntoView(TextPosition position)
```

Brings the provided [TextPosition] into the visible area of the text input.

### copySelection

```dart
void copySelection(SelectionChangedCause cause)
```

Copy current selection to [Clipboard].

If [cause] is [SelectionChangedCause.toolbar], the position of [bringIntoView] to selection will be called and hide toolbar.

### cutSelection

```dart
void cutSelection(SelectionChangedCause cause)
```

Cut current selection to [Clipboard].

If and only if [cause] is [SelectionChangedCause.toolbar], the toolbar will be hidden and the current selection will be scrolled into view.

### hideToolbar

```dart
void hideToolbar([bool hideHandles = true])
```

Hides the text selection toolbar.

By default, hideHandles is true, and the toolbar is hidden along with its handles. If hideHandles is set to false, then the toolbar will be hidden but the handles will remain.

### pasteText

```dart
Future<void> pasteText(SelectionChangedCause cause)
```

Paste text from [Clipboard].

If there is currently a selection, it will be replaced.

If and only if [cause] is [SelectionChangedCause.toolbar], the toolbar will be hidden and the current selection will be scrolled into view.

### selectAll

```dart
void selectAll(SelectionChangedCause cause)
```

Set the current selection to contain the entire text value.

If and only if [cause] is [SelectionChangedCause.toolbar], the selection will be scrolled into view.

### userUpdateTextEditingValue

```dart
void userUpdateTextEditingValue(
  TextEditingValue value,
  SelectionChangedCause cause,
)
```

Indicates that the user has requested the delegate to replace its current text editing state with [value].

The new [value] is treated as user input and thus may subject to input formatting.

See also:

- [EditableTextState.userUpdateTextEditingValue]: an implementation that applies additional pre-processing to the specified [value], before updating the text editing state.

