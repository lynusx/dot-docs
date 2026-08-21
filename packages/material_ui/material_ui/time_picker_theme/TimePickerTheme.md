---
title: TimePickerTheme
slug: TimePickerTheme-class
---

一个继承组件，为该组件子树中使用 [showTimePicker] 显示的时间选择器定义配置。

此处指定的值会用于时间选择器那些没有被显式赋予非空值的属性。

## 构造函数

### new

```dart
const TimePickerTheme({
  super.key,
  required TimePickerThemeData data,
  required super.child,
})
```

创建一个时间选择器主题，用于控制其组件子树中显示的时间选择器的配置。

## 静态方法

### of

```dart
TimePickerThemeData of(BuildContext context)
```

最近的 [TimePickerTheme] 祖先节点的 [data] 值。

如果没有祖先节点，则返回 [ThemeData.timePickerTheme]。应用可以认为返回值不会是 null。

典型用法如下：

```dart
TimePickerThemeData theme = TimePickerTheme.of(context);
```

## 实例属性

### data

后代时间选择器组件的属性。
