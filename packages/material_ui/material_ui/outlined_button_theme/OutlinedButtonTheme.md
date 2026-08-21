---
title: OutlinedButtonTheme
slug: OutlinedButtonTheme-class
---

覆盖其后代 [OutlinedButton] 的默认 [ButtonStyle]。

另请参阅：

- [OutlinedButtonThemeData]，用于配置此主题。
- [OutlinedButton.defaultStyleOf]，返回轮廓按钮的默认 [ButtonStyle]。
- [OutlinedButton.styleFrom]，将简单的值转换为与 [OutlinedButton] 默认值保持一致的 [ButtonStyle]。
- [ThemeData.outlinedButtonTheme]，可用于覆盖整体 [Theme] 下 [OutlinedButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const OutlinedButtonTheme({
  super.key,
  required OutlinedButtonThemeData data,
  required super.child,
})
```

创建一个 [OutlinedButtonTheme]。

## 静态方法

### of

```dart
OutlinedButtonThemeData of(BuildContext context)
```

从最近的祖先 [OutlinedButtonTheme] 中获取 [OutlinedButtonThemeData]。

如果不存在包裹它的 [OutlinedButtonTheme] 组件，则使用 [ThemeData.outlinedButtonTheme]。

典型用法如下：

```dart
OutlinedButtonThemeData theme = OutlinedButtonTheme.of(context);
```

## 实例属性

### data

此主题的配置。
