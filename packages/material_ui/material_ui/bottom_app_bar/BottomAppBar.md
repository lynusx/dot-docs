---
title: BottomAppBar
slug: BottomAppBar-class
---

一个通常与 [Scaffold.bottomNavigationBar] 一起使用的容器。

通常与 [Scaffold] 和 [FloatingActionButton] 一起使用。

<callout-box>

```dart
Scaffold(
  bottomNavigationBar: BottomAppBar(
    color: Colors.white,
    child: bottomAppBarContents,
  ),
  floatingActionButton: const FloatingActionButton(onPressed: null),
)
```

</callout-box>

<callout-box>

此示例展示了 [BottomAppBar]，可通过 [BottomAppBar.shape] 属性将其配置为带有一个缺口。示例中还包含一个可选的 [FloatingActionButton]，用于展示各种 [FloatingActionButtonLocation] 相对于 [BottomAppBar] 的位置。

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_app_bar/bottom_app_bar.1.dart#body}

</callout-box>

<callout-box>

此示例展示了具有预期外观和行为的 Material 3 版 [BottomAppBar]。

示例中还包含一个可选的 [FloatingActionButton]，用于展示 [FloatingActionButtonLocation.endContained]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_app_bar/bottom_app_bar.2.dart#body}

</callout-box>

另请参阅：

- [NotchedShape]，为带缺口的 [BottomAppBar] 计算缺口。
- [FloatingActionButton]，[BottomAppBar] 会为其开出缺口。
- [AppBar]，用于在屏幕顶部显示的工具栏。

## 构造函数

### new

```dart
const BottomAppBar({
  super.key,
  Color? color,
  double? elevation,
  NotchedShape? shape,
  Clip clipBehavior = Clip.none,
  double notchMargin = 4.0,
  Widget? child,
  EdgeInsetsGeometry? padding,
  Color? surfaceTintColor,
  Color? shadowColor,
  double? height,
})
```

创建一个底部应用栏。

[clipBehavior] 参数默认值为 [Clip.none]。此外，[elevation] 必须为非负数。

如果 [color]、[elevation] 或 [shape] 为空，则使用其 [BottomAppBarThemeData] 值。如果对应的 [BottomAppBarThemeData] 属性也为空，则使用该属性文档中指定的默认值。

## 实例属性

### child

此组件在组件树中的下级组件。

{@macro flutter.widgets.ProxyWidget.child}

通常子组件是一个 [Row]，其第一个子组件是带有 [Icons.menu] 图标的 [IconButton]。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.none]。

### color

底部应用栏的背景颜色。

如果此属性为空，则使用环境中的 [BottomAppBarThemeData.color]。如果该值也为空且 [ThemeData.useMaterial3] 为 true，则默认值为 [ColorScheme.surface]；如果 [ThemeData.useMaterial3] 为 false，则默认值在深色主题下为 `Color(0xFF424242)`，在浅色主题下为 [Colors.white]。

### elevation

此底部应用栏相对于其父组件所处的 z 坐标。

它控制底部应用栏下方阴影的大小。该值为非负数。

如果此属性为空，则使用环境中的 [BottomAppBarThemeData.elevation]。如果该值也为空，则 [ThemeData.useMaterial3] 为 true 时默认值为 3，否则为 8。

### height

用于指示 [BottomAppBar] 高度的 double 值。

如果为空，则默认值为相对于内容的最小高度，除非 [ThemeData.useMaterial3] 为 true，此时默认值为 80.0。

### notchMargin

[FloatingActionButton] 与 [BottomAppBar] 缺口之间的间距。

如果 [shape] 为空，则不使用此项。

### padding

在 [BottomAppBar] 边界内围绕子组件的空间大小。

在 Material 3 中，padding 默认值为 `EdgeInsets.symmetric(vertical: 12.0, horizontal: 16.0)`，否则默认值为 EdgeInsets.zero。

### shadowColor

应用栏下方阴影的颜色。

如果此属性为空，则使用环境中的 [BottomAppBarThemeData.shadowColor]。如果该值也为空，则默认值在 Material 2 中为完全不透明的黑色，在 Material 3 中为透明。

另请参阅：

- [elevation]，定义应用栏下方阴影的大小。
- [shape]，定义应用栏及其阴影的形状。

### shape

为悬浮操作按钮开出的缺口。

如果此属性为空，则使用环境中的 [BottomAppBarThemeData.shape]。如果该值也为空，则形状为没有缺口的矩形。

### surfaceTintColor

Material 3 表面色调（surface-tint）高度效果的自定义颜色。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles) 在其 [ColorScheme] 中引入了一套基于色调的表面（surface）和表面容器（surface container），提供了更高的灵活性。框架的目标是最终从中移除表面色调颜色。

如果此属性为空，则使用环境中的 [BottomAppBarThemeData.surfaceTintColor]。如果该值也为空，则默认值为 [Colors.transparent]。

如果 [ThemeData.useMaterial3] 为 false，则忽略此项。

有关此叠加效果如何应用的更多详情，请参阅 [Material.surfaceTintColor]。
