---
title: showModalBottomSheet
slug: showModalBottomSheet-function
---

```dart
Future<T?> showModalBottomSheet({
  required BuildContext context,
  required WidgetBuilder builder,
  Color? backgroundColor,
  String? barrierLabel,
  double? elevation,
  ShapeBorder? shape,
  Clip? clipBehavior,
  BoxConstraints? constraints,
  Color? barrierColor,
  bool isScrollControlled = false,
  double scrollControlDisabledMaxHeightRatio =
      _kDefaultScrollControlDisabledMaxHeightRatio,
  bool useRootNavigator = false,
  bool isDismissible = true,
  bool enableDrag = true,
  bool? showDragHandle,
  bool useSafeArea = false,
  RouteSettings? routeSettings,
  AnimationController? transitionAnimationController,
  Offset? anchorPoint,
  AnimationStyle? sheetAnimationStyle,
  bool? requestFocus,
})
```

显示一个模态 Material Design 底部工作表（bottom sheet）。

{@macro material_ui.ModalBottomSheetRoute}

{@macro flutter.widgets.RawDialogRoute}

`context` 参数用于查找该底部工作表所属的 [Navigator] 和 [Theme]。它仅在调用此方法时使用。在底部工作表关闭之前，可以安全地将其对应的组件从组件树中移除。

当 `useRootNavigator` 设为 `true` 时，可确保使用根导航器显示 [BottomSheet]。当调用方位于另一个 [Navigator] 内部、但模态 [BottomSheet] 需要显示在所有其他内容之上时，此参数非常有用。

返回一个 `Future`，当模态底部工作表关闭时，该 Future 会解析为传给 [Navigator.pop] 的值（如果有）。

`barrierLabel` 参数可用于设置自定义遮罩层标签。如果未设置，默认使用 context 的 [MaterialLocalizations.modalBarrierDismissLabel]。

<callout-box>

此示例演示了如何使用 [showModalBottomSheet] 显示一个底部工作表，当用户点击按钮时会遮盖其后方的内容。它还演示了当用户点击底部工作表内部的按钮时，如何使用 [Navigator] 关闭该底部工作表。

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_sheet/show_modal_bottom_sheet.0.dart#body}

</callout-box>

<callout-box>

此示例展示了 [showModalBottomSheet] 的创建方式，具体说明请参阅：https://m3.material.io/components/bottom-sheets/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_sheet/show_modal_bottom_sheet.1.dart#body}

</callout-box>

[sheetAnimationStyle] 参数用于覆盖模态底部工作表的动画时长和反向动画时长。

[requestFocus] 参数用于指定底部工作表在显示时是否应请求焦点。
{@macro flutter.widgets.navigator.Route.requestFocus}

如果提供了 [AnimationStyle.duration]，将用它覆盖底层 [BottomSheet.createAnimationController] 中的模态底部工作表动画时长。

如果提供了 [AnimationStyle.reverseDuration]，将用它覆盖底层 [BottomSheet.createAnimationController] 中的模态底部工作表反向动画时长。

要禁用底部工作表的动画，请使用 [AnimationStyle.noAnimation]。

<callout-box>

此示例展示了如何使用 [AnimationStyle] 覆盖 [showModalBottomSheet] 的动画时长和反向动画时长。

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_sheet/show_modal_bottom_sheet.2.dart#body}

</callout-box>

另请参阅：

- [BottomSheet]，会成为传入 [showModalBottomSheet] 的 `builder` 参数所返回组件的父组件。
- [showBottomSheet] 和 [ScaffoldState.showBottomSheet]，用于显示非模态底部工作表。
- [DraggableScrollableSheet]，创建一个先增长、达到最大尺寸后再变为可滚动的底部工作表。
- [DisplayFeatureSubScreen]，详细说明了 [DisplayFeature] 如何将屏幕拆分为多个子屏幕。
- Material 2 规范：<https://m2.material.io/components/sheets-bottom>。
- Material 3 规范：<https://m3.material.io/components/bottom-sheets/overview>。
- [AnimationStyle]，用于覆盖模态底部工作表的动画时长和反向动画时长。
