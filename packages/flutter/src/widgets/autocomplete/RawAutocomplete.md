---
title: RawAutocomplete
slug: RawAutocomplete-class
---

{@template flutter.widgets.RawAutocomplete.RawAutocomplete}
一个组件，通过让用户输入一些文本并从一系列选项中进行选择，来帮助用户完成选择。

用户的文本输入会在由 [fieldViewBuilder] 参数构建的字段中接收。待显示的选项使用 [optionsBuilder] 确定，并使用 [optionsViewBuilder] 渲染。

只要 [optionsBuilder] 返回至少一个选项，当该字段获得焦点或该字段的文本发生变化时，选项视图就会打开。当用户选择了某个选项、没有匹配的选项，或该字段失去焦点时，选项视图会关闭。
{@endtemplate}

这是一个 UI 非常基础的核心框架组件。

{@tool dartpad}
本示例展示了如何使用 [fieldViewBuilder] 和 [optionsViewBuilder] 参数创建一个非常基础的自动补全组件。

** See code in examples/api/lib/widgets/autocomplete/raw_autocomplete.0.dart **
{@end-tool}

类型参数 T 表示选项的类型。最常见的情况下这是一个 String，如上例所示。不过，也可以使用带有 `toString` 方法的其他类型，或使用自定义的 [displayStringForOption]。选项之间会使用 `==` 进行比较，因此对于自定义类型，重写 [Object.==] 和 [Object.hashCode] 可能会有好处。

{@tool dartpad}
本示例与上一个示例类似，但使用了自定义的 T 数据类型，而非直接使用 String。

** See code in examples/api/lib/widgets/autocomplete/raw_autocomplete.1.dart **
{@end-tool}

{@tool dartpad}
本示例展示了如何在表单中使用 RawAutocomplete。

** See code in examples/api/lib/widgets/autocomplete/raw_autocomplete.2.dart **
{@end-tool}

另请参阅：

- [Autocomplete]，一个基于 RawAutocomplete、采用 Material 风格实现的组件。

## 构造函数

### new

```dart
const RawAutocomplete({
  Key? key,
  required AutocompleteOptionsViewBuilder<T> optionsViewBuilder,
  required AutocompleteOptionsBuilder<T> optionsBuilder,
  OptionsViewOpenDirection optionsViewOpenDirection =
      OptionsViewOpenDirection.down,
  AutocompleteOptionToString<T> displayStringForOption =
      defaultStringForOption,
  AutocompleteFieldViewBuilder? fieldViewBuilder,
  FocusNode? focusNode,
  AutocompleteOnSelected<T>? onSelected,
  TextEditingController? textEditingController,
  TextEditingValue? initialValue,
})
```

创建一个 RawAutocomplete 实例。

[displayStringForOption]、[optionsBuilder] 和 [optionsViewBuilder] 都不能为 null。

## 静态方法

### defaultStringForOption

```dart
String defaultStringForOption(Object? option)
```

[displayStringForOption] 中用于将某个选项转换为字符串的默认方式。

使用给定 `option` 的 `toString` 方法。

### onFieldSubmitted

```dart
void onFieldSubmitted(GlobalKey key)
```

为给定 [GlobalKey] 所指示的 RawAutocomplete 组件调用其 [AutocompleteFieldViewBuilder] 的 onFieldSubmitted 回调。

通常只有在自行实现了自定义字段、而非使用 [fieldViewBuilder] 时才会用到此方法。在典型情况下，onFieldSubmitted 回调是通过 [AutocompleteFieldViewBuilder] 的签名传入的。当不使用 fieldViewBuilder 时，可以使用此静态方法来调用同一个回调。

另请参阅：

- [focusNode] 和 [textEditingController]，其中包含一个代码示例，展示了如何在 fieldViewBuilder 之外创建一个独立的字段。

## 实例属性

### displayStringForOption

{@template flutter.widgets.RawAutocomplete.displayStringForOption}
返回选项被选中后应在该字段中显示的字符串。

当使用自定义的 T 类型、且用于显示的字符串与用于搜索的字符串不同时，这个属性会很有用。

如果未提供，则会使用 `option.toString()`。
{@endtemplate}

### fieldViewBuilder

{@template flutter.widgets.RawAutocomplete.fieldViewBuilder}
构建用于获取选项的输入字段。

请将提供的 [TextEditingController] 传给此处构建的字段，以便 RawAutocomplete 能够监听其变化。
{@endtemplate}

如果该参数为 null，则会转而构建一个 [SizedBox.shrink]。关于这种模式的用处，参见 [textEditingController]。

### focusNode

用于该文本框的 [FocusNode]。

{@template flutter.widgets.RawAutocomplete.split}
该参数的主要用途是允许使用位于组件树其他部分的独立文本框，而非使用 [fieldViewBuilder] 构建的文本框。例如，可能需要将文本框放在 AppBar 中，而将选项放在主体部分下方。

按照这种模式使用时，可以省略 [fieldViewBuilder]，这样就不会在通常的位置绘制文本框。可以在其他地方创建一个独立的文本框，并将一个 FocusNode 和 TextEditingController 同时传给该文本框和 RawAutocomplete。

{@tool dartpad}
本示例展示了如何创建一个自动补全组件，将文本框放在 AppBar 中，而将结果放在应用主体部分。

** See code in examples/api/lib/widgets/autocomplete/raw_autocomplete.focus_node.0.dart **
{@end-tool}
{@endtemplate}

如果该参数不为 null，则 [textEditingController] 也必须不为 null。

### initialValue

{@template flutter.widgets.RawAutocomplete.initialValue}
用于该文本框的初始值。
{@endtemplate}

设置初始值不会通知 [textEditingController] 的监听器，因此不会导致选项界面出现。

如果已定义 [textEditingController]，则会忽略此参数。

### onSelected

{@template flutter.widgets.RawAutocomplete.onSelected}
当用户选择某个选项时调用。
{@endtemplate}

### optionsBuilder

{@template flutter.widgets.RawAutocomplete.optionsBuilder}
一个函数，根据当前的 TextEditingValue 返回当前可供选择的选项对象。
{@endtemplate}

### optionsViewBuilder

{@template flutter.widgets.RawAutocomplete.optionsViewBuilder}
根据一组选项对象构建可选选项组件。

这些选项会以浮动方式显示在该字段的上方或下方，位于一个 [Overlay] 内部，而不是在组件树中与 [RawAutocomplete] 相同的位置。要控制其向上还是向下打开，使用 [optionsViewOpenDirection]。

为了追踪键盘导航时哪一项被高亮，生成的选项会被包裹在一个 InheritedWidget [AutocompleteHighlightedOption] 中。在此回调内部，可以从 [AutocompleteHighlightedOption.of] 获取高亮选项的索引，从而为该高亮选项显示一个视觉提示，表明它将是通过键盘选中的选项。

{@endtemplate}

### optionsViewOpenDirection

{@template flutter.widgets.RawAutocomplete.optionsViewOpenDirection}
决定选项视图的打开方向。

默认值为 [OptionsViewOpenDirection.down]。
{@endtemplate}

### textEditingController

用于该文本框的 [TextEditingController]。

{@macro flutter.widgets.RawAutocomplete.split}

如果该参数不为 null，则 [focusNode] 也必须不为 null。
