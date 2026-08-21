---
title: ScaffoldState
slug: ScaffoldState-class
---

[Scaffold] 的 state。

可以显示 [BottomSheet]。使用 [Scaffold.of] 从当前 [BuildContext] 获取 [ScaffoldState]。

## 实例属性

### appBarMaxHeight

无设置器
[Scaffold.appBar] 使用的最大高度。

此值基于 appBar 的首选高度加上顶部内边距。

### hasAppBar

无设置器
此 Scaffold 是否拥有非空的 [Scaffold.appBar]。

### hasDrawer

无设置器
此 Scaffold 是否拥有非空的 [Scaffold.drawer]。

### hasEndDrawer

无设置器
此 Scaffold 是否拥有非空的 [Scaffold.endDrawer]。

### hasFloatingActionButton

无设置器
此 Scaffold 是否拥有非空的 [Scaffold.floatingActionButton]。

### isDrawerBarrierDismissible

无设置器
是否设置了 [Scaffold.drawerBarrierDismissible] 标志。

### isDrawerOpen

无设置器
[Scaffold.drawer] 是否处于打开状态。

另请参阅：

- [ScaffoldState.openDrawer]，打开 [Scaffold] 的 [Scaffold.drawer]。

### isEndDrawerOpen

无设置器
[Scaffold.endDrawer] 是否处于打开状态。

另请参阅：

- [ScaffoldState.openEndDrawer]，打开 [Scaffold] 的 [Scaffold.endDrawer]。

## 实例方法

### closeDrawer

```dart
void closeDrawer()
```

如果 [Scaffold.drawer] 当前处于打开状态，将其关闭。

有关如何获取 [ScaffoldState] 的信息，请参阅 [Scaffold.of]。

### closeEndDrawer

```dart
void closeEndDrawer()
```

如果 [Scaffold.endDrawer] 当前处于打开状态，将其关闭。

有关如何获取 [ScaffoldState] 的信息，请参阅 [Scaffold.of]。

### openDrawer

```dart
void openDrawer()
```

打开 [Drawer]（如果有的话）。

如果该 Scaffold 拥有非空的 [Scaffold.drawer]，此函数会使抽屉开始其入场动画。

通常不需要调用此方法，因为 [Scaffold] 会自动显示相应的 [IconButton]，并处理边缘滑动手势来显示抽屉。

要关闭抽屉，可以使用 [ScaffoldState.closeDrawer] 或 [Navigator.pop]。

有关如何获取 [ScaffoldState] 的信息，请参阅 [Scaffold.of]。

### openEndDrawer

```dart
void openEndDrawer()
```

打开末端侧的 [Drawer]（如果有的话）。

如果该 Scaffold 拥有非空的 [Scaffold.endDrawer]，此函数会使末端侧的抽屉开始其入场动画。

通常不需要调用此方法，因为 [Scaffold] 会自动显示相应的 [IconButton]，并处理边缘滑动手势来显示抽屉。

要关闭抽屉，可以使用 [ScaffoldState.closeEndDrawer] 或 [Navigator.pop]。

有关如何获取 [ScaffoldState] 的信息，请参阅 [Scaffold.of]。

### showBodyScrim

```dart
void showBodyScrim(bool value, double animationValue)
```

更新 body 遮罩层的状态。

此方法用于显示或隐藏 body 遮罩层，并设置动画取值。

### showBottomSheet

```dart
PersistentBottomSheetController showBottomSheet(
  WidgetBuilder builder, {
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

在最近的 [Scaffold] 中显示一个 Material Design 底部工作表。要显示持久性底部工作表，请使用 [Scaffold.bottomSheet]。

返回一个控制器，可用于关闭或以其他方式操作该底部工作表。

要重建底部工作表（例如它是有状态的），请对此方法返回的控制器调用 [PersistentBottomSheetController.setState]。

新的底部工作表会成为外层 [ModalRoute] 的一个 [LocalHistoryEntry]，并会在 [Scaffold] 的应用栏中添加一个用于关闭该底部工作表的返回按钮。

[transitionAnimationController] 控制底部工作表的入场和退场动画。当不再需要该控制器时，由其所有者负责调用 [AnimationController.dispose]。

要创建一个不是 [LocalHistoryEntry]、也不会在外层 Scaffold 应用栏中添加返回按钮的持久性底部工作表，请使用 [Scaffold.bottomSheet] 构造函数参数。

持久性底部工作表用于展示补充应用主要内容的信息。即使用户与应用的其他部分交互，持久性底部工作表也会保持可见。

与之密切相关的组件是模态底部工作表，它是菜单或对话框的替代方案，会阻止用户与应用的其余部分交互。可以使用 [showModalBottomSheet] 函数创建并显示模态底部工作表。

<callout-box>

此示例演示了如何在用户点击按钮时使用 [showBottomSheet] 显示底部工作表，还演示了如何使用 Navigator 关闭底部工作表。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_state.show_bottom_sheet.0.dart#body}

</callout-box>

[sheetAnimationStyle] 参数用于覆盖底部工作表的动画时长和反向动画时长。

如果提供了 [AnimationStyle.duration]，将用它覆盖底层 [BottomSheet.createAnimationController] 中的底部工作表动画时长。

如果提供了 [AnimationStyle.reverseDuration]，将用它覆盖底层 [BottomSheet.createAnimationController] 中的底部工作表反向动画时长。

要禁用底部工作表动画，请使用 [AnimationStyle.noAnimation]。

<callout-box>

此示例展示了如何使用 [AnimationStyle] 覆盖 [showBottomSheet] 的动画时长和反向动画时长。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_state.show_bottom_sheet.1.dart#body}

</callout-box>

另请参阅：

- [BottomSheet]，会成为 `builder` 返回组件的父组件。
- [showBottomSheet]，在给定 [BuildContext] 的情况下调用此方法。
- [showModalBottomSheet]，可用于显示模态底部工作表。
- [Scaffold.of]，了解如何获取 [ScaffoldState]。
- Material 2 规范：<https://m2.material.io/components/sheets-bottom>。
- Material 3 规范：<https://m3.material.io/components/bottom-sheets/overview>。
- [AnimationStyle]，用于覆盖模态底部工作表的动画时长和反向动画时长。
