---
title: SearchViewTheme
slug: SearchViewTheme-class
---

一个 InheritedWidget，用于为此组件后代中由 [SearchAnchor] 组件创建的搜索视图定义配置。

可以使用 [ThemeData.searchViewTheme] 将搜索视图主题指定为整体 Material 主题的一部分。

另请参阅：

- [SearchViewThemeData]，描述搜索视图主题的具体配置。

## 构造函数

### new

```dart
const SearchViewTheme({
  super.key,
  required SearchViewThemeData data,
  required super.child,
})
```

创建一个常量主题，用于控制由 [SearchAnchor] 组件创建的搜索视图的配置。

## 静态方法

### of

```dart
SearchViewThemeData of(BuildContext context)
```

返回最近的祖先 [SearchViewTheme] 中的配置数据 [data]。如果没有祖先组件，则返回 [ThemeData.searchViewTheme]。

典型用法如下：

```dart
SearchViewThemeData theme = SearchViewTheme.of(context);
```

## 实例属性

### data

用于所有后代 [SearchAnchor] 组件的属性。
