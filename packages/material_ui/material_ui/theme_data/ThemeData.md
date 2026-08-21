---
title: ThemeData
slug: ThemeData-class
---

为 [MaterialApp] 或应用内某个组件子树定义整体视觉 [Theme] 的配置。

[MaterialApp] 的 theme 属性可用于配置整个应用的外观。应用内的组件子树可以在子树顶部包含一个 [Theme] 组件，从而覆盖应用的主题。

外观应与整体主题保持一致的组件，可以使用 [Theme.of] 获取当前主题的配置。Material 组件通常只依赖 [colorScheme] 和 [textTheme]。这两个属性都保证拥有非空的取值。

静态方法 [Theme.of] 会查找为最近的 [BuildContext] 祖先指定的 [ThemeData] 取值。这一查找开销很低，本质上只是一次 HashMap 访问。有时它可能会有点令人困惑，因为 [Theme.of] 无法看到定义在当前 build 方法自身上下文中的 [Theme] 组件。要解决这个问题，可以为出现在新 [Theme] 下方的子树创建一个新的自定义组件，或者插入一个能创建新 BuildContext 的组件，例如 [Builder]。

<callout-box>

此示例演示了一个典型的 [MaterialApp] 如何指定并使用自定义 [Theme]。该主题的 [ColorScheme] 基于单一的"种子（seed）"颜色，并会自动配置以匹配平台当前的浅色或深色配置。该主题覆盖了 [FloatingActionButton] 的默认配置，以展示如何自定义一类组件的外观。

{@macro material_ui.dartpad_guide}

{@example /example/lib/theme_data/theme_data.0.dart#body}

</callout-box>

有关如何选取合适颜色的更多讨论，请参阅 <https://material.io/design/color/>。

## 构造函数

### new

```dart
ThemeData({
  Iterable<Adaptation<Object>>? adaptations,
  bool? applyElevationOverlayColor,
  NoDefaultCupertinoThemeData? cupertinoOverrideTheme,
  Iterable<ThemeExtension<dynamic>>? extensions,
  Object? inputDecorationTheme,
  MaterialTapTargetSize? materialTapTargetSize,
  PageTransitionsTheme? pageTransitionsTheme,
  TargetPlatform? platform,
  ScrollbarThemeData? scrollbarTheme,
  InteractiveInkFeatureFactory? splashFactory,
  bool? useMaterial3,
  bool? useSystemColors,
  VisualDensity? visualDensity,
  ColorScheme? colorScheme,
  Brightness? brightness,
  Color? colorSchemeSeed,
  Color? canvasColor,
  Color? cardColor,
  Color? disabledColor,
  Color? dividerColor,
  Color? focusColor,
  Color? highlightColor,
  Color? hintColor,
  Color? hoverColor,
  Color? primaryColor,
  Color? primaryColorDark,
  Color? primaryColorLight,
  MaterialColor? primarySwatch,
  Color? scaffoldBackgroundColor,
  Color? secondaryHeaderColor,
  Color? shadowColor,
  Color? splashColor,
  Color? unselectedWidgetColor,
  String? fontFamily,
  List<String>? fontFamilyFallback,
  String? package,
  IconThemeData? iconTheme,
  IconThemeData? primaryIconTheme,
  TextTheme? primaryTextTheme,
  TextTheme? textTheme,
  Typography? typography,
  ActionIconThemeData? actionIconTheme,
  Object? appBarTheme,
  BadgeThemeData? badgeTheme,
  MaterialBannerThemeData? bannerTheme,
  BottomAppBarThemeData? bottomAppBarTheme,
  BottomNavigationBarThemeData? bottomNavigationBarTheme,
  BottomSheetThemeData? bottomSheetTheme,
  ButtonThemeData? buttonTheme,
  CardThemeData? cardTheme,
  CarouselViewThemeData? carouselViewTheme,
  CheckboxThemeData? checkboxTheme,
  ChipThemeData? chipTheme,
  DataTableThemeData? dataTableTheme,
  DatePickerThemeData? datePickerTheme,
  DialogThemeData? dialogTheme,
  DividerThemeData? dividerTheme,
  DrawerThemeData? drawerTheme,
  DropdownMenuThemeData? dropdownMenuTheme,
  ElevatedButtonThemeData? elevatedButtonTheme,
  ExpansionTileThemeData? expansionTileTheme,
  FilledButtonThemeData? filledButtonTheme,
  FloatingActionButtonThemeData? floatingActionButtonTheme,
  IconButtonThemeData? iconButtonTheme,
  ListTileThemeData? listTileTheme,
  MenuBarThemeData? menuBarTheme,
  MenuButtonThemeData? menuButtonTheme,
  MenuThemeData? menuTheme,
  NavigationBarThemeData? navigationBarTheme,
  NavigationDrawerThemeData? navigationDrawerTheme,
  NavigationRailThemeData? navigationRailTheme,
  OutlinedButtonThemeData? outlinedButtonTheme,
  PopupMenuThemeData? popupMenuTheme,
  ProgressIndicatorThemeData? progressIndicatorTheme,
  RadioThemeData? radioTheme,
  SearchBarThemeData? searchBarTheme,
  SearchViewThemeData? searchViewTheme,
  SegmentedButtonThemeData? segmentedButtonTheme,
  SliderThemeData? sliderTheme,
  SnackBarThemeData? snackBarTheme,
  SwitchThemeData? switchTheme,
  TabBarThemeData? tabBarTheme,
  TextButtonThemeData? textButtonTheme,
  TextSelectionThemeData? textSelectionTheme,
  TimePickerThemeData? timePickerTheme,
  ToggleButtonsThemeData? toggleButtonsTheme,
  TooltipThemeData? tooltipTheme,
  @Deprecated(
    'Use OverflowBar instead. '
    'This feature was deprecated after v3.21.0-10.0.pre.',
  )
  ButtonBarThemeData? buttonBarTheme,
  @Deprecated(
    'Use DialogThemeData.backgroundColor instead. '
    'This feature was deprecated after v3.27.0-0.1.pre.',
  )
  Color? dialogBackgroundColor,
  @Deprecated(
    'Use TabBarThemeData.indicatorColor instead. '
    'This feature was deprecated after v3.28.0-1.0.pre.',
  )
  Color? indicatorColor,
})
```

创建一个用于配置 [Theme] 的 [ThemeData]。

Material 组件使用 [colorScheme] 和 [textTheme] 来计算视觉属性的默认值。每个组件的 API 文档中都详细说明了默认值的计算方式。

在提供 [ColorScheme] 时，应用既可以直接通过 [colorScheme] 参数提供一个，也可以使用 [colorSchemeSeed] 和 [brightness] 参数为其生成一个。生成的配色方案会基于 [colorSchemeSeed] 的色调，其所有对比色都会满足无障碍访问的可读性指南要求。（详见 [ColorScheme.fromSeed]。）

如果应用想要自定义生成的配色方案，可以直接使用 [ColorScheme.fromSeed]，然后对结果调用 [ColorScheme.copyWith] 来覆盖需要替换的颜色。该结果可以直接用作 [colorScheme]。

出于历史原因，除了使用 [colorSchemeSeed] 或 [colorScheme] 之外，你也可以提供 [primaryColor] 或 [primarySwatch] 来构造 [colorScheme]，但结果不会像基于种子颜色生成的那样完整。

如果 [colorSchemeSeed] 非空，那么 [colorScheme]、[primaryColor] 和 [primarySwatch] 都必须为 null。

如果配色方案的 brightness 为 [Brightness.light]，[textTheme] 中 [TextStyle] 的颜色为黑色；若为 [Brightness.dark]，则为白色。

要覆盖特定组件的外观，请提供相应的组件主题参数，例如 [sliderTheme]、[toggleButtonsTheme] 或 [bottomNavigationBarTheme]。

当 [useSystemColors] 为 true 且平台支持系统颜色时，系统颜色将用于覆盖某些主题颜色。[colorScheme]、[textTheme]、[elevatedButtonTheme]、[outlinedButtonTheme]、[textButtonTheme]、[filledButtonTheme] 和 [floatingActionButtonTheme] 都会被系统颜色覆盖。

另请参阅：

- [ThemeData.from]，根据 [ColorScheme] 创建 ThemeData。
- [ThemeData.light]，创建默认的浅色主题。
- [ThemeData.dark]，创建默认的深色主题。
- [ColorScheme.fromSeed]，用于根据种子颜色创建 [ColorScheme]。

### dark

```dart
ThemeData.dark({bool? useMaterial3})
```

默认的深色主题。

此主题不包含文本几何信息。相反，应使用 [ThemeData.localize] 为该主题应用文本几何信息本地化。

### fallback

```dart
ThemeData.fallback({bool? useMaterial3})
```

默认的颜色主题。与 [ThemeData.light] 相同。

当没有指定任何主题时，[Theme.of] 会使用此主题。

此主题不包含文本几何信息。相反，应使用 [ThemeData.localize] 为该主题应用文本几何信息本地化。

大多数应用会使用 [Theme.of]，它提供了正确的本地化文本几何信息。

### from

```dart
ThemeData.from({
  required ColorScheme colorScheme,
  TextTheme? textTheme,
  bool? useMaterial3,
})
```

根据给定 [colorScheme] 中的颜色，以及可选 [textTheme] 的文本样式创建一个 [ThemeData]。

如果 [colorScheme].brightness 为 [Brightness.dark]，[ThemeData.applyElevationOverlayColor] 将被设置为 true，以支持 Material 深色主题中通过在表面颜色之上叠加半透明 onSurface 颜色来表示阴影高度的方式。

这是为应用设置主题的推荐方法。展望未来，我们将逐步把所有组件的实现转换为只使用 [ColorScheme] 中的颜色或由其派生的颜色。

<callout-box>

此示例将设置一个使用基线 Material Design 浅色和深色主题的应用。

```dart
MaterialApp(
  theme: ThemeData.from(colorScheme: const ColorScheme.light()),
  darkTheme: ThemeData.from(colorScheme: const ColorScheme.dark()),
)
```

</callout-box>

有关如何选取合适颜色的更多讨论，请参阅 <https://material.io/design/color/>。

### light

```dart
ThemeData.light({bool? useMaterial3})
```

默认的浅色主题。

此主题不包含文本几何信息。相反，应使用 [ThemeData.localize] 为该主题应用文本几何信息本地化。

### raw

```dart
const ThemeData.raw({
  required Map<Type, Adaptation<Object>> adaptationMap,
  required bool applyElevationOverlayColor,
  required NoDefaultCupertinoThemeData? cupertinoOverrideTheme,
  required Map<Object, ThemeExtension<dynamic>> extensions,
  required InputDecorationThemeData inputDecorationTheme,
  required MaterialTapTargetSize materialTapTargetSize,
  required PageTransitionsTheme pageTransitionsTheme,
  required TargetPlatform platform,
  required ScrollbarThemeData scrollbarTheme,
  required InteractiveInkFeatureFactory splashFactory,
  required bool useMaterial3,
  required VisualDensity visualDensity,
  required ColorScheme colorScheme,
  required Color canvasColor,
  required Color cardColor,
  required Color disabledColor,
  required Color dividerColor,
  required Color focusColor,
  required Color highlightColor,
  required Color hintColor,
  required Color hoverColor,
  required Color primaryColor,
  required Color primaryColorDark,
  required Color primaryColorLight,
  required Color scaffoldBackgroundColor,
  required Color secondaryHeaderColor,
  required Color shadowColor,
  required Color splashColor,
  required Color unselectedWidgetColor,
  required IconThemeData iconTheme,
  required IconThemeData primaryIconTheme,
  required TextTheme primaryTextTheme,
  required TextTheme textTheme,
  required Typography typography,
  required ActionIconThemeData? actionIconTheme,
  required AppBarThemeData appBarTheme,
  required BadgeThemeData badgeTheme,
  required MaterialBannerThemeData bannerTheme,
  required BottomAppBarThemeData bottomAppBarTheme,
  required BottomNavigationBarThemeData bottomNavigationBarTheme,
  required BottomSheetThemeData bottomSheetTheme,
  required ButtonThemeData buttonTheme,
  required CardThemeData cardTheme,
  required CarouselViewThemeData carouselViewTheme,
  required CheckboxThemeData checkboxTheme,
  required ChipThemeData chipTheme,
  required DataTableThemeData dataTableTheme,
  required DatePickerThemeData datePickerTheme,
  required DialogThemeData dialogTheme,
  required DividerThemeData dividerTheme,
  required DrawerThemeData drawerTheme,
  required DropdownMenuThemeData dropdownMenuTheme,
  required ElevatedButtonThemeData elevatedButtonTheme,
  required ExpansionTileThemeData expansionTileTheme,
  required FilledButtonThemeData filledButtonTheme,
  required FloatingActionButtonThemeData floatingActionButtonTheme,
  required IconButtonThemeData iconButtonTheme,
  required ListTileThemeData listTileTheme,
  required MenuBarThemeData menuBarTheme,
  required MenuButtonThemeData menuButtonTheme,
  required MenuThemeData menuTheme,
  required NavigationBarThemeData navigationBarTheme,
  required NavigationDrawerThemeData navigationDrawerTheme,
  required NavigationRailThemeData navigationRailTheme,
  required OutlinedButtonThemeData outlinedButtonTheme,
  required PopupMenuThemeData popupMenuTheme,
  required ProgressIndicatorThemeData progressIndicatorTheme,
  required RadioThemeData radioTheme,
  required SearchBarThemeData searchBarTheme,
  required SearchViewThemeData searchViewTheme,
  required SegmentedButtonThemeData segmentedButtonTheme,
  required SliderThemeData sliderTheme,
  required SnackBarThemeData snackBarTheme,
  required SwitchThemeData switchTheme,
  required TabBarThemeData tabBarTheme,
  required TextButtonThemeData textButtonTheme,
  required TextSelectionThemeData textSelectionTheme,
  required TimePickerThemeData timePickerTheme,
  required ToggleButtonsThemeData toggleButtonsTheme,
  required TooltipThemeData tooltipTheme,
  @Deprecated(
    'Use OverflowBar instead. '
    'This feature was deprecated after v3.21.0-10.0.pre.',
  )
  ButtonBarThemeData? buttonBarTheme,
  required Color dialogBackgroundColor,
  required Color indicatorColor,
})
```

根据一组精确的取值创建一个 [ThemeData]。大多数取值都必须指定。除 [cupertinoOverrideTheme] 和已弃用的成员外，其余取值也都必须非空。

此构造函数很少会被直接使用。它由 [lerp] 使用，用于基于两个通过 [ThemeData] 构造函数创建的主题生成中间主题。

## 静态方法

### estimateBrightnessForColor

```dart
Brightness estimateBrightnessForColor(Color color)
```

判断给定的 [Color] 是 [Brightness.light] 还是 [Brightness.dark]。

此方法将给定颜色的亮度与符合 Material Design 规范的阈值进行比较。

### lerp

```dart
ThemeData lerp(ThemeData a, ThemeData b, double t)
```

在两个主题之间做线性插值。

{@macro dart.ui.shadow.lerp}

### localize

```dart
ThemeData localize(ThemeData baseTheme, TextTheme localTextGeometry)
```

通过将 [localTextGeometry] 主题提供的文本几何信息与 [baseTheme] 合并，返回一个新的主题。

对于 [baseTheme] 中 [TextStyle.inherit] 设置为 true 的文本样式，返回主题的文本样式会继承 [localTextGeometry] 的几何属性。生成的文本样式的 [TextStyle.inherit] 会被设置为 [localTextGeometry] 提供的值。

## 实例属性

### actionIconTheme

用于自定义 [BackButtonIcon]、[CloseButtonIcon]、[DrawerButtonIcon] 或 [EndDrawerButtonIcon] 图标的主题。

### adaptationMap

一个包含此主题各项适配（adaptation）的映射。条目的键是适配的类型，值是适配本身。

要获取某项适配，请使用 [getAdaptation]。

### appBarTheme

用于自定义 [AppBar] 的颜色、阴影高度（elevation）、亮度、iconTheme 和 textTheme 的主题。

### applyElevationOverlayColor

在 Material 表面上应用一层半透明的叠加颜色，以在深色主题中表示阴影高度。

如果 [useMaterial3] 为 true，此标志将被忽略，因为 Material 3 使用一个新的 [Material.surfaceTintColor] 来创建叠加层。此标志仅用于 Material 2 深色主题的阴影高度叠加层。

在深色主题中，Material 投影可能很难看清，因此除了阴影之外，表面的阴影高度还应该通过"叠加层（overlay）"来体现。随着组件阴影高度的增加，叠加层的不透明度也会增加。[applyElevationOverlayColor] 用于为深色主题开启或关闭此叠加层的应用。

如果为 true 且 [brightness] 为 [Brightness.dark]，将在具有 [ColorScheme.surface] 颜色的 [Material] 组件之上，叠加一层半透明版本的 [ColorScheme.onSurface]。透明度的高低根据 Material 深色主题规范，基于 [Material.elevation] 确定。

如果为 false，表面颜色将保持不变。

默认值为 false，以便与 Material 深色主题规范发布之前构建的应用保持向后兼容。对于任何 [brightness] 为 [Brightness.dark] 的主题，新应用应将其设置为 true。

另请参阅：

- [Material.elevation]，影响叠加颜色的透明度高低。
- [ElevationOverlay.applyOverlay]，[Material] 使用它将叠加颜色应用到其表面颜色上。
- <https://material.io/design/color/dark-theme.html>，规定了该叠加层应如何应用。

### badgeTheme

用于自定义 [Badge] 颜色的主题。

### bannerTheme

用于自定义 [MaterialBanner] 颜色和文本样式的主题。

### bottomAppBarTheme

用于自定义 [BottomAppBar] 的形状、阴影高度和颜色的主题。

### bottomNavigationBarTheme

用于自定义 [BottomNavigationBar] 组件外观和布局的主题。

### bottomSheetTheme

用于自定义底部工作表颜色、阴影高度和形状的主题。

### brightness

无设置器
整体主题的亮度。

如果主题使用 [Brightness.light] 构造，[textTheme] 的默认 [TextStyle] 颜色为黑色；如果使用 [Brightness.dark] 构造，则为白色。

### buttonBarTheme

无设置器
用于自定义 [ButtonBar] 组件外观和布局的主题。

### buttonTheme

定义按钮组件（如 [DropdownButton] 和 [ButtonBar]）的默认配置。

### canvasColor

[MaterialType.canvas] 类型 [Material] 的默认颜色。

### cardColor

[Material] 用作 [Card] 时的颜色。

### cardTheme

用于渲染 [Card] 的颜色和样式。

这是 [CardTheme.of] 返回的取值。

### carouselViewTheme

用于自定义 [CarouselView] 组件外观和布局的主题。

### checkboxTheme

用于自定义 [Checkbox] 组件外观和布局的主题。

### chipTheme

用于渲染 [Chip] 的颜色和样式。

这是 [ChipTheme.of] 返回的取值。

### colorScheme

{@macro material_ui.color_scheme.ColorScheme}

此属性比主题中那组高度具体的颜色（如 [cardColor]、[canvasColor] 等）添加得晚得多。新组件可以完全基于 [colorScheme] 定义。现有组件将逐步迁移到它，只要迁移过程不会造成重大的向后兼容性破坏。

### cupertinoOverrideTheme

从 Material [ThemeData] 适配而来的 [CupertinoThemeData] 中，需要覆盖的组成部分。

默认情况下，[cupertinoOverrideTheme] 为 null，Material [Theme] 的 Cupertino 后代组件会遵循一个由 Material [ThemeData] 派生而来的 [CupertinoTheme]。例如，[ThemeData] 的 [ColorScheme] 也会影响 [CupertinoThemeData] 的 `primaryColor` 等属性。

这种针对 [CupertinoThemeData] 各个属性的级联效果，可以使用此 [cupertinoOverrideTheme] 的属性来覆盖。

### dataTableTheme

用于自定义 [DataTable] 组件外观和布局的主题。

### datePickerTheme

用于自定义 [DatePickerDialog] 组件外观和布局的主题。

### dialogBackgroundColor

[Dialog] 元素的背景色。

### dialogTheme

用于自定义对话框形状的主题。

### disabledColor

用于不可操作组件的颜色，无论其处于何种状态。例如已禁用的复选框（无论其是选中还是未选中状态）。

### dividerColor

[Divider] 和 [PopupMenuDivider] 的颜色，也用于 [ListTile] 之间、[DataTable] 的行之间等场景。

要创建使用此颜色的合适 [BorderSide]，可以考虑使用 [Divider.createBorderSide]。

### dividerTheme

用于自定义 [Divider]、[VerticalDivider] 等的颜色、粗细和缩进的主题。

### drawerTheme

用于自定义 [Drawer] 组件外观和布局的主题。

### dropdownMenuTheme

用于自定义 [DropdownMenu] 组件外观和布局的主题。

### elevatedButtonTheme

用于自定义 [ElevatedButton] 外观和内部布局的主题。

### expansionTileTheme

用于自定义 [ExpansionTile] 视觉属性的主题。

### extensions

此主题的任意附加内容。

要定义扩展，请向 [ThemeData.new] 或 [copyWith] 传入一个包含一个或多个 [ThemeExtension] 子类的 [Iterable]。

要获取某个扩展，请使用 [extension]。

<callout-box>

此示例展示了如何创建并使用一个定义了两种颜色的 [ThemeExtension] 子类。

{@macro material_ui.dartpad_guide}

{@example /example/lib/theme/theme_extension.1.dart#body}

</callout-box>

另请参阅：

- [extension]，一个用于获取特定扩展的便捷函数。

### filledButtonTheme

用于自定义 [FilledButton] 外观和内部布局的主题。

### floatingActionButtonTheme

用于自定义 [FloatingActionButton] 的形状、阴影高度和颜色的主题。

### focusColor

用于指示组件已获得输入焦点的焦点颜色。

### highlightColor

墨水飞溅（ink splash）动画期间使用的高亮颜色，也用于指示菜单中的某一项已被选中。

### hintColor

用于提示文本或占位文本（例如 [TextField] 中）的颜色。

### hoverColor

用于指示指针正悬停在组件上的悬停颜色。

### iconButtonTheme

用于自定义 [IconButton] 外观和内部布局的主题。

### iconTheme

一种与卡片和画布颜色形成对比的图标主题。

### indicatorColor

标签栏中选中标签指示器的颜色。

### inputDecorationTheme

[InputDecorator]、[TextField] 和 [TextFormField] 的默认 [InputDecoration] 取值基于此主题。

参见 [InputDecoration.applyDefaults]。

### listTileTheme

用于自定义 [ListTile] 组件外观的主题。

### materialTapTargetSize

配置某些 Material 组件的点击测试尺寸。

默认使用与 [platform] 相匹配的尺寸：移动平台上为 [MaterialTapTargetSize.padded]，桌面平台上为 [MaterialTapTargetSize.shrinkWrap]。

### menuBarTheme

用于自定义 [MenuBar] 组件创建的菜单栏的颜色、形状、阴影高度及其他 [MenuStyle] 方面的主题。

### menuButtonTheme

用于自定义 [SubmenuButton] 或 [MenuItemButton] 创建的级联菜单按钮的颜色、形状、阴影高度和文本样式的主题。

### menuTheme

用于自定义 [SubmenuButton] 组件创建的菜单的颜色、形状、阴影高度及其他 [MenuStyle] 属性的主题。

### navigationBarTheme

用于自定义 [NavigationBar] 的背景色、文本样式和图标主题的主题。

### navigationDrawerTheme

用于自定义 [NavigationDrawer] 的背景色、文本样式和图标主题的主题。

### navigationRailTheme

用于自定义 [NavigationRail] 的背景色、阴影高度、文本样式和图标主题的主题。

### outlinedButtonTheme

用于自定义 [OutlinedButton] 外观和内部布局的主题。

### pageTransitionsTheme

针对每个 [TargetPlatform] 的默认 [MaterialPageRoute] 转场效果。

[MaterialPageRoute.buildTransitions] 会委托给特定于 [platform] 的 [PageTransitionsBuilder]。如果找不到匹配的构建器，将使用 platform 为 null 的构建器。

### platform

Material 组件应适配的目标平台。

默认使用 [defaultTargetPlatform] 暴露的当前平台。应使用此属性根据平台惯例设置界面元素的样式。

Material 库中的组件应通过 [Theme.of] 使用此 getter，以确定当前平台，从而模拟平台行为（例如滚动或触觉反馈效果）。试图模拟底层平台的更低层组件和渲染对象，可以直接依赖 [defaultTargetPlatform]，或者可能需要将目标平台作为参数提供。只有在确实需要准确了解当前平台、且不允许有任何覆盖时（例如即将调用某个系统 API 时），才应直接使用 [dart:io.Platform] 对象。

在测试环境中，无论宿主平台是什么，返回的平台都是 [TargetPlatform.android]。（之所以选择 Android，是因为最初编写测试时假定的是类 Android 行为，之后才为其他平台添加了适配。）测试可以通过将 [Theme] 的 [platform] 显式设置为另一个 [TargetPlatform] 取值，或设置 [debugDefaultTargetPlatformOverride] 来检查其他平台的行为。

决定 [typography] 和 [materialTapTargetSize] 的默认值。

### popupMenuTheme

用于自定义弹出菜单颜色、形状、阴影高度和文本样式的主题。

### primaryColor

应用主要部分（工具栏、标签栏等）的背景色。

主题的 [colorScheme] 属性包含 [ColorScheme.primary]，以及一个与主色形成良好对比、名为 [ColorScheme.onPrimary] 的颜色。基于主题的 [colorScheme] 来配置应用视觉效果可能会更简单。

### primaryColorDark

[primaryColor] 的深色版本。

### primaryColorLight

[primaryColor] 的浅色版本。

### primaryIconTheme

一种与主色形成对比的图标主题。

### primaryTextTheme

一种与主色形成对比的文本主题。

### progressIndicatorTheme

用于自定义 [ProgressIndicator] 组件外观和布局的主题。

### radioTheme

用于自定义 [Radio] 组件外观和布局的主题。

### scaffoldBackgroundColor

作为 [Scaffold] 底层的 [Material] 的默认颜色。通常是应用或应用内某个页面的背景色。

### scrollbarTheme

用于自定义 [Scrollbar] 的颜色、粗细和形状的主题。

### searchBarTheme

用于自定义 [SearchBar] 组件外观和布局的主题。

### searchViewTheme

用于自定义 [SearchAnchor] 组件创建的搜索视图外观和布局的主题。

### secondaryHeaderColor

[PaginatedDataTable] 存在选中行时表头的颜色。

### segmentedButtonTheme

用于自定义 [SegmentedButton] 组件外观和布局的主题。

### shadowColor

[Material] 组件用于绘制阴影高度投影的颜色。

默认为完全不透明的黑色。

在深色主题中，阴影可能很难看清，因此除了阴影之外，表面的阴影高度还应该通过"叠加层"来渲染。随着组件阴影高度的增加，叠加层的不透明度也会增加。[applyElevationOverlayColor] 属性用于为深色主题开启或关闭阴影高度叠加层。

### sliderTheme

用于自定义 [Slider] 组件外观和布局的主题。

### snackBarTheme

用于自定义 [SnackBar] 的颜色、形状、阴影高度和行为的主题。

### splashColor

墨水飞溅效果的颜色。

另请参阅：

- [splashFactory]，定义了飞溅效果的外观。

### splashFactory

定义 [InkWell] 和 [InkResponse] 产生的墨水飞溅效果的外观。

另请参阅：

- [InkSplash.splashFactory]，定义了默认的飞溅效果。
- [InkRipple.splashFactory]，定义了一种比默认效果扩散更剧烈的飞溅效果。
- [InkSparkle.splashFactory]，定义了一种更剧烈、更自然、带闪烁效果的飞溅效果。

### switchTheme

用于自定义 [Switch] 组件外观和布局的主题。

### tabBarTheme

用于自定义标签栏指示器尺寸、形状和颜色的主题。

### textButtonTheme

用于自定义 [TextButton] 外观和内部布局的主题。

### textSelectionTheme

用于自定义 [TextField] 和 [SelectableText] 组件中文本选择外观的主题。

### textTheme

一种与卡片和画布颜色形成对比的文本颜色。

### timePickerTheme

用于自定义时间选择器组件外观和布局的主题。

### toggleButtonsTheme

用于自定义 [ToggleButtons] 组件外观和布局的主题。

### tooltipTheme

用于自定义 [Tooltip] 组件外观和布局的主题。

### typography

用于配置 [textTheme] 的颜色和几何信息 [TextTheme] 取值。

默认使用与 [platform] 相匹配的排版方式。

### unselectedWidgetColor

用于组件处于未激活（但已启用）状态时的颜色。例如未选中的复选框。另请参阅 [disabledColor]。

### useMaterial3

一个临时标志，可用于选择退出 Material 3 特性。

此标志默认为 _true_。如果为 false，组件将继续使用 Material 2 的颜色、排版和其他特性。

从长远来看，此标志最终会被弃用，届时将只支持 Material 3。我们建议应用尽快迁移到 Material 3。在迁移完成之前，可以将此标志设置为 false。

## 默认值

如果在 _构造_ [ThemeData] 时将 [useMaterial3] 设置为 true，某些属性会获得更新后的默认值。但是，将 [useMaterial3] 设置为 true 调用 [ThemeData.copyWith] 方法时，_不会_ 改变生成的 [ThemeData] 中的这些属性。

<style>table,td,th { border-collapse: collapse; padding: 0.45em; } td { border: 1px solid }</style>

| Property | Material 3 default | Material 2 default | | :-------------- | :----------------------------- | :----------------------------- | | [colorScheme] | M3 baseline light color scheme | M2 baseline light color scheme | | [typography] | [Typography.material2021] | [Typography.material2014] | | [splashFactory] | [InkSparkle]* or [InkRipple] | [InkSplash] |

\* 如果目标平台是 Android 且应用未运行在 Web 上；否则会回退使用 [InkRipple]。

如果 [brightness] 为 [Brightness.dark]，默认配色方案将根据 [useMaterial3] 的取值，为 M3 基线深色配色方案或 M2 基线深色配色方案。

## 受影响的组件

此标志会影响样式和组件。

### 样式

- 颜色：[ColorScheme]、[Material]（见上表）
- 形状：（见下方组件列表）
- 排版：[Typography]（见上表）

### 组件

- 徽标：[Badge]
- 底部应用栏：[BottomAppBar]
- 底部工作表：[BottomSheet]
- 按钮
- 常用按钮：[ElevatedButton]、[FilledButton]、[FilledButton.tonal]、[OutlinedButton]、[TextButton]
- 悬浮操作按钮：[FloatingActionButton]、[FloatingActionButton.extended]
- 图标按钮：[IconButton]、[IconButton.filled]（_新增_）、[IconButton.filledTonal]、[IconButton.outlined]
- 分段按钮：[SegmentedButton]（取代 [ToggleButtons]）
- 卡片：[Card]
- 复选框：[Checkbox]、[CheckboxListTile]
- 纸片（Chip）：
- [ActionChip]（用于辅助和建议类纸片），
- [FilterChip]、[ChoiceChip]（用于单选过滤纸片），
- [InputChip]
- 日期选择器：[showDatePicker]、[showDateRangePicker]、[DatePickerDialog]、[DateRangePickerDialog]、[InputDatePickerFormField]
- 对话框：[AlertDialog]、[Dialog.fullscreen]
- 分割线：[Divider]、[VerticalDivider]
- 列表：[ListTile]
- 菜单：[MenuAnchor]、[DropdownMenu]、[MenuBar]
- 导航栏：[NavigationBar]（取代 [BottomNavigationBar]）
- 导航抽屉：[NavigationDrawer]（取代 [Drawer]）
- 导航侧栏：[NavigationRail]
- 进度指示器：[CircularProgressIndicator]、[LinearProgressIndicator]
- 单选按钮：[Radio]、[RadioListTile]
- 搜索：[SearchBar]、[SearchAnchor]，
- Snack bar：[SnackBar]
- 滑块：[Slider]、[RangeSlider]
- 开关：[Switch]、[SwitchListTile]
- 标签页：[TabBar]、[TabBar.secondary]
- 文本框：[TextField] 及其 [InputDecoration]
- 时间选择器：[showTimePicker]、[TimePickerDialog]
- 顶部应用栏：[AppBar]、[SliverAppBar]、[SliverAppBar.medium]、[SliverAppBar.large]

此外，此标志还会启用 Android 12 中引入的特性。

- 拉伸过度滚动效果：[MaterialScrollBehavior]
- 涟漪效果：`splashFactory`（见上表）

另请参阅：

- [Material 3 规范](https://m3.material.io/)。

### visualDensity

用于指定各种界面组件紧凑程度的密度值。

{@template material_ui.themedata.visualDensity}
在界面语境中，密度指的是界面元素在垂直和水平方向上的"紧凑程度"。它是无量纲的，因为对不同的界面元素来说其含义各不相同。对于按钮，它影响按钮居中标签周围的间距；对于列表，它影响列表条目基线之间的距离。

通常密度取值为整数，但也可以使用范围内的任意值。取值范围为 [VisualDensity.minimumDensity]（即 -4）到 [VisualDensity.maximumDensity]（即 4），包含两端；负值表示更密集、更紧凑的界面，正值表示更松散、更宽展的界面。如果某个组件不支持给定的取值，会将其钳制到最接近的受支持值。

垂直和水平密度的默认值均为零，对应 Material Design 规范中组件的默认视觉密度。

作为经验法则，密度每变化 1 或 -1，对应 4 个逻辑像素。但这并非严格的对应关系，因为各组件会根据自身需求适当地解读密度取值。

较大的值意味着间距增加（更松散），较小的值意味着间距减少（更紧凑）。

在 Material Design 3 中，[visualDensity] 不会覆盖以下组件的默认视觉效果，这些组件在所有平台上都固定使用 [VisualDensity.standard]：

- [IconButton]——要覆盖 [IconButton.visualDensity] 的默认值，请改用 [ThemeData.iconButtonTheme]。
- [Checkbox]——要覆盖 [Checkbox.visualDensity] 的默认值，请改用 [ThemeData.checkboxTheme]。
  {@endtemplate}

## 实例方法

### copyWith

```dart
ThemeData copyWith({
  Iterable<Adaptation<Object>>? adaptations,
  bool? applyElevationOverlayColor,
  NoDefaultCupertinoThemeData? cupertinoOverrideTheme,
  Iterable<ThemeExtension<dynamic>>? extensions,
  Object? inputDecorationTheme,
  MaterialTapTargetSize? materialTapTargetSize,
  PageTransitionsTheme? pageTransitionsTheme,
  TargetPlatform? platform,
  ScrollbarThemeData? scrollbarTheme,
  InteractiveInkFeatureFactory? splashFactory,
  VisualDensity? visualDensity,
  ColorScheme? colorScheme,
  Brightness? brightness,
  Color? canvasColor,
  Color? cardColor,
  Color? disabledColor,
  Color? dividerColor,
  Color? focusColor,
  Color? highlightColor,
  Color? hintColor,
  Color? hoverColor,
  Color? primaryColor,
  Color? primaryColorDark,
  Color? primaryColorLight,
  Color? scaffoldBackgroundColor,
  Color? secondaryHeaderColor,
  Color? shadowColor,
  Color? splashColor,
  Color? unselectedWidgetColor,
  IconThemeData? iconTheme,
  IconThemeData? primaryIconTheme,
  TextTheme? primaryTextTheme,
  TextTheme? textTheme,
  Typography? typography,
  ActionIconThemeData? actionIconTheme,
  Object? appBarTheme,
  BadgeThemeData? badgeTheme,
  MaterialBannerThemeData? bannerTheme,
  BottomAppBarThemeData? bottomAppBarTheme,
  BottomNavigationBarThemeData? bottomNavigationBarTheme,
  BottomSheetThemeData? bottomSheetTheme,
  ButtonThemeData? buttonTheme,
  CardThemeData? cardTheme,
  CarouselViewThemeData? carouselViewTheme,
  CheckboxThemeData? checkboxTheme,
  ChipThemeData? chipTheme,
  DataTableThemeData? dataTableTheme,
  DatePickerThemeData? datePickerTheme,
  DialogThemeData? dialogTheme,
  DividerThemeData? dividerTheme,
  DrawerThemeData? drawerTheme,
  DropdownMenuThemeData? dropdownMenuTheme,
  ElevatedButtonThemeData? elevatedButtonTheme,
  ExpansionTileThemeData? expansionTileTheme,
  FilledButtonThemeData? filledButtonTheme,
  FloatingActionButtonThemeData? floatingActionButtonTheme,
  IconButtonThemeData? iconButtonTheme,
  ListTileThemeData? listTileTheme,
  MenuBarThemeData? menuBarTheme,
  MenuButtonThemeData? menuButtonTheme,
  MenuThemeData? menuTheme,
  NavigationBarThemeData? navigationBarTheme,
  NavigationDrawerThemeData? navigationDrawerTheme,
  NavigationRailThemeData? navigationRailTheme,
  OutlinedButtonThemeData? outlinedButtonTheme,
  PopupMenuThemeData? popupMenuTheme,
  ProgressIndicatorThemeData? progressIndicatorTheme,
  RadioThemeData? radioTheme,
  SearchBarThemeData? searchBarTheme,
  SearchViewThemeData? searchViewTheme,
  SegmentedButtonThemeData? segmentedButtonTheme,
  SliderThemeData? sliderTheme,
  SnackBarThemeData? snackBarTheme,
  SwitchThemeData? switchTheme,
  TabBarThemeData? tabBarTheme,
  TextButtonThemeData? textButtonTheme,
  TextSelectionThemeData? textSelectionTheme,
  TimePickerThemeData? timePickerTheme,
  ToggleButtonsThemeData? toggleButtonsTheme,
  TooltipThemeData? tooltipTheme,
  @Deprecated(
    'Use a ThemeData constructor (.from, .light, or .dark) instead. '
    'These constructors all have a useMaterial3 argument, '
    'and they set appropriate default values based on its value. '
    'See the useMaterial3 API documentation for full details. '
    'This feature was deprecated after v3.13.0-0.2.pre.',
  )
  bool? useMaterial3,
  @Deprecated(
    'Use OverflowBar instead. '
    'This feature was deprecated after v3.21.0-10.0.pre.',
  )
  ButtonBarThemeData? buttonBarTheme,
  @Deprecated(
    'Use DialogThemeData.backgroundColor instead. '
    'This feature was deprecated after v3.27.0-0.1.pre.',
  )
  Color? dialogBackgroundColor,
  @Deprecated(
    'Use TabBarThemeData.indicatorColor instead. '
    'This feature was deprecated after v3.28.0-1.0.pre.',
  )
  Color? indicatorColor,
})
```

创建此主题的一份副本，并用给定的取值替换相应字段。

[brightness] 值会应用到 [colorScheme]。

### extension

```dart
T? extension()
```

用于从 [extensions] 中获取特定的 [ThemeExtension]。

使用 `Theme.of(context).extension<MyThemeExtension>()` 获取。

有关交互式示例，请参阅 [extensions]。

### getAdaptation

```dart
Adaptation<T>? getAdaptation()
```

用于从 [adaptationMap] 中获取特定的 [Adaptation]。

要获取某项适配，请使用 `Theme.of(context).getAdaptation<MyAdaptation>()`。
