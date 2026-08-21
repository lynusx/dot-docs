---
title: IconButtonTheme
slug: IconButtonTheme-class
---

覆盖其 [IconButton] 后代组件的默认 [ButtonStyle]。

另请参阅:

- [IconButtonThemeData],用于配置此主题。
- [IconButton.styleFrom],将简单的值转换为与 [IconButton] 默认值一致的 [ButtonStyle]。
- [ThemeData.iconButtonTheme],可用于覆盖整体 [Theme] 下 [IconButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const IconButtonTheme({
  super.key,
  required IconButtonThemeData data,
  required super.child,
})
```

创建一个 [IconButtonTheme]。

## 静态方法

### of

```dart
IconButtonThemeData of(BuildContext context)
```

从最近的祖先 [IconButtonTheme] 获取 [IconButtonThemeData]。

如果没有外层的 [IconButtonTheme] 组件,则使用 [ThemeData.iconButtonTheme]。

典型用法如下:

```dart
IconButtonThemeData theme = IconButtonTheme.of(context);
```

## 实例属性

### data

此主题的配置。
