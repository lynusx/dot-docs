---
title: AutocompleteOptionsViewBuilder
slug: AutocompleteOptionsViewBuilder-typedef
---

```dart
typedef AutocompleteOptionsViewBuilder<T extends Object> =
    Widget Function(
      BuildContext context,
      AutocompleteOnSelected<T> onSelected,
      Iterable<T> options,
    )
```

[RawAutocomplete] 回调的类型，返回一个用于显示指定 `options` 的 [Widget]，并在用户选中某个选项时调用 `onSelected`。

此回调返回的组件会被包裹在一个 [AutocompleteHighlightedOption] 继承组件中，这样该回调就能确定当前哪个选项因键盘导航而处于高亮状态。

另请参阅：

- [RawAutocomplete.optionsViewBuilder]，属于此类型。
