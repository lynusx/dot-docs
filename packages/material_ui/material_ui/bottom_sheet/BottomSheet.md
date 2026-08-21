---
title: BottomSheet
slug: BottomSheet-class
---

一个 Material Design 底部工作表（bottom sheet）。

Material Design 中有两种底部工作表：

- _持久性（Persistent）_。持久性底部工作表用于展示补充应用主要内容的信息。即使用户与应用的其他部分交互，持久性底部工作表也会保持可见。可以使用 [ScaffoldState.showBottomSheet] 函数或指定 [Scaffold.bottomSheet] 构造函数参数来创建并显示持久性底部工作表。

- _模态（Modal）_。模态底部工作表是菜单或对话框的替代方案，会阻止用户与应用的其余部分交互。可以使用 [showModalBottomSheet] 函数创建并显示模态底部工作表。

[BottomSheet] 组件本身很少直接使用。建议改用 [ScaffoldState.showBottomSheet] 或 [Scaffold.bottomSheet] 创建持久性底部工作表，用 [showModalBottomSheet] 创建模态底部工作表。

另请参阅：

- [showBottomSheet] 和 [ScaffoldState.showBottomSheet]，用于显示非模态的"持久性"底部工作表。
- [showModalBottomSheet]，可用于显示模态底部工作表。
- [BottomSheetThemeData]，可用于自定义底部工作表的默认属性值。
- Material 2 规范：<https://m2.material.io/components/sheets-bottom>。
- Material 3 规范：<https://m3.material.io/components/bottom-sheets/overview>。

## 构造函数

### new

```dart
const BottomSheet({
  super.key,
  AnimationController? animationController,
  bool enableDrag = true,
  bool? showDragHandle,
  Color? dragHandleColor,
  Size? dragHandleSize,
  BottomSheetDragStartHandler? onDragStart,
  BottomSheetDragEndHandler? onDragEnd,
  Color? backgroundColor,
  Color? shadowColor,
  double? elevation,
  ShapeBorder? shape,
  Clip? clipBehavior,
  BoxConstraints? constraints,
  required VoidCallback onClosing,
  required WidgetBuilder builder,
})
```

创建一个底部工作表。

通常，底部工作表会隐式创建：持久性底部工作表通过 [ScaffoldState.showBottomSheet] 创建，模态底部工作表通过 [showModalBottomSheet] 创建。

## 静态方法

### createAnimationController

```dart
AnimationController createAnimationController(
  TickerProvider vsync, {
  AnimationStyle? sheetAnimationStyle,
})
```

创建一个适用于 [BottomSheet.animationController] 的 [AnimationController]。

此 API 是为符合 Material 规范的底部工作表动画提供的便利方法。如果需要不同的动画时长，可以提供其他动画控制器。

## 实例属性

### animationController

用于控制底部工作表进入和退出动画的动画控制器。

BottomSheet 组件会操纵该动画的进度，而不仅仅是被动地观察它。

### backgroundColor

底部工作表的背景颜色。

定义底部工作表的 [Material.color]。

默认值为 null，此时回退到 [Material] 的默认值。

### builder

用于构建工作表内容的构建器。

底部工作表会将此构建器生成的组件包装在一个 [Material] 组件中。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

定义底部工作表的 [Material.clipBehavior]。

当底部工作表使用自定义 [shape] 且内容可能超出该形状范围时，可使用此属性启用内容裁剪。例如，一个圆角底部工作表在顶部有一张通栏 [Image]。

如果此属性为 null，则使用 [ThemeData.bottomSheetTheme] 的 [BottomSheetThemeData.clipBehavior]。如果该值也为 null，则行为将是 [Clip.none]。

### constraints

定义 [BottomSheet] 的最小和最大尺寸。

如果为 null，则使用环境 [ThemeData.bottomSheetTheme] 的 [BottomSheetThemeData.constraints]。如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则底部工作表的最大宽度为 640dp。如果 [ThemeData.useMaterial3] 为 false，则底部工作表的尺寸将受其父组件（通常是 [Scaffold]）约束。此时，请考虑在大屏幕上通过设置更小的约束来限制宽度。

如果指定了约束（无论是通过此属性还是主题），底部工作表会对齐到可用空间的底部居中位置。否则，不应用任何对齐方式。

### dragHandleColor

底部工作表拖拽手柄的颜色。

默认值为 [BottomSheetThemeData.dragHandleColor]。如果该值也为 null，则默认值为 [ColorScheme.onSurfaceVariant]。

### dragHandleSize

默认值为 [BottomSheetThemeData.dragHandleSize]。如果该值也为 null，则默认值为 Size(32, 4)。

### elevation

将此 material 相对于其父组件放置的 z 坐标。

它控制 material 下方阴影的大小。

默认值为 0，该值须为非负数。

### enableDrag

如果为 true，则可以上下拖动底部工作表，并通过向下滑动将其关闭。

如果 [showDragHandle] 为 true，则此设置仅适用于拖拽手柄下方的内容，因为拖拽手柄本身始终可拖动。

默认值为 true。

如果此值为 true，则 [animationController] 不能为 null。可使用 [BottomSheet.createAnimationController] 创建一个，或提供另一个 AnimationController。

### onClosing

在底部工作表开始关闭时调用。

即使在此回调被调用后，底部工作表仍可能因某些原因（例如用户交互）而不会关闭。因此，对于同一个底部工作表，此回调可能会被多次调用。

### onDragEnd

当 [enableDrag] 为 true 时，用户停止拖动底部工作表时调用。

通常用于重置底部工作表的动画曲线，使其以非线性方式播放动画。如果底部工作表正在关闭，则会在 [onClosing] 之前调用。

### onDragStart

当 [enableDrag] 为 true 时，用户开始垂直拖动底部工作表时调用。

通常用于更改底部工作表的动画曲线，使其能准确跟踪用户手指的移动。

### shadowColor

工作表下方阴影的颜色。

如果此属性为 null，则使用 [ThemeData.bottomSheetTheme] 的 [BottomSheetThemeData.shadowColor]。如果该值也为 null，则默认值为透明。

另请参阅：

- [elevation]，用于定义工作表下方阴影的大小。
- [shape]，用于定义工作表及其阴影的形状。

### shape

底部工作表的形状。

定义底部工作表的 [Material.shape]。

默认值为 null，此时回退到 [Material] 的默认值。

### showDragHandle

指定是否显示拖拽手柄。

拖拽手柄出现在底部工作表的顶部。默认颜色为不透明度 0.4 的 [ColorScheme.onSurfaceVariant]，可通过 [dragHandleColor] 自定义。默认大小为 `Size(32,4)`，可通过 [dragHandleSize] 自定义。

如果为 null，则使用 [BottomSheetThemeData.showDragHandle] 的值。如果该值也为 null，则默认值为 false。

如果此值为 true，则 [animationController] 不能为 null。可使用 [BottomSheet.createAnimationController] 创建一个，或提供另一个 AnimationController。
