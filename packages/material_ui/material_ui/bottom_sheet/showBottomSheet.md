---
title: showBottomSheet
slug: showBottomSheet-function
---

```dart
PersistentBottomSheetController showBottomSheet({
  required BuildContext context,
  required WidgetBuilder builder,
  Color? backgroundColor,
  double? elevation,
  ShapeBorder? shape,
  Clip? clipBehavior,
  BoxConstraints? constraints,
  bool? enableDrag,
  bool? showDragHandle,
  AnimationController? transitionAnimationController,
  AnimationStyle? sheetAnimationStyle,
})
```

在最近的 [Scaffold] 祖先中显示一个 Material Design 底部工作表（bottom sheet）。要显示持久性底部工作表，请使用 [Scaffold.bottomSheet]。

返回一个控制器，可用于关闭或以其他方式操纵该底部工作表。

可选参数 [backgroundColor]、[elevation]、[shape]、[clipBehavior]、[constraints] 和 [transitionAnimationController] 可用于自定义持久性底部工作表的外观和行为（详情请参阅 [BottomSheet] 上对应属性的文档）。

[enableDrag] 参数用于指定是否可以上下拖动底部工作表，并通过向下滑动将其关闭。

[sheetAnimationStyle] 参数用于覆盖底部工作表的动画时长和反向动画时长。

如果提供了 [AnimationStyle.duration]，将用它覆盖底层 [BottomSheet.createAnimationController] 中的底部工作表动画时长。

如果提供了 [AnimationStyle.reverseDuration]，将用它覆盖底层 [BottomSheet.createAnimationController] 中的底部工作表反向动画时长。

要禁用底部工作表的动画，请使用 [AnimationStyle.noAnimation]。

<callout-box>

此示例展示了如何使用 [AnimationStyle] 覆盖 [showBottomSheet] 的动画时长和反向动画时长。

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_sheet/show_bottom_sheet.0.dart#body}

</callout-box>

要重新构建底部工作表（例如它是有状态的），请在此方法返回的控制器上调用 [PersistentBottomSheetController.setState]。

新的底部工作表会成为外层 [ModalRoute] 的一条 [LocalHistoryEntry]，并且会在 [Scaffold] 的应用栏上添加一个用于关闭该底部工作表的返回按钮。

要创建一个不作为 [LocalHistoryEntry]、也不在外层 Scaffold 应用栏上添加返回按钮的持久性底部工作表，请使用 [Scaffold.bottomSheet] 构造函数参数。

与其密切相关的是模态底部工作表，它是菜单或对话框的替代方案，会阻止用户与应用的其余部分交互。可以使用 [showModalBottomSheet] 函数创建并显示模态底部工作表。

`context` 参数用于查找该底部工作表所属的 [Scaffold]。它仅在调用此方法时使用。在底部工作表关闭之前，可以安全地将其对应的组件从组件树中移除。

另请参阅：

- [BottomSheet]，会成为 `builder` 返回组件的父组件。
- [showModalBottomSheet]，可用于显示模态底部工作表。
- [Scaffold.of]，了解如何获取 [BuildContext]。
- Material 2 规范：<https://m2.material.io/components/sheets-bottom>。
- Material 3 规范：<https://m3.material.io/components/bottom-sheets/overview>。
- [AnimationStyle]，用于覆盖底部工作表的动画时长和反向动画时长。
