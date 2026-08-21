---
title: ButtonBarTheme
slug: ButtonBarTheme-class
---

将按钮栏主题应用于后代 [ButtonBar] 组件。

按钮栏主题描述了 [ButtonBar] 中所包含按钮的布局和属性。

后代组件通过 [ButtonBarTheme.of] 获取当前主题的 [ButtonBarTheme] 对象。当组件使用 [ButtonBarTheme.of] 时，如果主题后续发生变化，该组件会自动重建。

可以使用 [ThemeData.buttonBarTheme] 将按钮栏主题指定为整体 Material 主题的一部分。

另请参阅：

- [ButtonBarThemeData]，用于描述按钮栏主题的实际配置。

## 构造函数

### new

```dart
const ButtonBarTheme({
  super.key,
  required ButtonBarThemeData data,
  required super.child,
})
```

构造一个按钮栏主题，用于配置所有后代 [ButtonBar] 组件。

## 静态方法

### of

```dart
ButtonBarThemeData of(BuildContext context)
```

返回距离最近的 [ButtonBarTheme] 祖先的配置 [data]。如果没有祖先，则返回 [ThemeData.buttonBarTheme]。应用程序可以假定返回值不会为 null。

典型用法如下：

```dart
// ignore: deprecated_member_use
ButtonBarThemeData theme = ButtonBarTheme.of(context);
```

## 实例属性

### data

用于所有后代 [ButtonBar] 组件的属性。
