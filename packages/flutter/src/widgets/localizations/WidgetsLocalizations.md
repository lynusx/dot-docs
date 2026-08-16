---
title: WidgetsLocalizations
slug: WidgetsLocalizations-class
---

用于 Flutter 框架最底层的本地化资源值的接口。

此类还通过 [textDirection] 属性将 locale 映射为特定的 [Directionality]。

另请参阅：

- [DefaultWidgetsLocalizations]，它实现了此接口并支持多种 locale。

## 静态方法

### of

```dart
WidgetsLocalizations of(BuildContext context)
```

从包含给定 context 的最近的 [Localizations] 实例中获取 `WidgetsLocalizations`。

此方法只是以下写法的一个便捷简写：`Localizations.of<WidgetsLocalizations>(context, WidgetsLocalizations)!`。

对此类所定义的本地化资源的引用，通常都是以此方法为基础编写的。例如：

```dart
textDirection: WidgetsLocalizations.of(context).textDirection,
```

## 实例属性

### copyButtonLabel

无 setter
"复制"编辑按钮和菜单项的标签。

### cutButtonLabel

无 setter
"剪切"编辑按钮和菜单项的标签。

### lookUpButtonLabel

无 setter
"查找"编辑按钮和菜单项的标签。

### noResultsFound

无 setter
当选项列表从非空变为空时，[RawAutocomplete] 使用的语义标签。

### pasteButtonLabel

无 setter
"粘贴"编辑按钮和菜单项的标签。

### radioButtonUnselectedLabel

无 setter
未选中单选按钮的无障碍提示。

### reorderItemDown

无 setter
[SliverReorderableList] 用于将列表中某一项向下移动一格的语义标签。

### reorderItemLeft

无 setter
[SliverReorderableList] 用于将列表中某一项向左移动一格的语义标签。

### reorderItemRight

无 setter
[SliverReorderableList] 用于将列表中某一项向右移动一格的语义标签。

### reorderItemToEnd

无 setter
[SliverReorderableList] 用于将列表中某一项移动到列表末尾的语义标签。

### reorderItemToStart

无 setter
[SliverReorderableList] 用于将列表中某一项移动到列表开头的语义标签。

### reorderItemUp

无 setter
[SliverReorderableList] 用于将列表中某一项向上移动一格的语义标签。

### searchResultsFound

无 setter
当选项列表从空变为非空时，[RawAutocomplete] 使用的语义标签。

### searchWebButtonLabel

无 setter
"搜索网络"编辑按钮和菜单项的标签。

### selectAllButtonLabel

无 setter
"全选"编辑按钮和菜单项的标签。

### shareButtonLabel

无 setter
"分享"编辑按钮和菜单项的标签。

### textDirection

无 setter
此 locale 下文本的阅读方向。
