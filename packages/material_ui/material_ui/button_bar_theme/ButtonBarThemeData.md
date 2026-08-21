---
title: ButtonBarThemeData
slug: ButtonBarThemeData-class
---

定义 [ButtonBar] 组件的视觉属性。

由 [ButtonBarTheme] 用于控制组件子树中 [ButtonBar] 实例的视觉属性。

要获取此配置，可使用 [ButtonBarTheme.of] 访问当前 [BuildContext] 最近的祖先 [ButtonBarTheme]。

另请参阅：

- [ButtonBarTheme]，一个将主题向下传播到其子树的 [InheritedWidget]。
- [ButtonBar]，它使用此配置来设置自身及其子按钮组件的样式。

## 构造函数

### new

```dart
const ButtonBarThemeData({
  MainAxisAlignment? alignment,
  MainAxisSize? mainAxisSize,
  ButtonTextTheme? buttonTextTheme,
  double? buttonMinWidth,
  double? buttonHeight,
  EdgeInsetsGeometry? buttonPadding,
  bool? buttonAlignedDropdown,
  ButtonBarLayoutBehavior? layoutBehavior,
  VerticalDirection? overflowDirection,
})
```

构造一组用于配置 [ButtonBar] 组件的属性。

如果 [buttonMinWidth] 和 [buttonHeight] 不为 null，则它们必须为非负数。

## 静态方法

### lerp

```dart
ButtonBarThemeData? lerp(
  ButtonBarThemeData? a,
  ButtonBarThemeData? b,
  double t,
)
```

在两个按钮栏主题之间进行线性插值。

如果两个参数都为 null，则返回 null。

{@macro dart.ui.shadow.lerp}

## 实例属性

### alignment

子组件应如何沿水平轴放置。

### buttonAlignedDropdown

如果为 true，则 [DropdownButton] 菜单的宽度将与 [ButtonBar] 按钮的宽度一致。

如果为 false，则下拉菜单的宽度会比其按钮宽。无论哪种情况，下拉按钮都会将菜单值的前缘与菜单项所显示值的前缘对齐。

这会覆盖 [ButtonBar] 中所包含按钮周围的 [ButtonThemeData.alignedDropdown] 设置。

此属性仅影响 [ButtonBar] 中包含的 [DropdownButton] 及其菜单。

### buttonHeight

[ButtonBar] 按钮的最小高度。

这会覆盖 [ButtonBar] 中所包含按钮周围的 [ButtonThemeData.height] 设置。

### buttonMinWidth

[ButtonBar] 按钮的最小宽度。

这会覆盖 [ButtonBar] 中所包含按钮周围的 [ButtonThemeData.minWidth] 设置。

分配给按钮子组件的实际水平空间，至少为该值减去主题的水平 [ButtonThemeData.padding]。

### buttonPadding

[ButtonBar] 按钮子组件（通常是按钮标签）的内边距。

这会覆盖 [ButtonBar] 中所包含按钮周围的 [ButtonThemeData.padding] 设置。

### buttonTextTheme

定义 [ButtonBar] 按钮的基础颜色，以及按钮最小尺寸、内部内边距和形状的默认值。

这会覆盖 [ButtonBar] 中所包含按钮周围的 [ButtonThemeData.textTheme] 设置。

尽管名字如此，此属性并非 [TextTheme]，它的值并不是一组 [TextStyle]。

### layoutBehavior

定义 [ButtonBar] 是应按最小尺寸约束调整大小，还是按内边距调整大小。

### mainAxisSize

有多少水平空间可用。参见 [Row.mainAxisSize]。

### overflowDirection

定义 [ButtonBar] 的子组件在溢出时的纵向排列方向。

如果 [ButtonBar] 的子组件无法容纳在单行中，则它们会排列成一列。如果此属性设置为 [VerticalDirection.down]，则第一个操作项位于列的顶部，因为它从顶部"开始"、在底部"结束"。反之，如果此属性设置为 [VerticalDirection.up]，则第一个操作项位于列的底部，因为它从底部"开始"、在顶部"结束"。

## 实例方法

### copyWith

```dart
ButtonBarThemeData copyWith({
  MainAxisAlignment? alignment,
  MainAxisSize? mainAxisSize,
  ButtonTextTheme? buttonTextTheme,
  double? buttonMinWidth,
  double? buttonHeight,
  EdgeInsetsGeometry? buttonPadding,
  bool? buttonAlignedDropdown,
  ButtonBarLayoutBehavior? layoutBehavior,
  VerticalDirection? overflowDirection,
})
```

创建此对象的副本，并用给定的字段值替换原有值。
