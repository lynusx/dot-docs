---
title: FloatingActionButtonTheme
slug: FloatingActionButtonTheme-class
---

一个继承组件（InheritedWidget），用于为该组件子树中的 [FloatingActionButton] 定义配置。

此处指定的值将用于 [FloatingActionButton] 中未被显式赋予非空值的属性。

## 构造函数

### new

```dart
const FloatingActionButtonTheme({
  super.key,
  required FloatingActionButtonThemeData data,
  required super.child,
})
```

创建一个悬浮操作按钮主题，用于控制该组件子树中 [FloatingActionButton] 的配置。

## 静态方法

### of

```dart
FloatingActionButtonThemeData of(BuildContext context)
```

返回距离给定 context 最近的此类实例中的 [data] 值。

如果没有祖先节点，则返回 [ThemeData.floatingActionButtonTheme]。应用程序可以认为返回值不会为 null。

典型用法如下：

```dart
FloatingActionButtonThemeData theme = FloatingActionButtonTheme.of(context);
```

## 实例属性

### data

后代 [FloatingActionButton] 组件的属性。
