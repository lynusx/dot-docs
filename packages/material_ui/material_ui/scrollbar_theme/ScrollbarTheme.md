---
title: ScrollbarTheme
slug: ScrollbarTheme-class
---

将滚动条主题应用于后代 [Scrollbar] 组件。

后代组件通过 [ScrollbarTheme.of] 获取当前主题的 [ScrollbarThemeData]。当某个组件使用 [ScrollbarTheme.of] 时，主题后续变化会自动触发该组件重建。

可以使用 [ThemeData.scrollbarTheme] 将滚动条主题指定为整体 Material 主题的一部分。

另请参阅：

- [ScrollbarThemeData]，描述滚动条主题配置的类。

## 构造函数

### new

```dart
const ScrollbarTheme({
  super.key,
  required ScrollbarThemeData data,
  required super.child,
})
```

构造一个滚动条主题，用于配置所有后代 [Scrollbar] 组件。

## 静态方法

### of

```dart
ScrollbarThemeData of(BuildContext context)
```

返回最近的 [ScrollbarTheme] 祖先的配置 [data]。如果没有祖先，则返回 [ThemeData.scrollbarTheme]。

典型用法如下：

```dart
ScrollbarThemeData theme = ScrollbarTheme.of(context);
```

## 实例属性

### data

用于所有后代 [Scrollbar] 组件的属性。
