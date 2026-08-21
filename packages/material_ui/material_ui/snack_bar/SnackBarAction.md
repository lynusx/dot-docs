---
title: SnackBarAction
slug: SnackBarAction-class
---

[SnackBar] 的按钮，称为"操作"（action）。

SnackBar 的操作按钮始终处于启用状态。与其禁用某个操作按钮，不如一开始就不将它包含在该 SnackBar 中。

SnackBar 的操作按钮只能被按下一次，后续的按下操作会被忽略。

另请参阅：

- [SnackBar]
- <https://material.io/design/components/snackbars.html>

## 构造函数

### new

```dart
const SnackBarAction({
  super.key,
  Color? textColor,
  Color? disabledTextColor,
  Color? backgroundColor,
  Color? disabledBackgroundColor,
  required String label,
  required VoidCallback onPressed,
})
```

为 [SnackBar] 创建一个操作按钮。

## 实例属性

### backgroundColor

按钮的背景填充色。如果未提供，默认使用 [SnackBarThemeData.actionBackgroundColor]。

如果 [backgroundColor] 是 [WidgetStateColor]，则文本颜色会根据操作文本所处的 [WidgetState] 集合进行解析，从而可以为不同状态设置不同的颜色。

### disabledBackgroundColor

按钮禁用状态下的背景色。[SnackBarAction] 被关闭后会显示此颜色。

如果未提供，默认使用 [SnackBarThemeData.disabledActionBackgroundColor]。

### disabledTextColor

按钮禁用状态下的标签颜色。[SnackBarAction] 被关闭后会显示此颜色。

### label

按钮的标签。

### onPressed

按钮被按下时调用的回调。

每次该操作按钮在 [SnackBar] 中显示时，此回调最多只会被调用一次。

### textColor

按钮的标签颜色。如果未提供，默认使用 [SnackBarThemeData.actionTextColor]。

如果 [textColor] 是 [WidgetStateColor]，则文本颜色会根据操作文本所处的 [WidgetState] 集合进行解析，从而可以为按下、悬停等不同状态设置不同的颜色。
