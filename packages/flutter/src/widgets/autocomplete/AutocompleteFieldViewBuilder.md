---
title: AutocompleteFieldViewBuilder
slug: AutocompleteFieldViewBuilder-typedef
---

```dart
typedef AutocompleteFieldViewBuilder =
    Widget Function(
      BuildContext context,
      TextEditingController textEditingController,
      FocusNode focusNode,
      VoidCallback onFieldSubmitted,
    )
```

Autocomplete 回调的类型，返回包含输入用 [TextField] 或 [TextFormField] 的组件。

另请参阅：

- [RawAutocomplete.fieldViewBuilder]，属于此类型。
