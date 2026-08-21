---
title: ModalBottomSheetRoute
slug: ModalBottomSheetRoute-class
---

一个表示 Material Design 模态底部工作表（bottom sheet）的路由。

{@template material_ui.ModalBottomSheetRoute}
模态底部工作表是菜单或对话框的替代方案，会阻止用户与应用的其余部分交互。

与其密切相关的是持久性底部工作表，它用于展示补充应用主要内容的信息，且不会阻止用户与应用交互。可以使用 [showBottomSheet] 函数或 [ScaffoldState.showBottomSheet] 方法创建并显示持久性底部工作表。

[isScrollControlled] 参数用于指定此路由所对应的底部工作表是否使用 [DraggableScrollableSheet]。如果此底部工作表包含可滚动的子组件（例如 [ListView] 或 [GridView]），建议将此参数设为 true，使底部工作表可拖动。

[isDismissible] 参数用于指定用户点击遮罩层时，底部工作表是否会被关闭。

[enableDrag] 参数用于指定是否可以上下拖动底部工作表，并通过向下滑动将其关闭。

[useSafeArea] 参数用于指定工作表是否会避开顶部、左侧和右侧的系统侵入区域。如果为 false，则不会添加 [SafeArea]；并且会对顶部应用 [MediaQuery.removePadding]，这样底部工作表内部的 [SafeArea] 同样无法避开顶部的系统侵入区域。默认值为 false。

可选参数 [backgroundColor]、[elevation]、[shape]、[clipBehavior]、[constraints] 和 [transitionAnimationController] 可用于自定义模态底部工作表的外观和行为（详情请参阅 [BottomSheet] 上对应属性的文档）。

[transitionAnimationController] 用于控制底部工作表进入和退出的动画。当不再需要该控制器时，由其所有者负责调用 [AnimationController.dispose]。

可选参数 `settings` 用于设置模态底部工作表的 [RouteSettings]。当用户希望在 [NavigatorObserver] 中观察 [PopupRoute] 时，此参数尤其有用。
{@endtemplate}

{@macro flutter.widgets.RawDialogRoute}

另请参阅：

- [showModalBottomSheet]，用于显示 ModalBottomSheetRoute 的方式。
- [BottomSheet]，会成为传入 [showModalBottomSheet] 的 `builder` 参数所返回组件的父组件。
- [showBottomSheet] 和 [ScaffoldState.showBottomSheet]，用于显示非模态底部工作表。
- [DraggableScrollableSheet]，创建一个先增长、达到最大尺寸后再变为可滚动的底部工作表。
- [DisplayFeatureSubScreen]，详细说明了 [DisplayFeature] 如何将屏幕拆分为多个子屏幕。
- Material 2 规范：<https://m2.material.io/components/sheets-bottom>。
- Material 3 规范：<https://m3.material.io/components/bottom-sheets/overview>。

## 构造函数

### new

```dart
ModalBottomSheetRoute({
  required WidgetBuilder builder,
  CapturedThemes? capturedThemes,
  String? barrierLabel,
  String? barrierOnTapHint,
  Color? backgroundColor,
  double? elevation,
  ShapeBorder? shape,
  Clip? clipBehavior,
  BoxConstraints? constraints,
  Color? modalBarrierColor,
  bool isDismissible = true,
  bool enableDrag = true,
  bool? showDragHandle,
  required bool isScrollControlled,
  double scrollControlDisabledMaxHeightRatio =
      _kDefaultScrollControlDisabledMaxHeightRatio,
  super.settings,
  super.requestFocus,
  AnimationController? transitionAnimationController,
  Offset? anchorPoint,
  bool useSafeArea = false,
  AnimationStyle? sheetAnimationStyle,
})
```

一个模态底部工作表路由。

## 实例属性

### anchorPoint

{@macro flutter.widgets.DisplayFeatureSubScreen.anchorPoint}

### backgroundColor

底部工作表的背景颜色。

定义底部工作表的 [Material.color]。

如果未提供此属性，则回退到 [Material] 的默认值。

### barrierOnTapHint

{@template material_ui.ModalBottomSheetRoute.barrierOnTapHint}
用于告知用户点击该组件后会发生什么的语义提示文字。以"Double tap to ..."的格式播报。

如果此字段为 null，则使用默认提示，播报内容为"Double tap to activate"。
{@endtemplate}

另请参阅：

- [barrierDismissible]，用于控制点击遮罩层时的行为。
- [ModalBarrier]，当其具有 onTap 操作时，会使用此字段作为 onTapHint。

### builder

用于构建工作表内容的构建器。

底部工作表会将此构建器生成的组件包装在一个 [Material] 组件中。

### capturedThemes

存储包裹在底部工作表周围的一系列已捕获的 [InheritedTheme]。

当通过 [Navigator.push] 及其相关方法创建 [ModalBottomSheetRoute] 时，请考虑设置此属性。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

定义底部工作表的 [Material.clipBehavior]。

当底部工作表使用自定义 [shape] 且内容可能超出该形状范围时，可使用此属性启用内容裁剪。例如，一个圆角底部工作表在顶部有一张通栏 [Image]。

如果此属性为 null，则使用 [ThemeData.bottomSheetTheme] 的 [BottomSheetThemeData.clipBehavior]。如果该值也为 null，则默认行为为 [Clip.none]。

### constraints

定义 [BottomSheet] 的最小和最大尺寸。

如果为 null，则使用环境 [ThemeData.bottomSheetTheme] 的 [BottomSheetThemeData.constraints]。如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则底部工作表的最大宽度为 640dp。如果 [ThemeData.useMaterial3] 为 false，则底部工作表的尺寸将受其父组件（通常是 [Scaffold]）约束。此时，请考虑在大屏幕上通过设置更小的约束来限制宽度。

如果指定了约束（无论是通过此属性还是主题），底部工作表会对齐到可用空间的底部居中位置。否则，不应用任何对齐方式。

### elevation

将此 material 相对于其父组件放置的 z 坐标。

它控制 material 下方阴影的大小。

默认值为 0，不能为负数。

### enableDrag

指定是否可以上下拖动底部工作表，并通过向下滑动将其关闭。

如果为 true，则可以上下拖动底部工作表，并通过向下滑动将其关闭。

如果 showDragHandle 为 true，则此设置仅适用于拖拽手柄下方的内容。

默认值为 true。

### isDismissible

指定用户点击遮罩层时，底部工作表是否会被关闭。

如果为 true，用户点击遮罩层时底部工作表会被关闭。

默认值为 true。

### isScrollControlled

指定此路由所对应的底部工作表是否使用 [DraggableScrollableSheet]。

如果此底部工作表包含可滚动的子组件（例如 [ListView] 或 [GridView]），建议将此参数设为 true，使底部工作表可拖动。

### modalBarrierColor

指定用于让底部工作表下方内容变暗的模态遮罩层颜色。

如果未提供，默认值为 `Colors.black54`。

### scrollControlDisabledMaxHeightRatio

当 [isScrollControlled] 设为 false 时，底部工作表的最大高度约束比例；当 [isScrollControlled] 设为 true 时，不会应用任何比例。

默认值为 9 / 16。

### shape

底部工作表的形状。

定义底部工作表的 [Material.shape]。

如果未提供此属性，则回退到 [Material] 的默认值。

### sheetAnimationStyle

用于覆盖模态底部工作表的动画时长和反向动画时长。

如果提供了 [AnimationStyle.duration]，将用它覆盖底层 [BottomSheet.createAnimationController] 中的模态底部工作表动画时长。

如果提供了 [AnimationStyle.reverseDuration]，将用它覆盖底层 [BottomSheet.createAnimationController] 中的模态底部工作表反向动画时长。

要禁用模态底部工作表的动画，请使用 [AnimationStyle.noAnimation]。

### showDragHandle

指定是否显示拖拽手柄。

拖拽手柄出现在底部工作表的顶部。默认颜色为不透明度 0.4 的 [ColorScheme.onSurfaceVariant]，可通过 dragHandleColor 自定义。默认大小为 `Size(32,4)`，可通过 dragHandleSize 自定义。

如果为 null，则使用 [BottomSheetThemeData.showDragHandle] 的值。如果该值也为 null，则默认值为 false。

### transitionAnimationController

用于控制底部工作表进入和退出动画的动画控制器。

BottomSheet 组件会操纵该动画的进度，而不仅仅是被动地观察它。

### useSafeArea

是否避开顶部、左侧和右侧的系统侵入区域。

如果为 true，会插入一个 [SafeArea]，使底部工作表远离屏幕顶部、左侧和右侧的系统侵入区域。

如果为 false，底部工作表会延伸穿过屏幕顶部、左侧和右侧的任何系统侵入区域。

如果为 false，还会使用 [MediaQuery.removePadding] 移除顶部内边距，这样底部工作表内部的 [SafeArea] 组件在顶部边缘将不起作用。如果不希望出现这种情况，请考虑将 [useSafeArea] 设为 true。或者，将 [SafeArea] 包裹在一个 [MediaQuery] 中，重新声明来自 [builder] 外部环境的 [MediaQueryData]。

无论哪种情况，底部工作表都会一直延伸到屏幕底部，包括任何系统侵入区域。

默认值为 false。
