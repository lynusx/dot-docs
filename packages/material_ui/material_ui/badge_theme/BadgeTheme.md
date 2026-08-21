---
title: BadgeTheme
slug: BadgeTheme-class
---

一个 InheritedWidget，用于覆盖此组件子树中 [Badge] 的默认颜色样式和尺寸参数。

此处指定的值会覆盖那些未被显式赋予非空值的 [Badge] 属性的默认值。

## 构造函数

### new

```dart
const BadgeTheme({
  super.key,
  required BadgeThemeData data,
  required super.child,
})
```

创建一个主题，用于覆盖此组件子树中 [Badge] 的默认颜色参数。

## 静态方法

### of

```dart
BadgeThemeData of(BuildContext context)
```

从最近的祖先 [BadgeTheme] 中获取 [BadgeThemeData]。

如果没有外层的 [BadgeTheme] 组件，则使用 [ThemeData.badgeTheme]。

典型用法如下：

```dart
BadgeThemeData theme = BadgeTheme.of(context);
```

## 实例属性

### data

指定后代 [Badge] 组件的默认颜色和尺寸覆盖值。
