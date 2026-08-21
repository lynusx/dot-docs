---
title: TextSelectionToolbarTextButton
slug: TextSelectionToolbarTextButton-class
---

一个外观类似 Material 原生 Android 文本选择菜单按钮的按钮。

## 构造函数

### new

```dart
const TextSelectionToolbarTextButton({
  super.key,
  required Widget child,
  required EdgeInsetsGeometry padding,
  VoidCallback? onPressed,
  AlignmentGeometry? alignment,
})
```

创建一个 TextSelectionToolbarTextButton 实例。

## 静态方法

### getPadding

```dart
EdgeInsetsGeometry getPadding(int index, int total)
```

返回在共 total 个按钮中，索引为 index 的按钮的标准内边距。

标准 Material [TextSelectionToolbar] 中的按钮，会根据其在工具栏中的位置采用不同的内边距。

## 实例属性

### alignment

按钮子组件的对齐方式。

默认值为 [Alignment.center]。

另请参阅：

- [ButtonStyle.alignment]，此对齐方式的应用位置。

### child

{@template material_ui.TextSelectionToolbarTextButton.child}
该按钮的子组件。

通常是一个 [Text]。
{@endtemplate}

### onPressed

{@template material_ui.TextSelectionToolbarTextButton.onPressed}
该按钮被按下时调用。
{@endtemplate}

### padding

按钮边缘与其子组件之间的内边距。

在标准 Material [TextSelectionToolbar] 中，此内边距取决于按钮在工具栏中的位置。

另请参阅：

- [getPadding]，根据按钮的位置计算标准内边距。
- [ButtonStyle.padding]，此内边距的应用位置。

## 实例方法

### copyWith

```dart
TextSelectionToolbarTextButton copyWith({
  Widget? child,
  VoidCallback? onPressed,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
})
```

返回当前 [TextSelectionToolbarTextButton] 实例的一个副本，并应用指定的覆盖值。
