---
title: ElevatedButtonTheme
slug: ElevatedButtonTheme-class
---

覆盖其 [ElevatedButton] 后代组件的默认 [ButtonStyle]。

另请参阅：

- [ElevatedButtonThemeData]，用于配置此主题。
- [ElevatedButton.defaultStyleOf]，返回凸起按钮的默认 [ButtonStyle]。
- [ElevatedButton.styleFrom]，将简单的值转换为与 [ElevatedButton] 默认值一致的 [ButtonStyle]。
- [ThemeData.elevatedButtonTheme]，可用于覆盖整体 [Theme] 下所有 [ElevatedButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const ElevatedButtonTheme({
  super.key,
  required ElevatedButtonThemeData data,
  required super.child,
})
```

创建一个 [ElevatedButtonTheme]。

## 静态方法

### of

```dart
ElevatedButtonThemeData of(BuildContext context)
```

从最近的祖先 [ElevatedButtonTheme] 中获取 [ElevatedButtonThemeData]。

如果没有外层的 [ElevatedButtonTheme] 组件，则使用 [ThemeData.elevatedButtonTheme]。

典型用法如下：

```dart
ElevatedButtonThemeData theme = ElevatedButtonTheme.of(context);
```

## 实例属性

### data

此主题的配置。
