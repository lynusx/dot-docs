---
title: TextButtonTheme
slug: TextButtonTheme-class
---

覆盖其 [TextButton] 后代的默认 [ButtonStyle]。

另请参阅：

- [TextButtonThemeData]，用于配置此主题。
- [TextButton.defaultStyleOf]，返回文本按钮的默认 [ButtonStyle]。
- [TextButton.styleFrom]，将简单的取值转换为与 [TextButton] 默认值一致的 [ButtonStyle]。
- [ThemeData.textButtonTheme]，可用于覆盖整个 [Theme] 下 [TextButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const TextButtonTheme({
  super.key,
  required TextButtonThemeData data,
  required super.child,
})
```

创建一个 [TextButtonTheme]。

## 静态方法

### of

```dart
TextButtonThemeData of(BuildContext context)
```

从最近的 [TextButtonTheme] 祖先获取 [TextButtonThemeData]。

如果没有外层的 [TextButtonTheme] 组件，则使用 [ThemeData.textButtonTheme]。

典型用法如下：

```dart
TextButtonThemeData theme = TextButtonTheme.of(context);
```

## 实例属性

### data

此主题的配置。
