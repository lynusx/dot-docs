---
title: NavigationDrawerTheme
slug: NavigationDrawerTheme-class
---

一个继承组件,用于为其组件子树中的 [NavigationDrawer] 和 [NavigationDestination] 定义视觉属性。

此处指定的值将用于未被显式赋予非 null 值的 [NavigationDrawer] 属性。

另请参阅:

- [ThemeData.navigationDrawerTheme],描述应用整体主题中的 [NavigationDrawerThemeData]。

## 构造函数

### new

```dart
const NavigationDrawerTheme({
  super.key,
  required NavigationDrawerThemeData data,
  required super.child,
})
```

创建一个导航栏主题,用于控制 [NavigationDrawer] 的 [NavigationDrawerThemeData] 属性。

## 静态方法

### of

```dart
NavigationDrawerThemeData of(BuildContext context)
```

从最近的祖先 [NavigationDrawerTheme] 获取 [NavigationDrawerThemeData]。

如果没有外层的 [NavigationDrawerTheme] 组件,则使用 [ThemeData.navigationDrawerTheme]。

典型用法如下:

```dart
NavigationDrawerThemeData theme = NavigationDrawerTheme.of(context);
```

## 实例属性

### data

为后代 [NavigationDrawer] 组件指定背景颜色、标签文本样式、图标主题和标签类型值。
