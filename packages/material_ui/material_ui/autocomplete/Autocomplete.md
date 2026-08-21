---
title: Autocomplete
slug: Autocomplete-class
---

{@macro flutter.widgets.RawAutocomplete.RawAutocomplete}

要了解更多信息，请参阅 [Flutter YouTube 频道](https://www.youtube.com/watch?v=-Nny8kzW380)上关于 [Autocomplete] 的介绍。

<callout-box>

此示例展示了如何使用默认 UI 创建一个非常基础的 Autocomplete 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/autocomplete/autocomplete.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何创建一个使用自定义类型的 Autocomplete 组件。可以尝试用姓名或邮箱字段中的文本进行搜索。

{@macro material_ui.dartpad_guide}

{@example /example/lib/autocomplete/autocomplete.1.dart#body}

</callout-box>

<callout-box>

此示例展示了如何创建一个选项通过网络获取的 Autocomplete 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/autocomplete/autocomplete.2.dart#body}

</callout-box>

<callout-box>

此示例展示了如何创建一个选项通过网络获取的 Autocomplete 组件。它使用防抖机制，等用户输入完成后才发起网络请求。

{@macro material_ui.dartpad_guide}

{@example /example/lib/autocomplete/autocomplete.3.dart#body}

</callout-box>

<callout-box>

此示例展示了如何创建一个选项通过网络获取的 Autocomplete 组件。它同时包含防抖和错误处理，因此网络请求失败时会向用户显示错误提示，并可从中恢复。可以尝试切换网络 Switch 组件来模拟离线状态。

{@macro material_ui.dartpad_guide}

{@example /example/lib/autocomplete/autocomplete.4.dart#body}

</callout-box>

另请参阅：

- [RawAutocomplete]，Autocomplete 正是基于它构建的，其中包含更详细的示例。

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

创建一个 [Autocomplete] 实例。

## 实例属性

### displayStringForOption

{@macro flutter.widgets.RawAutocomplete.displayStringForOption}

### fieldViewBuilder

{@macro flutter.widgets.RawAutocomplete.fieldViewBuilder}

如果未提供，则默认构建一个标准的 Material 风格文本框。

### focusNode

用于该文本框的 [FocusNode]。

更多信息请参阅 [RawAutocomplete.focusNode]。

如果此参数不为 null，则 [textEditingController] 也必须非空。

### initialValue

{@macro flutter.widgets.RawAutocomplete.initialValue}

### onSelected

{@macro flutter.widgets.RawAutocomplete.onSelected}

### optionsBuilder

{@macro flutter.widgets.RawAutocomplete.optionsBuilder}

### optionsMaxHeight

用于默认 Material 选项列表组件的最大高度。

当 [optionsViewBuilder] 为 `null` 时，此属性用于设置选项组件可占用的最大高度。

默认值为 200。

### optionsViewBuilder

{@macro flutter.widgets.RawAutocomplete.optionsViewBuilder}

如果未提供，则默认构建一个标准的 Material 风格结果列表。

### optionsViewOpenDirection

{@macro flutter.widgets.RawAutocomplete.optionsViewOpenDirection}

### textEditingController

用于该文本框的 [TextEditingController]。

更多信息请参阅 [RawAutocomplete.textEditingController]。

如果此参数不为 null，则 [focusNode] 也必须非空。
