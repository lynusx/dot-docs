---
title: AppBar
slug: AppBar-class
---

Material Design 应用栏（app bar）。

应用栏由一个工具栏（toolbar）和其他一些可能存在的组件构成，比如 [TabBar] 和 [FlexibleSpaceBar]。应用栏通常会通过 [IconButton] 展示一个或多个常用[操作](actions)，这些操作后面可以选择性地跟一个 [PopupMenuButton]，用于放置不常用的操作（有时称为"溢出菜单"）。

应用栏通常用在 [Scaffold.appBar] 属性中，将其作为一个固定高度的组件放置在屏幕顶部。如果需要可滚动的应用栏，请参阅 [SliverAppBar]，它把一个 [AppBar] 嵌入到 sliver 中，供 [CustomScrollView] 使用。

AppBar 会在 [bottom]（如果有的话）上方显示工具栏中的 [leading]、[title] 和 [actions]。[bottom] 通常用于放置 [TabBar]。如果指定了 [flexibleSpace] 组件，它会被叠放在工具栏和 bottom 组件的后面。下图展示了在从左到右书写的语言（例如英语）环境下，这些插槽在工具栏中所处的位置：

![leading 组件位于左上角，actions 位于右上角，title 位于两者之间。bottom 自然位于底部，flexibleSpace 则位于所有组件的后面。](https://flutter.github.io/assets-for-api-docs/assets/material/app_bar.png)

如果省略了 [leading] 组件，但 [AppBar] 位于带有 [Drawer] 的 [Scaffold] 中，则会自动插入一个用于打开抽屉的按钮。否则，如果最近的 [Navigator] 有可返回的历史路由，则会插入一个 [BackButton]。可以将 [automaticallyImplyLeading] 设为 false 来关闭这一行为，此时 leading 组件为 null 会导致中间/标题组件拉伸到起始位置。

如果省略或清空了 [actions] 组件列表，但 [AppBar] 位于带有末端 [Drawer] 的 [Scaffold] 中，则会自动插入一个用于打开末端抽屉的按钮。可以将 [automaticallyImplyActions] 设为 false 来关闭这一行为。

[AppBar] 会根据环境中 [MediaQuery] 的 padding 对内容做内边距处理，以避免系统 UI 侵入。当在 [Scaffold.appBar] 属性中使用时，这一处理由 [Scaffold] 自动完成。在对 [AppBar] 做动画处理时，意外的 [MediaQuery] 变化（在 [Hero] 动画中很常见）可能导致内容突然跳动。此时可以把 [AppBar] 包裹在一个 [MediaQuery] 组件中，并调整其 padding，使动画更加平滑。

<callout-box>

此示例展示了带有两个简单操作的 [AppBar]。第一个操作会打开一个 [SnackBar]，第二个操作会导航到新页面。

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/app_bar.0.dart#body}

</callout-box>

Material Design 3 引入了新类型的应用栏。

<callout-box>

此示例展示了如何创建一个设置了 [shadowColor] 和 [scrolledUnderElevation] 属性的 [AppBar] 组件，具体说明见：https://m3.material.io/components/top-app-bar/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/app_bar.1.dart#body}

</callout-box>

## 疑难解答

### 为什么我的 TextButton 操作没有显示出来？

如果应用栏的 [actions] 中包含 [TextButton]，当它们的前景（文字）颜色与应用栏的背景色相同时，就会看不见。

在 Material v2 中（即 [ThemeData.useMaterial3] 为 false 时），如果整体主题的亮度是 [Brightness.light]，应用栏默认的 [backgroundColor] 就是整体主题的 [ColorScheme.primary]。不巧的是，这恰好与浅色主题下 [TextButton] 的默认 [ButtonStyle.foregroundColor] 相同。此时更合适的文本按钮前景色是 [ColorScheme.onPrimary]，它与 [ColorScheme.primary] 有良好的对比度。要解决这个问题，可以重写 [TextButton.style]：

<callout-box>

此示例展示了一个带有两个操作按钮的 [AppBar]，这些按钮的主色被设置为 [ColorScheme.onPrimary]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/app_bar.2.dart#body}

</callout-box>

<callout-box>

此示例展示了如何在嵌套滚动视图中，通过 [notificationPredicate] 属性监听嵌套 Scrollable 的滚动通知，并借此让 [scrolledUnderElevation] 生效。

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/app_bar.3.dart#body}

</callout-box>

另请参阅：

- [Scaffold]：在其 [Scaffold.appBar] 插槽中显示 [AppBar]。
- [SliverAppBar]：使用 [AppBar] 提供可用于 [CustomScrollView] 的灵活应用栏。
- [TabBar]：如果屏幕包含以标签页排列的多个页面，通常会放在 [AppBar] 的 [bottom] 插槽中。
- [IconButton]：与 [actions] 搭配使用，在应用栏上显示按钮。
- [PopupMenuButton]：通过 [actions] 在应用栏上显示弹出菜单。
- [FlexibleSpaceBar]：当应用栏可以展开和折叠时，与 [flexibleSpace] 搭配使用。
- <https://material.io/design/components/app-bars-top.html>
- <https://m3.material.io/components/top-app-bar>
- Cookbook：[在列表上方放置浮动应用栏](https://docs.flutter.dev/cookbook/lists/floating-app-bar)

## 构造函数

### new

```dart
AppBar({
  super.key,
  Widget? leading,
  bool automaticallyImplyLeading = true,
  Widget? title,
  List<Widget>? actions,
  bool automaticallyImplyActions = true,
  Widget? flexibleSpace,
  PreferredSizeWidget? bottom,
  double? elevation,
  double? scrolledUnderElevation,
  ScrollNotificationPredicate notificationPredicate =
      defaultScrollNotificationPredicate,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  Color? backgroundColor,
  Color? foregroundColor,
  IconThemeData? iconTheme,
  IconThemeData? actionsIconTheme,
  bool primary = true,
  bool? centerTitle,
  bool excludeHeaderSemantics = false,
  double? titleSpacing,
  double toolbarOpacity = 1.0,
  double bottomOpacity = 1.0,
  double? toolbarHeight,
  double? leadingWidth,
  TextStyle? toolbarTextStyle,
  TextStyle? titleTextStyle,
  SystemUiOverlayStyle? systemOverlayStyle,
  bool forceMaterialTransparency = false,
  bool useDefaultSemanticsOrder = true,
  Clip? clipBehavior,
  EdgeInsetsGeometry? actionsPadding,
  bool animateColor = false,
})
```

创建一个 Material Design 应用栏。

如果指定了 [elevation]，其值必须为非负数。

通常用在 [Scaffold.appBar] 属性中。

## 静态方法

### preferredHeightFor

```dart
double preferredHeightFor(BuildContext context, Size preferredSize)
```

[Scaffold] 用它来计算其 [AppBar] 的整体高度。返回值通常就是 `preferredSize.height`，除非 [AppBar.toolbarHeight] 为 null 且 `AppBarTheme.of(context).toolbarHeight` 不为 null。在这种情况下，返回值是主题工具栏高度与应用栏 [AppBar.bottom] 组件高度之和。

## 实例属性

### actions

{@template material_ui.appbar.actions}
在 [title] 组件之后，以一行形式显示的组件列表。

这些组件通常是表示常用操作的 [IconButton]。对于不常用的操作，可以考虑将 [PopupMenuButton] 用作最后一个操作。

[actions] 成为该组件所构建的 [NavigationToolbar] 的尾部（trailing）部分。每个操作的高度被约束为不超过 [toolbarHeight]。

为避免最后一个操作被调试横幅遮挡，可以将 [MaterialApp.debugShowCheckedModeBanner] 设为 false。

如果该值为 null 或为空，且 [automaticallyImplyActions] 设为 true，[AppBar] 会推断出一个合适的组件。例如，如果 [AppBar] 位于同时带有末端 [Drawer] 的 [Scaffold] 中，[Scaffold] 会用一个打开末端抽屉的 [IconButton]（使用 [Icons.menu]）来填充该组件。
{@endtemplate}

<callout-box>

```dart
Scaffold(
  body: CustomScrollView(
    primary: true,
    slivers: <Widget>[
      SliverAppBar(
        title: const Text('Hello World'),
        actions: <Widget>[
          IconButton(
            icon: const Icon(Icons.shopping_cart),
            tooltip: 'Open shopping cart',
            onPressed: () {
              // handle the press
            },
          ),
        ],
      ),
      // ...rest of body...
    ],
  ),
)
```

</callout-box>

### actionsIconTheme

{@template material_ui.appbar.actionsIconTheme}
应用栏 [actions] 中图标使用的颜色、不透明度和大小。

只有当 [actions] 需要与应用栏 [leading] 组件中的图标使用不同主题时，才应设置此属性。

如果此属性为 null，则使用环境中的 [AppBarThemeData.actionsIconTheme]；如果该值也为 null，则使用 [iconTheme] 的值。
{@endtemplate}

另请参阅：

- [iconTheme]：定义所有工具栏图标的外观。

### actionsPadding

{@template material_ui.appbar.actionsPadding}
[actions] 与应用栏末端之间的内边距。

默认为零。
{@endtemplate}

### animateColor

颜色是否应做动画处理。

### automaticallyImplyActions

{@template material_ui.appbar.automaticallyImplyActions}
控制是否应在 actions 组件为 null 时尝试推断该组件。

如果为 true，且 [AppBar.actions] 为 null 或为空，会自动尝试推断出 actions 组件应是什么。如果为 false，且 [AppBar.actions] 为 null 或为空，actions 组件列表将保持为空。如果 [AppBar.actions] 不为 null，此参数不产生任何效果。
{@endtemplate}

### automaticallyImplyLeading

{@template material_ui.appbar.automaticallyImplyLeading}
控制是否应在 leading 组件为 null 时尝试推断该组件。

如果为 true，且 [AppBar.leading] 为 null，会自动尝试推断出 leading 组件应是什么。如果为 false，且 [AppBar.leading] 为 null，则起始位置的空间会让给 [AppBar.title]。如果 leading 组件不为 null，此参数不产生任何效果。
{@endtemplate}

### backgroundColor

{@template material_ui.appbar.backgroundColor}
应用栏 [Material] 使用的填充颜色。

如果为 null，则使用 [AppBarTheme.backgroundColor]；如果该值也为 null：在 Material v2 中（即 [ThemeData.useMaterial3] 为 false 时），如果整体主题的亮度是 [Brightness.light]，[AppBar] 使用整体主题的 [ColorScheme.primary]；如果亮度是 [Brightness.dark]，则使用 [ColorScheme.surface]。在 Material v3 中（即 [ThemeData.useMaterial3] 为 true 时），[AppBar] 使用整体主题的 [ColorScheme.surface]。

如果该颜色是 [WidgetStateColor]，当应用主滚动组件的内容与应用栏发生重叠时，会依据 [WidgetState.scrolledUnder] 来解析该颜色。
{@endtemplate}

另请参阅：

- [foregroundColor]：指定应用栏内图标与文字的颜色。
- [Theme.of]：返回当前整体 Material 主题（[ThemeData]）。
- [ThemeData.colorScheme]：大多数 Material 组件默认颜色所依据的十三种颜色。
- [ColorScheme.brightness]：指示整体 [Theme] 是浅色还是深色。

### bottom

{@template material_ui.appbar.bottom}
显示在应用栏底部横贯整个宽度的组件。

通常是 [TabBar]。只有实现了 [PreferredSizeWidget] 的组件才能用在应用栏底部。
{@endtemplate}

另请参阅：

- [PreferredSize]：可用于为任意组件指定首选大小。

### bottomOpacity

{@template material_ui.appbar.bottomOpacity}
应用栏底部部分的不透明程度。

值为 1.0 表示完全不透明，值为 0.0 表示完全透明。

通常这个值不会改变其默认值（1.0）。[SliverAppBar] 用它在应用栏滚动时为工具栏的不透明度做动画。
{@endtemplate}

### centerTitle

{@template material_ui.appbar.centerTitle}
标题是否应居中显示。

如果此属性为 null，则使用 [ThemeData.appBarTheme] 的 [AppBarTheme.centerTitle]；如果该值也为 null，则根据当前 [TargetPlatform] 自适应取值。
{@endtemplate}

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

### elevation

{@template material_ui.appbar.elevation}
应用栏相对于其父级的 z 轴坐标位置。

如果 [shadowColor] 不为 null，此属性会控制应用栏下方阴影的大小。

如果 [surfaceTintColor] 不为 null，则会在背景色上应用表面色调叠加（详见 [Material.surfaceTintColor]）。

该值必须为非负数。

如果此属性为 null，则使用环境中的 [AppBarThemeData.elevation]；如果该值也为 null，默认值为 4。
{@endtemplate}

另请参阅：

- [scrolledUnderElevation]：应用栏下方有内容滚动时使用的高度值。
- [shadowColor]：应用栏下方阴影的颜色。
- [surfaceTintColor]：决定应用于应用栏背景色的高度叠加层。
- [shape]：定义应用栏 [Material] 及其阴影的形状。

### excludeHeaderSemantics

{@template material_ui.appbar.excludeHeaderSemantics}
标题是否应被包裹在 header [Semantics] 中。

如果为 false，在 Android、Fuchsia、Linux 和 Windows 平台上，标题会被用作 [SemanticsProperties.namesRoute]。这意味着导航到该路由时，屏幕阅读器会朗读该标题。

这一无障碍行为是根据设备实际所在平台自适应的，而非依据主题所设置的平台。这确保了即使应用主题被配置为模拟其他平台的外观，iOS 和 macOS 上的 VoiceOver 等辅助技术仍能获得正确的 `namesRoute` 语义信息。

默认为 false。
{@endtemplate}

### flexibleSpace

{@template material_ui.appbar.flexibleSpace}
此组件被叠放在工具栏和标签栏后面。其高度与应用栏的整体高度一致。

只有当 [AppBar] 所在的容器能改变 [AppBar] 的大小时，flexible space 才真正具有"灵活性"。[CustomScrollView] 中的 [SliverAppBar] 会在滚动时改变 [AppBar] 的高度。

通常是 [FlexibleSpaceBar]。详见 [FlexibleSpaceBar]。
{@endtemplate}

### forceMaterialTransparency

{@template material_ui.appbar.forceMaterialTransparency}
强制将 AppBar 的 Material 组件类型设为 [MaterialType.transparency]（而非 Material 的默认类型）。

这会移除 [backgroundColor] 和 [elevation] 的视觉呈现，并影响 AppBar 的 Material 组件的其他特性。

适用于应用栏需要透明、且手势需要穿透应用栏传递到其下方组件的场景（即配合将 [Scaffold.extendBodyBehindAppBar] 设为 true 使用）。

默认为 false。
{@endtemplate}

### foregroundColor

{@template material_ui.appbar.foregroundColor}
应用栏内 [Text] 和 [Icon] 的默认颜色。

如果为 null，则使用 [AppBarTheme.foregroundColor]；如果该值也为 null：在 Material v2 中（即 [ThemeData.useMaterial3] 为 false 时），如果整体主题的亮度是 [Brightness.light]，[AppBar] 使用整体主题的 [ColorScheme.onPrimary]；如果亮度是 [Brightness.dark]，则使用 [ColorScheme.onSurface]。在 Material v3 中（即 [ThemeData.useMaterial3] 为 true 时），[AppBar] 使用整体主题的 [ColorScheme.onSurface]。

此颜色用于配置包含工具栏子组件的 [DefaultTextStyle]，以及在 [iconTheme] 和 [actionsIconTheme] 均为 null 时创建的默认 [IconTheme] 组件。
{@endtemplate}

另请参阅：

- [backgroundColor]：指定应用栏的背景色。
- [Theme.of]：返回当前整体 Material 主题（[ThemeData]）。
- [ThemeData.colorScheme]：大多数 Material 组件默认颜色所依据的十三种颜色。
- [ColorScheme.brightness]：指示整体 [Theme] 是浅色还是深色。

### iconTheme

{@template material_ui.appbar.iconTheme}
工具栏图标使用的颜色、不透明度和大小。

如果此属性为 null，则使用 [ThemeData.iconTheme] 的一份副本，并将 [IconThemeData.color] 设为应用栏的 [foregroundColor]。
{@endtemplate}

另请参阅：

- [actionsIconTheme]：定义 [actions] 列表中图标的外观。

### leading

{@template material_ui.appbar.leading}
显示在工具栏 [title] 之前的组件。

[leading] 组件通常是一个 [Icon] 或 [IconButton]。

成为该组件所构建的 [NavigationToolbar] 的起始（leading）部分。[leading] 组件的宽度和高度分别被约束为不超过 [leadingWidth] 和 [toolbarHeight]。

如果该值为 null，且 [automaticallyImplyLeading] 设为 true，[AppBar] 会推断出一个合适的组件。例如，如果 [AppBar] 位于同时带有 [Drawer] 的 [Scaffold] 中，[Scaffold] 会用一个打开抽屉的 [IconButton]（使用 [Icons.menu]）来填充该组件。如果没有 [Drawer]，且上层的 [Navigator] 可以返回，[AppBar] 会使用一个调用 [Navigator.maybePop] 的 [BackButton]。
{@endtemplate}

<callout-box>

以下代码展示了如何手动指定抽屉按钮，而不是依赖 [automaticallyImplyLeading]：

```dart
AppBar(
  leading: Builder(
    builder: (BuildContext context) {
      return IconButton(
        icon: const Icon(Icons.menu),
        onPressed: () { Scaffold.of(context).openDrawer(); },
        tooltip: MaterialLocalizations.of(context).openAppDrawerTooltip,
      );
    },
  ),
)
```

</callout-box>

此示例中使用 [Builder] 是为了确保 `context` 指向子树中的对应部分。这样，即使是在创建 [Scaffold] 的代码内部，也可以使用这段代码片段（如果没有 [Builder]，`context` 就无法访问到 [Scaffold]，因为它指向的会是该组件的祖先节点）。

另请参阅：

- [Scaffold.appBar]：通常放置 [AppBar] 的位置。
- [Scaffold.drawer]：通常放置 [Drawer] 的位置。

### leadingWidth

{@template material_ui.appbar.leadingWidth}
定义 [AppBar.leading] 组件的宽度。

默认情况下，[AppBar.leadingWidth] 的值为 56.0。
{@endtemplate}

### notificationPredicate

指定应监听哪个子组件 [ScrollNotification] 的检查函数。

默认检查 `notification.depth == 0`。对于更复杂的布局，可以将其设为其他值。

### preferredSize

override
{@template material_ui.appbar.preferredSize}
高度为 [toolbarHeight] 与 [bottom] 组件首选高度之和的一个 Size。

[Scaffold] 用它来设置应用栏的高度。
{@endtemplate}

### primary

{@template material_ui.appbar.primary}
该应用栏是否显示在屏幕顶部。

如果为 true，应用栏的工具栏组件和 [bottom] 组件会在顶部添加与系统状态栏高度相等的内边距。[flexibleSpace] 的布局不受 [primary] 属性影响。
{@endtemplate}

### scrolledUnderElevation

{@template material_ui.appbar.scrolledUnderElevation}
当应用栏下方有内容被滚动到其下面时所使用的高度值。

如果此属性为 null，则使用环境中的 [AppBarThemeData.scrolledUnderElevation]；如果该值也为 null，则使用 [elevation]。

该值必须为非负数。

{@endtemplate}

另请参阅：

- [elevation]：当应用栏下方没有内容被滚动到下方时使用。
- [shadowColor]：应用栏下方阴影的颜色。
- [surfaceTintColor]：决定应用于应用栏背景色的高度叠加层。
- [shape]：定义应用栏 [Material] 及其阴影的形状。

### shadowColor

{@template material_ui.appbar.shadowColor}
应用栏下方阴影的颜色。

如果此属性为 null，则使用环境中的 [AppBarThemeData.shadowColor]；如果该值也为 null，默认值为完全不透明的黑色。
{@endtemplate}

另请参阅：

- [elevation]：定义应用栏下方阴影的大小。
- [shape]：定义应用栏及其阴影的形状。

### shape

{@template material_ui.appbar.shape}
应用栏 [Material] 及其阴影的形状。

如果此属性为 null，则使用环境中的 [AppBarThemeData.shape]。这两个属性默认都为 null。如果两者都为 null，应用栏 [Material] 的形状就是一个简单的矩形。

只有当 [elevation] 大于零时才会显示阴影。
{@endtemplate}

<callout-box>

此示例演示了如何为 [shape] 属性实现自定义的应用栏形状。

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/app_bar.4.dart#body}

</callout-box>

另请参阅：

- [elevation]：定义应用栏下方阴影的大小。
- [shadowColor]：应用栏下方阴影的颜色。

### surfaceTintColor

{@template material_ui.appbar.surfaceTintColor}
应用于应用栏背景色、用来表示高度的表面色调叠加层的颜色。

如果为 null，则不应用任何叠加层。
{@endtemplate}

另请参阅：

- [Material.surfaceTintColor]：对此特性有更详细的说明。

### systemOverlayStyle

{@template material_ui.appbar.systemOverlayStyle}
指定系统覆盖层（例如 Android 或 iOS 上的状态栏、Android 上的系统导航栏）使用的样式。

如果此属性为 null，则使用 [ThemeData.appBarTheme] 的 [AppBarTheme.systemOverlayStyle]；如果该值也为 null，则会根据 [backgroundColor] 计算出合适的 [SystemUiOverlayStyle]。

AppBar 的后代组件是在一个 `AnnotatedRegion<SystemUiOverlayStyle>` 组件内构建的，这会导致 [SystemChrome.setSystemUIOverlayStyle] 被自动调用。应用不应再用自己的 [AnnotatedRegion] 包裹 AppBar。
{@endtemplate}
另请参阅：

- [AnnotatedRegion]：用于在层级树中放置 [SystemUiOverlayStyle]。
- [SystemChrome.setSystemUIOverlayStyle]：设置系统覆盖层样式的命令式 API。

### title

{@template material_ui.appbar.title}
应用栏中显示的主要组件。

成为该组件所构建的 [NavigationToolbar] 的中间部分。

通常是一个包含应用当前内容描述的 [Text] 组件。
{@endtemplate}

[title] 的宽度被约束为不超过工具栏 [leading] 和 [actions] 组件之间的剩余空间。其高度*不*受约束。[title] 会在工具栏（其高度为 [toolbarHeight]）内垂直居中并裁剪。通常这不会引起注意，因为一个简单的 [Text] [title] 默认就能放入工具栏。但如果 [title] 使用的组件其固有高度大于 [toolbarHeight]，就会比较明显。例如，当用作 [title] 的 Image 高度超过 [toolbarHeight] 时，它会被居中并（上下）裁剪，这可能不太理想。在这种情况下，可以约束 [title] 组件的高度。例如：

```dart
MaterialApp(
  home: Scaffold(
    appBar: AppBar(
      title: SizedBox(
        height: _myToolbarHeight,
        child: Image.asset(_logoAsset),
      ),
      toolbarHeight: _myToolbarHeight,
    ),
  ),
)
```

### titleSpacing

{@template material_ui.appbar.titleSpacing}
[title] 内容在水平轴方向上的间距。即使没有 [leading] 内容或 [actions]，这个间距也会生效。如果希望 [title] 占据所有可用空间，请将此值设为 0.0。

如果此属性为 null，则使用 [ThemeData.appBarTheme] 的 [AppBarTheme.titleSpacing]；如果该值也为 null，默认值为 [NavigationToolbar.kMiddleSpacing]。
{@endtemplate}

### titleTextStyle

{@template material_ui.appbar.titleTextStyle}
AppBar 的 [title] 组件使用的默认文本样式。

如果此属性为 null，则使用 [ThemeData.appBarTheme] 的 [AppBarTheme.titleTextStyle]；如果该值也为 null，默认值是整体主题 [TextTheme.titleLarge] [TextStyle] 的一份副本，并将颜色设为应用栏的 [foregroundColor]。
{@endtemplate}

另请参阅：

- [toolbarTextStyle]：AppBar 的 [title]、[leading] 和 [actions] 组件（也就是 AppBar 的"工具栏"）使用的默认文本样式。
- [DefaultTextStyle]：为子树中所有组件重写默认文本样式。

### toolbarHeight

{@template material_ui.appbar.toolbarHeight}
定义 [AppBar] 工具栏部分的高度。

默认情况下，[toolbarHeight] 的值为 [kToolbarHeight]。
{@endtemplate}

### toolbarOpacity

{@template material_ui.appbar.toolbarOpacity}
应用栏工具栏部分的不透明程度。

值为 1.0 表示完全不透明，值为 0.0 表示完全透明。

通常这个值不会改变其默认值（1.0）。[SliverAppBar] 用它在应用栏滚动时为工具栏的不透明度做动画。
{@endtemplate}

### toolbarTextStyle

{@template material_ui.appbar.toolbarTextStyle}
AppBar 的 [leading] 和 [actions] 组件（但不包括 [title]）使用的默认文本样式。

如果此属性为 null，则使用 [ThemeData.appBarTheme] 的 [AppBarTheme.toolbarTextStyle]；如果该值也为 null，默认值是整体主题 [TextTheme.bodyMedium] [TextStyle] 的一份副本，并将颜色设为应用栏的 [foregroundColor]。
{@endtemplate}

另请参阅：

- [titleTextStyle]：重写 [title] 的默认文本样式。
- [DefaultTextStyle]：为子树中所有组件重写默认文本样式。

### useDefaultSemanticsOrder

{@template material_ui.appbar.useDefaultSemanticsOrder}
无障碍遍历顺序中，是否对应用栏子组件使用默认的语义排序。

如果设为 true，应用栏会使用默认的语义排序，将 flexible space 排在语义树中主要内容之后。这会影响屏幕阅读器等辅助技术遍历应用栏内容的方式。

如果需要自定义应用栏中的语义遍历顺序，请将此值设为 false，然后可以为应用栏的子组件指定 [SemanticsSortKey] 来控制顺序。

默认为 true。

另请参阅：

- [SemanticsSortKey]：用于定义无障碍遍历顺序的键。
  {@endtemplate}
</content>
