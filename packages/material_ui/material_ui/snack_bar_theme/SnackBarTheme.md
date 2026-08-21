---
title: SnackBarTheme
slug: SnackBarTheme-class
---

一个继承组件，为该组件子树中的 [SnackBar] 定义配置。

此处指定的值会用于 [SnackBar] 那些没有被显式赋予非空值的属性。

## 构造函数

### new

```dart
const SnackBarTheme({
  super.key,
  required SnackBarThemeData data,
  required super.child,
})
```

创建一个 snackbar 主题，用于控制其组件子树中 [SnackBar] 的配置。

## 静态方法

### of

```dart
SnackBarThemeData of(BuildContext context)
```

包含给定 context 的、此类 [data] 值最近的实例。

如果没有祖先节点，则返回 [ThemeData.snackBarTheme]。应用可以认为返回值不会是 null。

典型用法如下：

```dart
SnackBarThemeData theme = SnackBarTheme.of(context);
```

## 实例属性

### data

后代 [SnackBar] 组件的属性。
