---
title: DrawerTheme
slug: DrawerTheme-class
---

一个继承组件（`InheritedWidget`），为其子树中的 [Drawer] 定义外观属性。

此处指定的值将用于未显式赋予非空值的 [Drawer] 属性。

使用此组件可以覆盖 [ThemeData.drawerTheme]。

## 构造函数

### new

```dart
const DrawerTheme({
  super.key,
  required DrawerThemeData data,
  required super.child,
})
```

创建一个主题，为 [Drawer] 定义 [DrawerThemeData] 属性。

## 静态方法

### of

```dart
DrawerThemeData of(BuildContext context)
```

从最近的祖先 [DrawerTheme] 中获取 [DrawerThemeData]。

如果没有包裹的 [DrawerTheme] 组件，则使用 [ThemeData.drawerTheme]。

典型用法如下：

```dart
DrawerThemeData theme = DrawerTheme.of(context);
```

## 实例属性

### data

指定后代 [Drawer] 组件的背景颜色、遮罩颜色、高度和形状。
