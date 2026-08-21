---
title: ToggleButtonsTheme
slug: ToggleButtonsTheme-class
---

一个 InheritedWidget，为该组件子树中的 [ToggleButtons] 定义颜色和边框参数。

此处指定的值会用于未显式赋予非空值的 [ToggleButtons] 属性。

## 构造函数

### new

```dart
const ToggleButtonsTheme({
  super.key,
  required ToggleButtonsThemeData data,
  required super.child,
})
```

创建一个切换按钮主题，用于控制 [ToggleButtons] 的颜色和边框参数。

## 静态方法

### of

```dart
ToggleButtonsThemeData of(BuildContext context)
```

从最近的祖先 [ToggleButtonsTheme] 获取 [ToggleButtonsThemeData]。

如果没有包裹它的 [ToggleButtonsTheme] 组件，则使用 [ThemeData.toggleButtonsTheme]。

典型用法如下：

```dart
ToggleButtonsThemeData theme = ToggleButtonsTheme.of(context);
```

## 实例属性

### data

为后代 [ToggleButtons] 组件指定颜色和边框值。
