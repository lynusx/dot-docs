---
title: AutocompleteOptionsBuilder
slug: AutocompleteOptionsBuilder-typedef
---

```dart
typedef AutocompleteOptionsBuilder<T extends Object> =
    FutureOr<Iterable<T>> Function(TextEditingValue textEditingValue)
```

[RawAutocomplete] 回调的类型，根据用户目前已输入的文本，为该组件的字段计算可选补全项列表。

另请参阅：

- [RawAutocomplete.optionsBuilder]，属于此类型。
