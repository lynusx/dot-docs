---
title: FilledButtonTheme
slug: FilledButtonTheme-class
---

覆盖其 [FilledButton] 子代的默认 [ButtonStyle]。

另请参阅：

- [FilledButtonThemeData]：用于配置此主题。
- [FilledButton.defaultStyleOf]：返回填充按钮（filled button）的默认 [ButtonStyle]。
- [FilledButton.styleFrom]：将简单的值转换为与 [FilledButton] 默认样式一致的 [ButtonStyle]。
- [ThemeData.filledButtonTheme]：可用于覆盖整体 [Theme] 下 [FilledButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const FilledButtonTheme({
  super.key,
  required FilledButtonThemeData data,
  required super.child,
})
```

创建一个 [FilledButtonTheme]。

## 静态方法

### of

```dart
FilledButtonThemeData of(BuildContext context)
```

从最近的祖先 [FilledButtonTheme] 中获取 [FilledButtonThemeData]。

如果没有外层 [FilledButtonTheme] 组件，则使用 [ThemeData.filledButtonTheme]。

典型用法如下：

```dart
FilledButtonThemeData theme = FilledButtonTheme.of(context);
```

## 实例属性

### data

此主题的配置。
