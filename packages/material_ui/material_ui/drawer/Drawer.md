---
title: Drawer
slug: Drawer-class
---

一个 Material Design 面板，从 [Scaffold] 边缘水平滑入，用于在应用中展示导航链接。

该组件有一个 Material 3 版本 [NavigationDrawer]，对于配置为 Material 3 的应用（参见 [ThemeData.useMaterial3]），推荐优先使用该版本。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=WRj86iHihgY)可以了解更多关于 [Drawer] 的内容。

抽屉通常配合 [Scaffold.drawer] 属性使用。抽屉的子组件通常是一个 [ListView]，其第一个子项是一个 [DrawerHeader]，用于展示当前用户的状态信息。抽屉中剩余的子项通常由若干 [ListTile] 构成，末尾往往会有一个 [AboutListTile]。

当 [Scaffold] 中存在可用的 [Drawer] 时，[AppBar] 会自动显示相应的 [IconButton] 以打开该 [Drawer]。[Scaffold] 会自动处理边缘滑动手势以显示抽屉。

{@animation 350 622 https://flutter.github.io/assets-for-api-docs/assets/material/drawer.mp4}

## 迁移到 [NavigationDrawer]

该组件有一个 Material 3 版本 [NavigationDrawer]，对于配置为 Material 3 的应用（参见 [ThemeData.useMaterial3]），推荐优先使用该版本。[NavigationDrawer] 组件的视觉效果略有不同，详情请参阅 Material 3 规范 <https://m3.material.io/components/navigation-drawer/overview>。[Drawer] 组件只能有一个子组件，而 [NavigationDrawer] 组件可以包含一组组件列表，通常由 [NavigationDrawerDestination] 组件和/或标题、分隔线等自定义组件构成。

<callout-box>

此示例展示了如何创建一个包含 [AppBar] 和 [Drawer] 的 [Scaffold]。用户点击 [AppBar] 中的“菜单”图标即可打开 [Drawer]。该 [Drawer] 显示四个项目：一个头部和三个菜单项。[Drawer] 使用 [ListView] 显示这四个项目，如有需要，用户可以滚动浏览这些项目。

{@macro material_ui.dartpad_guide}

{@example /example/lib/drawer/drawer.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何将上面的 [Drawer] 迁移为 [NavigationDrawer]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_drawer/navigation_drawer.0.dart#body}

</callout-box>

打开的抽屉可以通过滑动关闭手势、按下 Esc 键、点击遮罩层，或调用诸如 [Navigator.pop] 之类的路由出栈函数来关闭。例如，某个抽屉项目在被点击时可能会关闭抽屉：

```dart
ListTile(
  leading: const Icon(Icons.change_history),
  title: const Text('Change history'),
  onTap: () {
    // 改变应用状态……
    Navigator.pop(context); // 关闭抽屉
  },
);
```

另请参阅：

- [Scaffold.drawer]，可在此指定 [Drawer]，从而使其能够被显示。
- [Scaffold.of]，用于获取当前的 [ScaffoldState]，它负责管理抽屉的显示与动画。
- [ScaffoldState.openDrawer]，用于显示其 [Drawer]（如果有的话）。
- <https://material.io/design/components/navigation-drawer.html>

## 构造函数

### new

```dart
const Drawer({
  super.key,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  double? width,
  Widget? child,
  String? semanticLabel,
  Clip? clipBehavior,
})
```

创建一个 Material Design 抽屉。

通常用于 [Scaffold.drawer] 属性。

[elevation] 必须为非负数。

## 实例属性

### backgroundColor

设置承载 [Drawer] 全部内容的 [Material] 的颜色。

如果为 null，则使用 [DrawerThemeData.backgroundColor]；如果该值也为 null，则回退到 [Material] 的默认值。

### child

该组件在组件树中的下级组件。

通常是一个 [ListView]。

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

[clipBehavior] 参数指定如何裁剪抽屉的 [shape]。

如果抽屉设置了 [shape]，则默认值为 [Clip.hardEdge]；否则默认值为 [Clip.none]。

### elevation

此抽屉相对于其父组件的 Z 轴坐标位置。

它控制抽屉下方阴影的大小。

如果为 null，则使用 [DrawerThemeData.elevation]；如果该值也为 null，则默认值为 16.0。

### semanticLabel

抽屉的语义标签，供无障碍框架在抽屉打开和关闭时用于播报屏幕切换。

如果未提供此标签，则默认使用 [MaterialLocalizations.drawerLabel]。

另请参阅：

- [SemanticsConfiguration.namesRoute]，描述了该值的使用方式。

### shadowColor

用于绘制抽屉 [Material] 下方投影的颜色，该投影反映了抽屉的 [elevation]。

如果为 null 且 [ThemeData.useMaterial3] 为 true，则不会渲染投影。

如果为 null 且 [ThemeData.useMaterial3] 为 false，则默认使用 [ThemeData.shadowColor]。

另请参阅：

- [Material.shadowColor]，描述了投影的绘制方式。
- [elevation]，会影响投影的绘制效果。
- [surfaceTintColor]，可通过给背景色叠加色调来表现层级高度。

### shape

抽屉的形状。

定义抽屉的 [Material.shape]。

如果为 null，则使用 [DrawerThemeData.shape]；如果该值也为 null，则回退到 [Material] 的默认值。

### surfaceTintColor

作为表面色调叠加层用于抽屉背景色的颜色，该色调反映了抽屉的 [elevation]。

不建议使用该属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles)在其 [ColorScheme] 中引入了一套基于色调的 surface 与 surface container，提供了更高的灵活性。框架的意图是最终从中移除表面色调这一概念。

要禁用此功能，可将 [surfaceTintColor] 设为 [Colors.transparent]。

默认值为 [Colors.transparent]。

另请参阅：

- [Material.surfaceTintColor]，描述了表面色调如何应用到抽屉的背景色上。
- [elevation]，会影响表面色调的不透明度。
- [shadowColor]，可通过投影来表现层级高度。

### width

抽屉的宽度。

如果为 null，则使用 [DrawerThemeData.width]；如果该值也为 null，则回退到 Material 规范的默认值（304.0）。
