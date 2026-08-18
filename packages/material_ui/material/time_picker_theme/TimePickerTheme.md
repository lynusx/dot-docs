---
title: TimePickerTheme
slug: TimePickerTheme-class
---

An inherited widget that defines the configuration for time pickers displayed using [showTimePicker] in this widget's subtree.

Values specified here are used for time picker properties that are not given an explicit non-null value.

## 构造函数

### new

```dart
const TimePickerTheme({
  Key? key,
  required TimePickerThemeData data,
  required Widget child,
})
```

Creates a time picker theme that controls the configurations for time pickers displayed in its widget subtree.

## 静态方法

### of

```dart
TimePickerThemeData of(BuildContext context)
```

The [data] value of the closest [TimePickerTheme] ancestor.

If there is no ancestor, it returns [ThemeData.timePickerTheme]. Applications can assume that the returned value will not be null.

Typical usage is as follows:

```dart
TimePickerThemeData theme = TimePickerTheme.of(context);
```

## 实例属性

### data

The properties for descendant time picker widgets.
