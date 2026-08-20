---
title: Autocomplete
slug: Autocomplete-class
---

{@macro flutter.widgets.RawAutocomplete.RawAutocomplete}

Learn more about [Autocomplete] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=-Nny8kzW380).

<callout-box>

This example shows how to create a very basic Autocomplete widget using the default UI.

{@macro material_ui.dartpad_guide}

{@example /example/lib/autocomplete/autocomplete.0.dart#body}

</callout-box>

<callout-box>

This example shows how to create an Autocomplete widget with a custom type. Try searching with text from the name or email field.

{@macro material_ui.dartpad_guide}

{@example /example/lib/autocomplete/autocomplete.1.dart#body}

</callout-box>

<callout-box>

This example shows how to create an Autocomplete widget whose options are fetched over the network.

{@macro material_ui.dartpad_guide}

{@example /example/lib/autocomplete/autocomplete.2.dart#body}

</callout-box>

<callout-box>

This example shows how to create an Autocomplete widget whose options are fetched over the network. It uses debouncing to wait to perform the network request until after the user finishes typing.

{@macro material_ui.dartpad_guide}

{@example /example/lib/autocomplete/autocomplete.3.dart#body}

</callout-box>

<callout-box>

This example shows how to create an Autocomplete widget whose options are fetched over the network. It includes both debouncing and error handling, so that failed network requests show an error to the user and can be recovered from. Try toggling the network Switch widget to simulate going offline.

{@macro material_ui.dartpad_guide}

{@example /example/lib/autocomplete/autocomplete.4.dart#body}

</callout-box>

See also:

- [RawAutocomplete], which is what Autocomplete is built upon, and which contains more detailed examples.

## 构造函数

### new

```dart
const Autocomplete({
  super.key,
  required AutocompleteOptionsBuilder<T> optionsBuilder,
  AutocompleteOptionToString<T> displayStringForOption =
      RawAutocomplete.defaultStringForOption,
  AutocompleteFieldViewBuilder fieldViewBuilder = _defaultFieldViewBuilder,
  FocusNode? focusNode,
  AutocompleteOnSelected<T>? onSelected,
  double optionsMaxHeight = 200.0,
  AutocompleteOptionsViewBuilder<T>? optionsViewBuilder,
  OptionsViewOpenDirection optionsViewOpenDirection =
      OptionsViewOpenDirection.down,
  TextEditingController? textEditingController,
  TextEditingValue? initialValue,
})
```

Creates an instance of [Autocomplete].

## 实例属性

### displayStringForOption

{@macro flutter.widgets.RawAutocomplete.displayStringForOption}

### fieldViewBuilder

{@macro flutter.widgets.RawAutocomplete.fieldViewBuilder}

If not provided, will build a standard Material-style text field by default.

### focusNode

The [FocusNode] that is used for the text field.

For more information, see [RawAutocomplete.focusNode].

If this parameter is not null, then [textEditingController] must also be non-null.

### initialValue

{@macro flutter.widgets.RawAutocomplete.initialValue}

### onSelected

{@macro flutter.widgets.RawAutocomplete.onSelected}

### optionsBuilder

{@macro flutter.widgets.RawAutocomplete.optionsBuilder}

### optionsMaxHeight

The maximum height used for the default Material options list widget.

When [optionsViewBuilder] is `null`, this property sets the maximum height that the options widget can occupy.

The default value is set to 200.

### optionsViewBuilder

{@macro flutter.widgets.RawAutocomplete.optionsViewBuilder}

If not provided, will build a standard Material-style list of results by default.

### optionsViewOpenDirection

{@macro flutter.widgets.RawAutocomplete.optionsViewOpenDirection}

### textEditingController

The [TextEditingController] that is used for the text field.

For more information, see [RawAutocomplete.textEditingController].

If this parameter is not null, then [focusNode] must also be non-null.
