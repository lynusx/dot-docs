---
title: IconTheme
slug: IconTheme-class
---

控制部件子树中图标的默认属性。

[Icon] 和 [ImageIcon] 组件都会遵循该图标主题。

## 构造函数

### new

```dart
const IconTheme({
  Key? key,
  required IconThemeData data,
  required Widget child,
})
```

创建一个用于控制后代组件属性的图标主题。

## 静态方法

### merge

```dart
Widget merge({
  Key? key,
  required IconThemeData data,
  required Widget child,
})
```

创建一个用于控制后代组件属性的图标主题，并与当前的图标主题（如果存在）进行合并。

### of

```dart
IconThemeData of(BuildContext context)
```

来自包围给定 context 的、此类最近实例的数据（如果存在）。

如果不存在环境图标主题，则默认使用 [IconThemeData.fallback]。返回的 [IconThemeData] 是具体的（所有值均非空；参见 [IconThemeData.isConcrete]）。环境图标主题上任何为 null 的属性都会默认使用 [IconThemeData.fallback] 中指定的值。

`material` 库中的 [Theme] 组件会引入一个设置为 [ThemeData.iconTheme] 的 [IconTheme] 组件，因此在 Material Design 应用中，这通常会默认取自环境 [Theme] 的图标主题。

典型用法如下：

```dart
IconThemeData theme = IconTheme.of(context);
```

## 实例属性

### data

该子树中图标所使用的属性集合。
