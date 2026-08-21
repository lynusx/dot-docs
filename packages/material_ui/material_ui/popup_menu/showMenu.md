---
title: showMenu
slug: showMenu-function
---

```dart
Future<T?> showMenu({
  required BuildContext context,
  RelativeRect? position,
  PopupMenuPositionBuilder? positionBuilder,
  required List<PopupMenuEntry<T>> items,
  T? initialValue,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  String? semanticLabel,
  ShapeBorder? shape,
  EdgeInsetsGeometry? menuPadding,
  Color? color,
  bool useRootNavigator = false,
  BoxConstraints? constraints,
  Clip clipBehavior = Clip.none,
  RouteSettings? routeSettings,
  AnimationStyle? popUpAnimationStyle,
  bool? requestFocus,
})
```

在 `position` 位置显示一个包含 `items` 的弹出菜单。

`items` 参数不能为空。

[position] 和 [positionBuilder] 只应提供其中一个，两者都提供会抛出断言错误。菜单显示时会调用 [positionBuilder] 来计算其位置，此后每次布局更新时也会调用它；当需要在运行时根据当前布局确定位置时，这个特性会很有用。

如果指定了 `initialValue`，则第一个值与之匹配的菜单项会被高亮显示，`position` 的值给出一个矩形，该矩形的垂直中心会（在可能的情况下）与高亮菜单项的垂直中心对齐。

如果未指定 `initialValue`，则菜单顶部会与 `position` 矩形的顶部对齐。

在这两种情况下，菜单位置都会在必要时进行调整，以适应屏幕。

在水平方向上，菜单会朝着空间较大的方向展开。例如，如果 `position` 描述的矩形位于屏幕左边缘，则菜单的左边缘会与 `position` 的左边缘对齐，菜单向右展开。如果 `position` 的两条边缘与屏幕对边的距离相等，则会使用环境中的 [Directionality] 作为决胜依据，优先沿阅读方向展开。

将 `initialValue` 定位到 `position` 处的实现方式是：遍历 `items`，找到第一个使 [PopupMenuEntry.represents] 方法对 `initialValue` 返回 true 的条目，然后将列表中它之前所有组件的 [PopupMenuEntry.height] 值相加。

`elevation` 参数指定菜单放置的 z 轴坐标。高度默认为 8，是弹出菜单的合适高度。

`context` 参数用于查找菜单所需的 [Navigator] 和 [Theme]，仅在调用此方法时使用。在弹出菜单关闭之前，可以安全地将其对应的组件从组件树中移除。

`useRootNavigator` 参数用于确定是将菜单推送到距给定 `context` 最远还是最近的 [Navigator]。默认为 `false`。

`semanticLabel` 参数供无障碍框架在菜单打开和关闭时播报屏幕过渡使用。如果未提供此标签，将默认使用 [MaterialLocalizations.popupMenuLabel]。

`clipBehavior` 参数用于裁剪菜单的形状，默认为 [Clip.none]。

`requestFocus` 参数指定菜单出现时是否应请求焦点。如果为 null，则改用 [Navigator.requestFocus]。

另请参阅：

- [PopupMenuItem]，表示单个值的弹出菜单条目。
- [PopupMenuDivider]，仅为一条水平线的弹出菜单条目。
- [CheckedPopupMenuItem]，带对勾标记的弹出菜单项。
- [PopupMenuButton]，提供一个 [IconButton]，点击后会自动调用此方法显示菜单。
- [SemanticsConfiguration.namesRoute]，关于边缘触发语义的说明。
