---
title: PopupMenuItem
slug: PopupMenuItem-class
---

Material Design 弹出菜单中的一个菜单项。

要显示弹出菜单，请使用 [showMenu] 函数。要创建一个可以显示弹出菜单的按钮，可以考虑使用 [PopupMenuButton]。

要在弹出菜单项旁边显示对勾标记，可以考虑使用 [CheckedPopupMenuItem]。

通常 [PopupMenuItem] 的 [child] 是一个 [Text] 组件。带图标的更精细菜单可以使用 [ListTile]。默认情况下，[PopupMenuItem] 高 [kMinInteractiveDimension] 像素。如果使用高度不同的组件，必须在 [height] 属性中指定该高度。

<callout-box>

这里，一个 [Text] 组件被用作弹出菜单项。此处未展示的 `Menu` 类型是一个枚举。

```dart
const PopupMenuItem<Menu>(
  value: Menu.itemOne,
  child: Text('Item 1'),
)
```

</callout-box>

有关如何在完整菜单中使用此示例，请参阅 [PopupMenuButton] 中的示例；有关如何让 [child] 插槽中使用 [Text] 组件的 [PopupMenuItem] 的文本，与 [CheckedPopupMenuItem]，或 [child] 插槽中使用 [ListTile] 的 [PopupMenuItem] 的文本保持对齐，请参阅 [CheckedPopupMenuItem] 中的示例。

另请参阅：

- [PopupMenuDivider]，可用于在各菜单项之间进行分隔。
- [CheckedPopupMenuItem]，带对勾标记的 [PopupMenuItem] 变体。
- [showMenu]，在给定位置动态显示弹出菜单的方法。
- [PopupMenuButton]，点击后会自动显示菜单的 [IconButton]。

## 构造函数

### new

```dart
const PopupMenuItem({
  super.key,
  T? value,
  VoidCallback? onTap,
  bool enabled = true,
  double height = kMinInteractiveDimension,
  EdgeInsets? padding,
  TextStyle? textStyle,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  MouseCursor? mouseCursor,
  required Widget? child,
})
```

为弹出菜单创建一个菜单项。

默认情况下，该菜单项处于 [enabled] 状态。

## 实例属性

### child

此组件在组件树中下方的子组件。

通常为单行 [ListTile]（用于带图标的菜单）或 [Text]。系统会为子组件提供合适的 [DefaultTextStyle] 作用域。无论哪种情况，文本都应足够短，以避免换行。

### enabled

用户是否可以选择此菜单项。

默认为 true。如果为 false，该菜单项将不会响应触摸操作。

### height

override
菜单项的最小高度。

默认为 [kMinInteractiveDimension] 像素。

### labelTextStyle

弹出菜单项的标签样式。

当 [ThemeData.useMaterial3] 为 true 时，此属性用于设置弹出菜单项的文字样式。

如果此属性为 null，则使用 [PopupMenuThemeData.labelTextStyle]。如果 [PopupMenuThemeData.labelTextStyle] 也为 null，则使用 [TextTheme.labelLarge]：菜单项启用时使用 [ColorScheme.onSurface] 颜色，禁用时使用不透明度为 0.38 的 [ColorScheme.onSurface] 颜色。

### mouseCursor

{@template material_ui.popupmenu.mouseCursor}
鼠标指针进入或悬停在此组件上时的光标样式。

如果 [mouseCursor] 是 [WidgetStateMouseCursor]，则会针对以下 [WidgetState] 使用 [WidgetStateProperty.resolve]：

- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。
  {@endtemplate}

如果为 null，则使用 [PopupMenuThemeData.mouseCursor] 的值。如果该值也为 null，则使用 [WidgetStateMouseCursor.adaptiveClickable]。

### onTap

点击菜单项时调用。

### padding

菜单项的内边距。

[height] 属性可能会与所应用的内边距相互影响。例如，如果提供的 [height] 大于内边距与 [child] 高度之和，则内边距的效果将不可见。

如果此值为 null 且 [ThemeData.useMaterial3] 为 true，两侧的水平内边距默认为 12.0。

如果此值为 null 且 [ThemeData.useMaterial3] 为 false，两侧的水平内边距默认为 16.0。

### textStyle

弹出菜单项的文字样式。

如果此属性为 null，则使用 [PopupMenuThemeData.textStyle]。如果 [PopupMenuThemeData.textStyle] 也为 null，则使用 [ThemeData.textTheme] 的 [TextTheme.titleMedium]。

### value

如果选中此条目，[showMenu] 将返回的值。
