---
title: ButtonStyleButton
slug: ButtonStyleButton-class
---

样式由 [ButtonStyle] 对象定义的按钮所使用的基础 [StatefulWidget] 类。

具体的子类必须重写 [defaultStyleOf] 和 [themeStyleOf]。

另请参阅：

- [ElevatedButton]，一个填充按钮，其 Material 在被按下时会产生高度提升效果。
- [FilledButton]，一个填充按钮，按下时不会产生高度提升效果。
- [FilledButton.tonal]，一种使用次要填充颜色的填充按钮变体。
- [OutlinedButton]，一个带有描边边框、没有填充颜色的按钮。
- [TextButton]，一个没有边框和填充颜色的按钮。
- <https://m3.material.io/components/buttons/overview>，概述了各类 Material Design 按钮类型及其在设计中的使用方式。

## 构造函数

### new

```dart
const ButtonStyleButton({
  super.key,
  required VoidCallback? onPressed,
  required VoidCallback? onLongPress,
  required ValueChanged<bool>? onHover,
  required ValueChanged<bool>? onFocusChange,
  required ButtonStyle? style,
  required FocusNode? focusNode,
  required bool autofocus,
  required Clip? clipBehavior,
  MaterialStatesController? statesController,
  bool? isSemanticButton = true,
  IconAlignment? iconAlignment,
  String? tooltip,
  required Widget? child,
})
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 静态方法

### allOrNull

```dart
WidgetStateProperty<T>? allOrNull(T? value)
```

如果 [value] 为空则返回 null，否则返回 `WidgetStatePropertyAll<T>(value)`。

这是一个供子类使用的便捷方法。

### defaultColor

```dart
WidgetStateProperty<Color?>? defaultColor(
  Color? enabled,
  Color? disabled,
)
```

如果 [enabled] 和 [disabled] 均为空则返回 null。否则返回一个 [WidgetStateProperty]，当 [WidgetState.disabled] 处于激活状态时解析为 [disabled]，其他情况下解析为 [enabled]。

这是一个供子类使用的便捷方法。

### scaledPadding

```dart
EdgeInsetsGeometry scaledPadding(
  EdgeInsetsGeometry geometry1x,
  EdgeInsetsGeometry geometry2x,
  EdgeInsetsGeometry geometry3x,
  double fontSizeMultiplier,
)
```

框架内子类使用的一个便捷方法，根据 [fontSizeMultiplier] 参数返回一个插值：

- 0 - 1：[geometry1x]
- 1 - 2：lerp([geometry1x]、[geometry2x]、[fontSizeMultiplier] - 1)
- 2 - 3：lerp([geometry2x]、[geometry3x]、[fontSizeMultiplier] - 2)
- 其他情况：[geometry3x]

当系统文字缩放设置发生变化时，框架使用此方法估算带有文本标签的按钮应使用的默认内边距。通常会为此方法提供针对不同系统文字缩放值、经过实测调整后的 [geometry1x]、[geometry2x]、[geometry3x] 值，此时未缩放的字号设为 14.0（即 [TextTheme.labelLarge] 的默认值）。

由于历史原因，`fontSizeMultiplier` 参数是 [ButtonStyle] 中指定的默认字号，经环境字号缩放器缩放后，再除以 14.0（按钮中使用的默认字号）所得的值。

## 实例属性

### autofocus

{@macro flutter.widgets.Focus.autofocus}

### child

通常是按钮的标签。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认为 [Clip.none]，除非指定了 [ButtonStyle.backgroundBuilder] 或 [ButtonStyle.foregroundBuilder]。在这些情况下，默认值为 [Clip.antiAlias]。

### enabled

no setter
按钮是启用还是禁用。

按钮默认是禁用的。要启用按钮，需将其 [onPressed] 或 [onLongPress] 属性设置为非空值。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### iconAlignment

{@macro material_ui.ButtonStyle.iconAlignment}

### isSemanticButton

确定此子树是否表示一个按钮。

如果为空，屏幕阅读器在此组件获得焦点时不会读出"button"。这在遍历菜单系统时，对 [MenuItemButton] 和 [SubmenuButton] 很有用。

默认为 true。

### onFocusChange

焦点发生变化时调用的处理程序。

当此组件的节点获得焦点时，以 true 调用；失去焦点时，以 false 调用。

### onHover

指针进入或离开按钮响应区域时调用。

如果指针进入了此部分 material，传给回调的值为 true；如果指针离开了此部分 material，则为 false。

### onLongPress

按钮被长按时调用。

如果此回调和 [onPressed] 均为空，按钮将被禁用。

另请参阅：

- [enabled]，按钮启用时为 true。

### onPressed

按钮被点击或以其他方式激活时调用。

如果此回调和 [onLongPress] 均为空，按钮将被禁用。

另请参阅：

- [enabled]，按钮启用时为 true。

### statesController

{@macro material_ui.inkwell.statesController}

### style

自定义此按钮的外观。

此样式中非空的属性会覆盖 [themeStyleOf] 和 [defaultStyleOf] 中对应的属性。解析为非空值的 [WidgetStateProperty] 同样会覆盖 [themeStyleOf] 和 [defaultStyleOf] 中对应的 [WidgetStateProperty]。

默认为空。

### tooltip

描述按下或悬停在按钮上时将发生的操作的文本。

当用户长按或悬停在按钮上时，此文本会以工具提示（tooltip）的形式显示。此字符串也用于无障碍访问。

如果为空，按钮将不显示工具提示。

## 实例方法

### defaultStyleOf

```dart
ButtonStyle defaultStyleOf(BuildContext context)
```

返回一个 [ButtonStyle]，它主要基于 [Theme] 的 [ThemeData.textTheme] 和 [ThemeData.colorScheme]，但大多数值都已填充（非空）。

返回的样式可以被 [style] 参数覆盖，也可以被 [themeStyleOf] 返回的样式覆盖——某些按钮特定的主题（如 [TextButtonTheme] 或 [ElevatedButtonTheme]）会重写 [themeStyleOf]。例如，[TextButton] 子类的默认样式可以通过其 [TextButton.style] 构造函数参数覆盖，也可以通过 [TextButtonTheme] 覆盖。

具体的按钮子类应返回一个非空属性尽可能多的 [ButtonStyle]，且其中所有非空的 [WidgetStateProperty] 属性都应解析为非空值。

## 可以为空的属性

有些属性（如 [ButtonStyle.fixedSize]）如果被设置，会覆盖同一个 [ButtonStyle] 中的其他值，因此允许为空。以下是此函数返回的 [ButtonStyle] 中允许为空的属性汇总，以及原因：

- [ButtonStyle.fixedSize]，因为它会覆盖同一个 [ButtonStyle] 中的其他值，例如 [ButtonStyle.maximumSize]。
- [ButtonStyle.side]，因为对于没有边框的按钮，null 是一个有效值。不过 [OutlinedButton] 会为此返回一个非空的默认值。
- [ButtonStyle.backgroundBuilder] 和 [ButtonStyle.foregroundBuilder]，因为它们会覆盖同一个 [ButtonStyle] 中的 [ButtonStyle.foregroundColor] 和 [ButtonStyle.backgroundColor]。

另请参阅：

- [themeStyleOf]，返回此按钮所属组件主题的 ButtonStyle。

### themeStyleOf

```dart
ButtonStyle? themeStyleOf(BuildContext context)
```

返回属于按钮所属组件主题的 ButtonStyle。

返回的样式可以被 [style] 参数覆盖。

具体的按钮子类应返回最近的、特定于该子类的继承主题所对应的 ButtonStyle；如果不存在这样的主题，则返回整体 [Theme] 中的相应值。

另请参阅：

- [defaultStyleOf]，返回此按钮的默认 [ButtonStyle]。
</content>
