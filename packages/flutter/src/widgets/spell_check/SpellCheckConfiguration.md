---
title: SpellCheckConfiguration
slug: SpellCheckConfiguration-class
---

Controls how spell check is performed for text input.

This configuration determines the [SpellCheckService] used to fetch the [List<SuggestionSpan>] spell check results and the [TextStyle] used to mark misspelled words within text input.

## 构造函数

### new

```dart
const SpellCheckConfiguration({
  SpellCheckService? spellCheckService,
  Color? misspelledSelectionColor,
  TextStyle? misspelledTextStyle,
  EditableTextContextMenuBuilder? spellCheckSuggestionsToolbarBuilder,
})
```

Creates a configuration that specifies the service and suggestions handler for spell check.

### disabled

```dart
const SpellCheckConfiguration.disabled()
```

Creates a configuration that disables spell check.

## 实例属性

### misspelledSelectionColor
The color the paint the selection highlight when spell check is showing suggestions for a misspelled word.

For example, on iOS, the selection appears red while the spell check menu is showing.

### misspelledTextStyle
Style used to indicate misspelled words.

This is nullable to allow style-specific wrappers of [EditableText] to infer this, but this must be specified if this configuration is provided directly to [EditableText] or its construction will fail with an assertion error.

### spellCheckEnabled
no setter
Whether or not the configuration should enable or disable spell check.

### spellCheckService
The service used to fetch spell check results for text input.

### spellCheckSuggestionsToolbarBuilder
Builds the toolbar used to display spell check suggestions for misspelled words.

## 实例方法

### copyWith

```dart
SpellCheckConfiguration copyWith({
  SpellCheckService? spellCheckService,
  Color? misspelledSelectionColor,
  TextStyle? misspelledTextStyle,
  EditableTextContextMenuBuilder? spellCheckSuggestionsToolbarBuilder,
})
```

Returns a copy of the current [SpellCheckConfiguration] instance with specified overrides.

