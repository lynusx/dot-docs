---
title: DividerTheme
slug: DividerTheme-class
---

一个继承组件（inherited widget），用于为其组件子树中的 [Divider]、[VerticalDivider]、[ListTile] 之间的分隔线以及 [DataTable] 行之间的分隔线定义配置。

## 构造函数

### new

```dart
const DividerTheme({
  super.key,
  required DividerThemeData data,
  required super.child,
})
```

创建一个分隔线主题，用于控制其组件子树中 [Divider]、[VerticalDivider]、[ListTile] 之间的分隔线以及 [DataTable] 行之间分隔线的配置。

## 静态方法

### of

```dart
DividerThemeData of(BuildContext context)
```

包含给定 context 的最近实例的 [data] 值。

如果没有祖先节点，则返回 [ThemeData.dividerTheme]。应用程序可以假定返回值不会为 null。

典型用法如下：

```dart
DividerThemeData theme = DividerTheme.of(context);
```

## 实例属性

### data

后代 [Divider]、[VerticalDivider]、[ListTile] 之间的分隔线以及 [DataTable] 行之间分隔线的属性。
