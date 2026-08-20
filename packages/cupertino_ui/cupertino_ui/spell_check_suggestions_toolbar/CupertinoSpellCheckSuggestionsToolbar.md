---
title: CupertinoSpellCheckSuggestionsToolbar
slug: CupertinoSpellCheckSuggestionsToolbar-class
---

The default spell check suggestions toolbar for iOS.

Tries to position itself below the [anchors], but if it doesn't fit, then it readjusts to fit above bottom view insets.

See also:

- [SpellCheckSuggestionsToolbar], which is similar but for both the Material and Cupertino libraries.

## 构造函数

### new

```dart
const CupertinoSpellCheckSuggestionsToolbar({
  super.key,
  required TextSelectionToolbarAnchors anchors,
  required List<ContextMenuButtonItem> buttonItems,
})
```

Constructs a [CupertinoSpellCheckSuggestionsToolbar].

[buttonItems] must not contain more than three items.

### editableText

```dart
CupertinoSpellCheckSuggestionsToolbar.editableText({
  super.key,
  required EditableTextState editableTextState,
})
```

Constructs a [CupertinoSpellCheckSuggestionsToolbar] with the default children for an [EditableText].

See also:

- [SpellCheckSuggestionsToolbar.editableText], which is similar but builds an Android-style toolbar.

## 静态方法

### buildButtonItems

```dart
List<ContextMenuButtonItem>? buildButtonItems(
  EditableTextState editableTextState,
)
```

Builds the button items for the toolbar based on the available spell check suggestions.

## 实例属性

### anchors

The location on which to anchor the menu.

### buttonItems

The [ContextMenuButtonItem]s that will be turned into the correct button widgets and displayed in the spell check suggestions toolbar.

Must not contain more than three items.

See also:

- [AdaptiveTextSelectionToolbar.buttonItems], the list of [ContextMenuButtonItem]s that are used to build the buttons of the text selection toolbar.
- [SpellCheckSuggestionsToolbar.buttonItems], the list of [ContextMenuButtonItem]s used to build the Material style spell check suggestions toolbar.
