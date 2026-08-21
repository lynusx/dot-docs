---
title: NavigationRailTheme
slug: NavigationRailTheme-class
---

一个继承组件，为该组件子树中的 [NavigationRail] 和 [NavigationRailDestination] 定义视觉属性。

此处指定的值会用于 [NavigationRail] 那些没有被显式赋予非空值的属性。

## 构造函数

### new

```dart
const NavigationRailTheme({
  super.key,
  required NavigationRailThemeData data,
  required super.child,
})
```

创建一个导航栏主题，用于控制 [NavigationRail] 的 [NavigationRailThemeData] 属性。

## 静态方法

### of

```dart
NavigationRailThemeData of(BuildContext context)
```

从最近的祖先 [NavigationRailTheme] 获取 [NavigationRailThemeData]。

如果没有外层的 [NavigationRailTheme] 组件，则使用 [ThemeData.navigationRailTheme]。

典型用法如下：

```dart
NavigationRailThemeData theme = NavigationRailTheme.of(context);
```

## 实例属性

### data

为后代 [NavigationRail] 组件指定背景颜色、层级高度、标签文本样式、图标主题、分组对齐方式，以及标签类型和边框值。
