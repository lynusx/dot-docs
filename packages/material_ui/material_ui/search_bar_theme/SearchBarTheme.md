---
title: SearchBarTheme
slug: SearchBarTheme-class
---

将搜索栏主题应用于后代 [SearchBar] 组件。

后代组件通过 [SearchBarTheme.of] 获取当前主题的 [SearchBarTheme] 对象。当某个组件使用 [SearchBarTheme.of] 时，若主题后续发生变化，该组件会自动重建。

可以通过 [ThemeData.searchBarTheme] 将搜索栏主题指定为整体 Material 主题的一部分。

另请参阅：

- [SearchBarThemeData]，用于描述搜索栏主题的实际配置。

## 构造函数

### new

```dart
const SearchBarTheme({
  super.key,
  required SearchBarThemeData data,
  required super.child,
})
```

构造一个搜索栏主题，用于配置所有后代 [SearchBar] 组件。

## 静态方法

### of

```dart
SearchBarThemeData of(BuildContext context)
```

返回最近的 [SearchBarTheme] 祖先中的配置数据 [data]。如果不存在这样的祖先，则返回 [ThemeData.searchBarTheme]。

典型用法如下：

```dart
SearchBarThemeData theme = SearchBarTheme.of(context);
```

## 实例属性

### data

用于所有后代 [SearchBar] 组件的属性。
