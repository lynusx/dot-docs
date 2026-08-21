---
title: Dialog
slug: Dialog-class
---

一个 Material Design 对话框。

此对话框组件不对对话框的内容做任何假设。与其直接使用此组件，不如考虑使用实现了特定类型 Material Design 对话框的 [AlertDialog] 或 [SimpleDialog]。

<callout-box>

此示例展示了如何创建 [Dialog] 和 [Dialog.fullscreen] 组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/dialog/dialog.0.dart#body}

</callout-box>

## 约束

Material 3 设计规范建议对话框的最大宽度为 560dp。出于历史原因，Flutter 的 [Dialog] 组件默认不带有此约束。对于面向桌面或 Web 等大屏幕的应用，建议设置 [constraints] 属性。

<callout-box>

此示例展示了使用 Material 3 规范所定义 [BoxConstraints] 的 [Dialog]。

```dart
const Dialog(constraints: BoxConstraints(maxWidth: 560, minHeight: 280));
```

</callout-box>

另请参阅：

- [AlertDialog]，用于带有消息和一些按钮的对话框。
- [SimpleDialog]，用于提供多种选项的对话框。
- [showDialog]，用于实际显示对话框并返回其结果。
- <https://material.io/design/components/dialogs.html>

## 构造函数

### new

```dart
const Dialog({
  super.key,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  Duration insetAnimationDuration = const Duration(milliseconds: 100),
  Curve insetAnimationCurve = Curves.decelerate,
  EdgeInsets? insetPadding,
  Clip? clipBehavior,
  ShapeBorder? shape,
  AlignmentGeometry? alignment,
  Widget? child,
  SemanticsRole semanticsRole = SemanticsRole.dialog,
  BoxConstraints? constraints,
})
```

创建一个对话框。

通常与 [showDialog] 搭配使用。

### fullscreen

```dart
const Dialog.fullscreen({
  super.key,
  Color? backgroundColor,
  Duration insetAnimationDuration = Duration.zero,
  Curve insetAnimationCurve = Curves.decelerate,
  Widget? child,
  SemanticsRole semanticsRole = SemanticsRole.dialog,
})
```

创建一个全屏对话框。

通常与 [showDialog] 搭配使用。

## 实例属性

### alignment

{@template material_ui.dialog.alignment}
[Dialog] 的对齐方式。

如果为 null，则使用 [DialogThemeData.alignment]。如果该值也为 null，默认值为 [Alignment.center]。
{@endtemplate}

### backgroundColor

{@template material_ui.dialog.backgroundColor}
此 [Dialog] 表面的背景颜色。

此属性设置该 [Dialog] 的 [Material] 上的 [Material.color]。

如果为 null，则使用 [DialogThemeData.backgroundColor]。如果该值也为 null，默认值为 [ColorScheme.surfaceContainerHigh]。如果 [ThemeData.useMaterial3] 为 false，默认值在深色主题下为色号 800 的 [Colors.grey]，在浅色主题下为 [Colors.white]。

如果使用 [Dialog.fullscreen]，默认值为 [ColorScheme.surface]。
{@endtemplate}

### child

此组件在组件树中下方的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@template material_ui.dialog.clipBehavior}
控制对话框的内容是否（以及如何）根据给定的 [shape] 进行裁剪。

有关所有可选项及其常见用例的详情，参见枚举 [Clip]。

如果为 null，则使用 [DialogThemeData.clipBehavior]。如果该值也为 null，默认值为 [Clip.none]。
{@endtemplate}

### constraints

{@template material_ui.dialog.constraints}
约束对话框的大小。

如果为 null，则使用 [DialogThemeData.constraints]。如果该值也为 null，默认值为 `const BoxConstraints(minWidth: 280.0)`。
{@endtemplate}

### elevation

{@template material_ui.dialog.elevation}
此 [Dialog] 的 z 坐标。

控制对话框相对父级悬浮的高度。如果 [shadowColor] 非空，高度会以投影的形式呈现；如果 [surfaceTintColor] 非空，高度还会以背景色上的表面色调叠加呈现。

如果为 null，则使用 [DialogThemeData.elevation]；如果该值也为 null，则高度将符合 Material Design 对话框的规范。

另请参阅：

- [Material.elevation]，描述 [elevation] 如何影响投影或表面色调叠加。
- [shadowColor]，用于表示高度的投影颜色。
- [surfaceTintColor]，叠加在背景颜色之上、用于表示高度的颜色。
- <https://m3.material.io/components/dialogs/overview>，对话框的 Material Design 规范。
  {@endtemplate}

### insetAnimationCurve

{@macro cupertino_ui.dialog.insetAnimationCurve}

### insetAnimationDuration

{@macro cupertino_ui.dialog.insetAnimationDuration}

### insetPadding

{@template material_ui.dialog.insetPadding}
在对话框外部添加到 [MediaQueryData.viewInsets] 上的内边距量，用于定义屏幕边缘与对话框之间的最小间距。

默认值为 `EdgeInsets.symmetric(horizontal: 40.0, vertical: 24.0)`。
{@endtemplate}

### semanticsRole

此对话框在辅助技术中所表示的角色。

默认值为 [SemanticsRole.dialog]。

### shadowColor

{@template material_ui.dialog.shadowColor}
用于在对话框的 [Material] 下方绘制投影的颜色，反映对话框的 [elevation]。

如果为 null 且 [ThemeData.useMaterial3] 为 true，则不会渲染投影。

如果为 null 且 [ThemeData.useMaterial3] 为 false，则默认值为 [ThemeData.shadowColor]。

另请参阅：

- [Material.shadowColor]，描述投影的绘制方式。
- [elevation]，影响投影的绘制方式。
- [surfaceTintColor]，可用于通过为背景颜色着色来表示高度。
  {@endtemplate}

### shape

{@template material_ui.dialog.shape}
此对话框边框的形状。

定义对话框的 [Material.shape]。

默认形状为半径 4.0 的 [RoundedRectangleBorder]。
{@endtemplate}

### surfaceTintColor

{@template material_ui.dialog.surfaceTintColor}
作为对话框背景颜色上的表面色调叠加所用的颜色，反映对话框的 [elevation]。

如果 [ThemeData.useMaterial3] 为 false，此属性不起作用。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles) 在其 [ColorScheme] 中引入了一套基于色调的表面（surface）和表面容器（surface container），提供了更高的灵活性。框架的意图是最终从中移除表面色调叠加颜色。

默认值为 [Colors.transparent]。

要禁用此功能，请将 [surfaceTintColor] 设置为 [Colors.transparent]。

另请参阅：

- [Material.surfaceTintColor]，描述表面色调如何应用于对话框的背景颜色。
- [elevation]，影响表面色调的不透明度。
- [shadowColor]，可用于通过投影来表示高度。
  {@endtemplate}
