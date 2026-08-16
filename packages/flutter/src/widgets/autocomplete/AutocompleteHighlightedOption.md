---
title: AutocompleteHighlightedOption
slug: AutocompleteHighlightedOption-class
---

一个用于表明键盘导航时应高亮哪个自动补全选项的 InheritedWidget。

`RawAutocomplete` 组件会用本组件包裹由 `optionsViewBuilder` 生成的选项视图，以便向该 builder 提供高亮选项的索引。

在该 builder 回调内部，可以使用静态方法 [of] 获取高亮选项的索引：

```dart
int highlightedIndex = AutocompleteHighlightedOption.of(context);
```

获取到该索引后，就可以用它来判断应当为哪个选项赋予视觉提示，表明该选项就是通过键盘将会选中的选项。

## 构造函数

### new

```dart
const AutocompleteHighlightedOption({
  Key? key,
  required ValueNotifier<int> highlightIndexNotifier,
  required Widget child,
})
```

创建一个 AutocompleteHighlightedOption InheritedWidget 实例。

## 静态方法

### of

```dart
int of(BuildContext context)
```

从最近的祖先 [AutocompleteHighlightedOption] 返回高亮选项的索引。

如果不存在祖先节点，则返回 0。

典型用法如下：

```dart
int highlightedIndex = AutocompleteHighlightedOption.of(context);
```
