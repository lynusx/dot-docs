---
title: CheckboxThemeData
slug: CheckboxThemeData-class
---

为后代 [Checkbox] 组件定义默认属性值。

后代组件通过 [CheckboxTheme.of] 获取当前的 [CheckboxThemeData] 对象。可以使用 [CheckboxThemeData.copyWith] 自定义 [CheckboxThemeData] 实例。

通常通过 [ThemeData.checkboxTheme] 将 [CheckboxThemeData] 指定为整体 [Theme] 的一部分。

[CheckboxThemeData] 的所有属性默认都是 `null`。为 null 时，如果 [ThemeData] 中存在相应的值，[Checkbox] 会使用这些值，否则会根据整体 [Theme] 的 colorScheme 提供自己的默认值。详见各个 [Checkbox] 属性的说明。

另请参阅：

- [ThemeData]：描述应用整体主题信息。

## 构造函数

### new

```dart
const CheckboxThemeData({
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? fillColor,
  WidgetStateProperty<Color?>? checkColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  OutlinedBorder? shape,
  BorderSide? side,
})
```

创建一个可用于 [ThemeData.checkboxTheme] 的主题。

## 静态方法

### lerp

```dart
CheckboxThemeData lerp(
  CheckboxThemeData? a,
  CheckboxThemeData? b,
  double t,
)
```

在两个 [CheckboxThemeData] 之间做线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### checkColor

{@macro material_ui.checkbox.checkColor}

在以下状态下解析：

- [WidgetState.selected]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
- [WidgetState.disabled]。

如果指定，会覆盖 [Checkbox.checkColor] 的默认值。

### fillColor

{@macro material_ui.checkbox.fillColor}

如果指定，会覆盖 [Checkbox.fillColor] 的默认值。

### materialTapTargetSize

{@macro material_ui.checkbox.materialTapTargetSize}

如果指定，会覆盖 [Checkbox.materialTapTargetSize] 的默认值。

### mouseCursor

{@macro material_ui.checkbox.mouseCursor}

如果指定，会覆盖 [Checkbox.mouseCursor] 的默认值。

### overlayColor

{@macro material_ui.checkbox.overlayColor}

如果指定，会覆盖 [Checkbox.overlayColor] 的默认值。

### shape

{@macro material_ui.checkbox.shape}

如果指定，会覆盖 [Checkbox.shape] 的默认值。

### side

{@macro material_ui.checkbox.side}

如果指定，会覆盖 [Checkbox.side] 的默认值。

### splashRadius

{@macro material_ui.checkbox.splashRadius}

如果指定，会覆盖 [Checkbox.splashRadius] 的默认值。

### visualDensity

{@macro material_ui.checkbox.visualDensity}

如果指定，会覆盖 [Checkbox.visualDensity] 的默认值。

## 实例方法

### copyWith

```dart
CheckboxThemeData copyWith({
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? fillColor,
  WidgetStateProperty<Color?>? checkColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  OutlinedBorder? shape,
  BorderSide? side,
})
```

创建此对象的一份副本，并用给定字段的新值替换原值。
</content>
