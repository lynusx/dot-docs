---
title: NavigationBarTheme
slug: NavigationBarTheme-class
---

一个 InheritedWidget，为该组件子树中的 [NavigationBar] 和 [NavigationDestination] 定义可视属性。

此处指定的值会用于未显式赋予非空值的 [NavigationBar] 属性。

另请参阅：

- [ThemeData.navigationBarTheme]，描述应用整体主题中的 [NavigationBarThemeData]。

## 构造函数

### new

```dart
const NavigationBarTheme({
  super.key,
  required NavigationBarThemeData data,
  required super.child,
})
```

创建一个导航栏（navigation rail）主题，用于控制 [NavigationBar] 的 [NavigationBarThemeData] 属性。

## 静态方法

### of

```dart
NavigationBarThemeData of(BuildContext context)
```

从最近的祖先 [NavigationBarTheme] 获取 [NavigationBarThemeData]。

如果没有包裹它的 [NavigationBarTheme] 组件，则使用 [ThemeData.navigationBarTheme]。

典型用法如下：

```dart
NavigationBarThemeData theme = NavigationBarTheme.of(context);
```

## 实例属性

### data

为后代 [NavigationBar] 组件指定背景色、标签文本样式、图标主题和标签类型等值。
