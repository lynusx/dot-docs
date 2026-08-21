---
title: PopupMenuTheme
slug: PopupMenuTheme-class
---

一个继承型组件，用于定义此组件子树中弹出菜单的配置。

此处指定的值将用于未显式赋予非空值的弹出菜单属性。

## 构造函数

### new

```dart
const PopupMenuTheme({
  super.key,
  required PopupMenuThemeData data,
  required super.child,
})
```

创建一个弹出菜单主题，用于控制其组件子树中弹出菜单的配置。

## 静态方法

### of

```dart
PopupMenuThemeData of(BuildContext context)
```

返回包含给定上下文的最近一个此类实例的 [data] 值。如果没有祖先节点，则返回 [ThemeData.popupMenuTheme]。应用程序可以假定返回值不会为 null。

典型用法如下：

```dart
PopupMenuThemeData theme = PopupMenuTheme.of(context);
```

## 实例属性

### data

后代弹出菜单组件所使用的属性。
