---
title: ThemeData
slug: ThemeData-class
---

Defines the configuration of the overall visual [Theme] for a [MaterialApp] or a widget subtree within the app.

The [MaterialApp] theme property can be used to configure the appearance of the entire app. Widget subtrees within an app can override the app's theme by including a [Theme] widget at the top of the subtree.

Widgets whose appearance should align with the overall theme can obtain the current theme's configuration with [Theme.of]. Material components typically depend exclusively on the [colorScheme] and [textTheme]. These properties are guaranteed to have non-null values.

The static [Theme.of] method finds the [ThemeData] value specified for the nearest [BuildContext] ancestor. This lookup is inexpensive, essentially just a single HashMap access. It can sometimes be a little confusing because [Theme.of] can not see a [Theme] widget that is defined in the current build method's context. To overcome that, create a new custom widget for the subtree that appears below the new [Theme], or insert a widget that creates a new BuildContext, like [Builder].

<callout-box>

This example demonstrates how a typical [MaterialApp] specifies and uses a custom [Theme]. The theme's [ColorScheme] is based on a single "seed" color and configures itself to match the platform's current light or dark color configuration. The theme overrides the default configuration of [FloatingActionButton] to show how to customize the appearance a class of components.

{@macro material_ui.dartpad_guide}

{@example /example/lib/theme_data/theme_data.0.dart#body}

</callout-box>

See <https://material.io/design/color/> for more discussion on how to pick the right colors.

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

Create a [ThemeData] that's used to configure a [Theme].

The [colorScheme] and [textTheme] are used by the Material components to compute default values for visual properties. The API documentation for each component widget explains exactly how the defaults are computed.

When providing a [ColorScheme], apps can either provide one directly with the [colorScheme] parameter, or have one generated for them by using the [colorSchemeSeed] and [brightness] parameters. A generated color scheme will be based on the tones of [colorSchemeSeed] and all of its contrasting color will meet accessibility guidelines for readability. (See [ColorScheme.fromSeed] for more details.)

If the app wants to customize a generated color scheme, it can use [ColorScheme.fromSeed] directly and then [ColorScheme.copyWith] on the result to override any colors that need to be replaced. The result of this can be used as the [colorScheme] directly.

For historical reasons, instead of using a [colorSchemeSeed] or [colorScheme], you can provide either a [primaryColor] or [primarySwatch] to construct the [colorScheme], but the results will not be as complete as when using generation from a seed color.

If [colorSchemeSeed] is non-null then [colorScheme], [primaryColor] and [primarySwatch] must all be null.

The [textTheme] [TextStyle] colors are black if the color scheme's brightness is [Brightness.light], and white for [Brightness.dark].

To override the appearance of specific components, provide a component theme parameter like [sliderTheme], [toggleButtonsTheme], or [bottomNavigationBarTheme].

When [useSystemColors] is true and the platform supports system colors, then the system colors will be used to override certain theme colors. The [colorScheme], [textTheme], [elevatedButtonTheme], [outlinedButtonTheme], [textButtonTheme], [filledButtonTheme], and [floatingActionButtonTheme] are overridden by the system colors.

See also:

- [ThemeData.from], which creates a ThemeData from a [ColorScheme].
- [ThemeData.light], which creates the default light theme.
- [ThemeData.dark], which creates the default dark theme.
- [ColorScheme.fromSeed], which is used to create a [ColorScheme] from a seed color.

### dark

```dart
ThemeData.dark({bool? useMaterial3})
```

A default dark theme.

This theme does not contain text geometry. Instead, it is expected that this theme is localized using text geometry using [ThemeData.localize].

### fallback

```dart
ThemeData.fallback({bool? useMaterial3})
```

The default color theme. Same as [ThemeData.light].

This is used by [Theme.of] when no theme has been specified.

This theme does not contain text geometry. Instead, it is expected that this theme is localized using text geometry using [ThemeData.localize].

Most applications would use [Theme.of], which provides correct localized text geometry.

### from

```dart
ThemeData.from({
  required ColorScheme colorScheme,
  TextTheme? textTheme,
  bool? useMaterial3,
})
```

Create a [ThemeData] based on the colors in the given [colorScheme] and text styles of the optional [textTheme].

If [colorScheme].brightness is [Brightness.dark] then [ThemeData.applyElevationOverlayColor] will be set to true to support the Material dark theme method for indicating elevation by applying a semi-transparent onSurface color on top of the surface color.

This is the recommended method to theme your application. As we move forward we will be converting all the widget implementations to only use colors or colors derived from those in [ColorScheme].

<callout-box>

This example will set up an application to use the baseline Material Design light and dark themes.

```dart
MaterialApp(
  theme: ThemeData.from(colorScheme: const ColorScheme.light()),
  darkTheme: ThemeData.from(colorScheme: const ColorScheme.dark()),
)
```

</callout-box>

See <https://material.io/design/color/> for more discussion on how to pick the right colors.

### light

```dart
ThemeData.light({bool? useMaterial3})
```

A default light theme.

This theme does not contain text geometry. Instead, it is expected that this theme is localized using text geometry using [ThemeData.localize].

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

Create a [ThemeData] given a set of exact values. Most values must be specified. They all must also be non-null except for [cupertinoOverrideTheme], and deprecated members.

This will rarely be used directly. It is used by [lerp] to create intermediate themes based on two themes created with the [ThemeData] constructor.

## 静态方法

### estimateBrightnessForColor

```dart
Brightness estimateBrightnessForColor(Color color)
```

Determines whether the given [Color] is [Brightness.light] or [Brightness.dark].

This compares the luminosity of the given color to a threshold value that matches the Material Design specification.

### lerp

```dart
ThemeData lerp(ThemeData a, ThemeData b, double t)
```

Linearly interpolate between two themes.

{@macro dart.ui.shadow.lerp}

### localize

```dart
ThemeData localize(ThemeData baseTheme, TextTheme localTextGeometry)
```

Returns a new theme built by merging the text geometry provided by the [localTextGeometry] theme with the [baseTheme].

For those text styles in the [baseTheme] whose [TextStyle.inherit] is set to true, the returned theme's text styles inherit the geometric properties of [localTextGeometry]. The resulting text styles' [TextStyle.inherit] is set to those provided by [localTextGeometry].

## 实例属性

### actionIconTheme

A theme for customizing icons of [BackButtonIcon], [CloseButtonIcon], [DrawerButtonIcon], or [EndDrawerButtonIcon].

### adaptationMap

A map which contains the adaptations for the theme. The entry's key is the type of the adaptation; the value is the adaptation itself.

To obtain an adaptation, use [getAdaptation].

### appBarTheme

A theme for customizing the color, elevation, brightness, iconTheme and textTheme of [AppBar]s.

### applyElevationOverlayColor

Apply a semi-transparent overlay color on Material surfaces to indicate elevation for dark themes.

If [useMaterial3] is true, then this flag is ignored as there is a new [Material.surfaceTintColor] used to create an overlay for Material 3. This flag is meant only for the Material 2 elevation overlay for dark themes.

Material drop shadows can be difficult to see in a dark theme, so the elevation of a surface should be portrayed with an "overlay" in addition to the shadow. As the elevation of the component increases, the overlay increases in opacity. [applyElevationOverlayColor] turns the application of this overlay on or off for dark themes.

If true and [brightness] is [Brightness.dark], a semi-transparent version of [ColorScheme.onSurface] will be applied on top of [Material] widgets that have a [ColorScheme.surface] color. The level of transparency is based on [Material.elevation] as per the Material Dark theme specification.

If false the surface color will be used unmodified.

Defaults to false in order to maintain backwards compatibility with apps that were built before the Material Dark theme specification was published. New apps should set this to true for any themes where [brightness] is [Brightness.dark].

See also:

- [Material.elevation], which effects the level of transparency of the overlay color.
- [ElevationOverlay.applyOverlay], which is used by [Material] to apply the overlay color to its surface color.
- <https://material.io/design/color/dark-theme.html>, which specifies how the overlay should be applied.

### badgeTheme

A theme for customizing the color of [Badge]s.

### bannerTheme

A theme for customizing the color and text style of a [MaterialBanner].

### bottomAppBarTheme

A theme for customizing the shape, elevation, and color of a [BottomAppBar].

### bottomNavigationBarTheme

A theme for customizing the appearance and layout of [BottomNavigationBar] widgets.

### bottomSheetTheme

A theme for customizing the color, elevation, and shape of a bottom sheet.

### brightness

no setter
The overall theme brightness.

The default [TextStyle] color for the [textTheme] is black if the theme is constructed with [Brightness.light] and white if the theme is constructed with [Brightness.dark].

### buttonBarTheme

no setter
A theme for customizing the appearance and layout of [ButtonBar] widgets.

### buttonTheme

Defines the default configuration of button widgets, like [DropdownButton] and [ButtonBar].

### canvasColor

The default color of [MaterialType.canvas] [Material].

### cardColor

The color of [Material] when it is used as a [Card].

### cardTheme

The colors and styles used to render [Card].

This is the value returned from [CardTheme.of].

### carouselViewTheme

A theme for customizing the appearance and layout of [CarouselView] widgets.

### checkboxTheme

A theme for customizing the appearance and layout of [Checkbox] widgets.

### chipTheme

The colors and styles used to render [Chip]s.

This is the value returned from [ChipTheme.of].

### colorScheme

{@macro material_ui.color_scheme.ColorScheme}

This property was added much later than the theme's set of highly specific colors, like [cardColor], [canvasColor] etc. New components can be defined exclusively in terms of [colorScheme]. Existing components will gradually migrate to it, to the extent that is possible without significant backwards compatibility breaks.

### cupertinoOverrideTheme

Components of the [CupertinoThemeData] to override from the Material [ThemeData] adaptation.

By default, [cupertinoOverrideTheme] is null and Cupertino widgets descendant to the Material [Theme] will adhere to a [CupertinoTheme] derived from the Material [ThemeData]. e.g. [ThemeData]'s [ColorScheme] will also inform the [CupertinoThemeData]'s `primaryColor` etc.

This cascading effect for individual attributes of the [CupertinoThemeData] can be overridden using attributes of this [cupertinoOverrideTheme].

### dataTableTheme

A theme for customizing the appearance and layout of [DataTable] widgets.

### datePickerTheme

A theme for customizing the appearance and layout of [DatePickerDialog] widgets.

### dialogBackgroundColor

The background color of [Dialog] elements.

### dialogTheme

A theme for customizing the shape of a dialog.

### disabledColor

The color used for widgets that are inoperative, regardless of their state. For example, a disabled checkbox (which may be checked or unchecked).

### dividerColor

The color of [Divider]s and [PopupMenuDivider]s, also used between [ListTile]s, between rows in [DataTable]s, and so forth.

To create an appropriate [BorderSide] that uses this color, consider [Divider.createBorderSide].

### dividerTheme

A theme for customizing the color, thickness, and indents of [Divider]s, [VerticalDivider]s, etc.

### drawerTheme

A theme for customizing the appearance and layout of [Drawer] widgets.

### dropdownMenuTheme

A theme for customizing the appearance and layout of [DropdownMenu] widgets.

### elevatedButtonTheme

A theme for customizing the appearance and internal layout of [ElevatedButton]s.

### expansionTileTheme

A theme for customizing the visual properties of [ExpansionTile]s.

### extensions

Arbitrary additions to this theme.

To define extensions, pass an [Iterable] containing one or more [ThemeExtension] subclasses to [ThemeData.new] or [copyWith].

To obtain an extension, use [extension].

<callout-box>

This sample shows how to create and use a subclass of [ThemeExtension] that defines two colors.

{@macro material_ui.dartpad_guide}

{@example /example/lib/theme/theme_extension.1.dart#body}

</callout-box>

See also:

- [extension], a convenience function for obtaining a specific extension.

### filledButtonTheme

A theme for customizing the appearance and internal layout of [FilledButton]s.

### floatingActionButtonTheme

A theme for customizing the shape, elevation, and color of a [FloatingActionButton].

### focusColor

The focus color used indicate that a component has the input focus.

### highlightColor

The highlight color used during ink splash animations or to indicate an item in a menu is selected.

### hintColor

The color to use for hint text or placeholder text, e.g. in [TextField] fields.

### hoverColor

The hover color used to indicate when a pointer is hovering over a component.

### iconButtonTheme

A theme for customizing the appearance and internal layout of [IconButton]s.

### iconTheme

An icon theme that contrasts with the card and canvas colors.

### indicatorColor

The color of the selected tab indicator in a tab bar.

### inputDecorationTheme

The default [InputDecoration] values for [InputDecorator], [TextField], and [TextFormField] are based on this theme.

See [InputDecoration.applyDefaults].

### listTileTheme

A theme for customizing the appearance of [ListTile] widgets.

### materialTapTargetSize

Configures the hit test size of certain Material widgets.

Defaults to a [platform]-appropriate size: [MaterialTapTargetSize.padded] on mobile platforms, [MaterialTapTargetSize.shrinkWrap] on desktop platforms.

### menuBarTheme

A theme for customizing the color, shape, elevation, and other [MenuStyle] aspects of the menu bar created by the [MenuBar] widget.

### menuButtonTheme

A theme for customizing the color, shape, elevation, and text style of cascading menu buttons created by [SubmenuButton] or [MenuItemButton].

### menuTheme

A theme for customizing the color, shape, elevation, and other [MenuStyle] attributes of menus created by the [SubmenuButton] widget.

### navigationBarTheme

A theme for customizing the background color, text style, and icon themes of a [NavigationBar].

### navigationDrawerTheme

A theme for customizing the background color, text style, and icon themes of a [NavigationDrawer].

### navigationRailTheme

A theme for customizing the background color, elevation, text style, and icon themes of a [NavigationRail].

### outlinedButtonTheme

A theme for customizing the appearance and internal layout of [OutlinedButton]s.

### pageTransitionsTheme

Default [MaterialPageRoute] transitions per [TargetPlatform].

[MaterialPageRoute.buildTransitions] delegates to a [platform] specific [PageTransitionsBuilder]. If a matching builder is not found, a builder whose platform is null is used.

### platform

The platform the material widgets should adapt to target.

Defaults to the current platform, as exposed by [defaultTargetPlatform]. This should be used in order to style UI elements according to platform conventions.

Widgets from the material library should use this getter (via [Theme.of]) to determine the current platform for the purpose of emulating the platform behavior (e.g. scrolling or haptic effects). Widgets and render objects at lower layers that try to emulate the underlying platform can depend on [defaultTargetPlatform] directly, or may require that the target platform be provided as an argument. The [dart:io.Platform] object should only be used directly when it's critical to actually know the current platform, without any overrides possible (for example, when a system API is about to be called).

In a test environment, the platform returned is [TargetPlatform.android] regardless of the host platform. (Android was chosen because the tests were originally written assuming Android-like behavior, and we added platform adaptations for other platforms later). Tests can check behavior for other platforms by setting the [platform] of the [Theme] explicitly to another [TargetPlatform] value, or by setting [debugDefaultTargetPlatformOverride].

Determines the defaults for [typography] and [materialTapTargetSize].

### popupMenuTheme

A theme for customizing the color, shape, elevation, and text style of popup menus.

### primaryColor

The background color for major parts of the app (toolbars, tab bars, etc)

The theme's [colorScheme] property contains [ColorScheme.primary], as well as a color that contrasts well with the primary color called [ColorScheme.onPrimary]. It might be simpler to just configure an app's visuals in terms of the theme's [colorScheme].

### primaryColorDark

A darker version of the [primaryColor].

### primaryColorLight

A lighter version of the [primaryColor].

### primaryIconTheme

An icon theme that contrasts with the primary color.

### primaryTextTheme

A text theme that contrasts with the primary color.

### progressIndicatorTheme

A theme for customizing the appearance and layout of [ProgressIndicator] widgets.

### radioTheme

A theme for customizing the appearance and layout of [Radio] widgets.

### scaffoldBackgroundColor

The default color of the [Material] that underlies the [Scaffold]. The background color for a typical material app or a page within the app.

### scrollbarTheme

A theme for customizing the colors, thickness, and shape of [Scrollbar]s.

### searchBarTheme

A theme for customizing the appearance and layout of [SearchBar] widgets.

### searchViewTheme

A theme for customizing the appearance and layout of search views created by [SearchAnchor] widgets.

### secondaryHeaderColor

The color of the header of a [PaginatedDataTable] when there are selected rows.

### segmentedButtonTheme

A theme for customizing the appearance and layout of [SegmentedButton] widgets.

### shadowColor

The color that the [Material] widget uses to draw elevation shadows.

Defaults to fully opaque black.

Shadows can be difficult to see in a dark theme, so the elevation of a surface should be rendered with an "overlay" in addition to the shadow. As the elevation of the component increases, the overlay increases in opacity. The [applyElevationOverlayColor] property turns the elevation overlay on or off for dark themes.

### sliderTheme

A theme for customizing the appearance and layout of [Slider] widgets.

### snackBarTheme

A theme for customizing colors, shape, elevation, and behavior of a [SnackBar].

### splashColor

The color of ink splashes.

See also:

- [splashFactory], which defines the appearance of the splash.

### splashFactory

Defines the appearance of ink splashes produces by [InkWell] and [InkResponse].

See also:

- [InkSplash.splashFactory], which defines the default splash.
- [InkRipple.splashFactory], which defines a splash that spreads out more aggressively than the default.
- [InkSparkle.splashFactory], which defines a more aggressive and organic splash with sparkle effects.

### switchTheme

A theme for customizing the appearance and layout of [Switch] widgets.

### tabBarTheme

A theme for customizing the size, shape, and color of the tab bar indicator.

### textButtonTheme

A theme for customizing the appearance and internal layout of [TextButton]s.

### textSelectionTheme

A theme for customizing the appearance for text selection in [TextField] and [SelectableText] widgets.

### textTheme

Text with a color that contrasts with the card and canvas colors.

### timePickerTheme

A theme for customizing the appearance and layout of time picker widgets.

### toggleButtonsTheme

A theme for customizing the appearance and layout of [ToggleButtons] widgets.

### tooltipTheme

A theme for customizing the appearance and layout of [Tooltip] widgets.

### typography

The color and geometry [TextTheme] values used to configure [textTheme].

Defaults to a [platform]-appropriate typography.

### unselectedWidgetColor

The color used for widgets in their inactive (but enabled) state. For example, an unchecked checkbox. See also [disabledColor].

### useMaterial3

A temporary flag that can be used to opt-out of Material 3 features.

This flag is _true_ by default. If false, then components will continue to use the colors, typography and other features of Material 2.

In the long run this flag will be deprecated and eventually only Material 3 will be supported. We recommend that applications migrate to Material 3 as soon as that's practical. Until that migration is complete, this flag can be set to false.

## Defaults

If a [ThemeData] is _constructed_ with [useMaterial3] set to true, then some properties will get updated defaults. However, the [ThemeData.copyWith] method with [useMaterial3] set to true will _not_ change any of these properties in the resulting [ThemeData].

<style>table,td,th { border-collapse: collapse; padding: 0.45em; } td { border: 1px solid }</style>

| Property | Material 3 default | Material 2 default | | :-------------- | :----------------------------- | :----------------------------- | | [colorScheme] | M3 baseline light color scheme | M2 baseline light color scheme | | [typography] | [Typography.material2021] | [Typography.material2014] | | [splashFactory] | [InkSparkle]* or [InkRipple] | [InkSplash] |

\* if the target platform is Android and the app is not running on the web, otherwise it will fallback to [InkRipple].

If [brightness] is [Brightness.dark] then the default color scheme will be either the M3 baseline dark color scheme or the M2 baseline dark color scheme depending on [useMaterial3].

## Affected widgets

This flag affects styles and components.

### Styles

- Color: [ColorScheme], [Material] (see table above)
- Shape: (see components below)
- Typography: [Typography] (see table above)

### Components

- Badges: [Badge]
- Bottom app bar: [BottomAppBar]
- Bottom sheets: [BottomSheet]
- Buttons
- Common buttons: [ElevatedButton], [FilledButton], [FilledButton.tonal], [OutlinedButton], [TextButton]
- FAB: [FloatingActionButton], [FloatingActionButton.extended]
- Icon buttons: [IconButton], [IconButton.filled] (_new_), [IconButton.filledTonal], [IconButton.outlined]
- Segmented buttons: [SegmentedButton] (replacing [ToggleButtons])
- Cards: [Card]
- Checkbox: [Checkbox], [CheckboxListTile]
- Chips:
- [ActionChip] (used for Assist and Suggestion chips),
- [FilterChip], [ChoiceChip] (used for single selection filter chips),
- [InputChip]
- Date pickers: [showDatePicker], [showDateRangePicker], [DatePickerDialog], [DateRangePickerDialog], [InputDatePickerFormField]
- Dialogs: [AlertDialog], [Dialog.fullscreen]
- Divider: [Divider], [VerticalDivider]
- Lists: [ListTile]
- Menus: [MenuAnchor], [DropdownMenu], [MenuBar]
- Navigation bar: [NavigationBar] (replacing [BottomNavigationBar])
- Navigation drawer: [NavigationDrawer] (replacing [Drawer])
- Navigation rail: [NavigationRail]
- Progress indicators: [CircularProgressIndicator], [LinearProgressIndicator]
- Radio button: [Radio], [RadioListTile]
- Search: [SearchBar], [SearchAnchor],
- Snack bar: [SnackBar]
- Slider: [Slider], [RangeSlider]
- Switch: [Switch], [SwitchListTile]
- Tabs: [TabBar], [TabBar.secondary]
- TextFields: [TextField] together with its [InputDecoration]
- Time pickers: [showTimePicker], [TimePickerDialog]
- Top app bar: [AppBar], [SliverAppBar], [SliverAppBar.medium], [SliverAppBar.large]

In addition, this flag enables features introduced in Android 12.

- Stretch overscroll: [MaterialScrollBehavior]
- Ripple: `splashFactory` (see table above)

See also:

- [Material 3 specification](https://m3.material.io/).

### visualDensity

The density value for specifying the compactness of various UI components.

{@template material_ui.themedata.visualDensity}
Density, in the context of a UI, is the vertical and horizontal "compactness" of the elements in the UI. It is unitless, since it means different things to different UI elements. For buttons, it affects the spacing around the centered label of the button. For lists, it affects the distance between baselines of entries in the list.

Typically, density values are integral, but any value in range may be used. The range includes values from [VisualDensity.minimumDensity] (which is -4), to [VisualDensity.maximumDensity] (which is 4), inclusive, where negative values indicate a denser, more compact, UI, and positive values indicate a less dense, more expanded, UI. If a component doesn't support the value given, it will clamp to the nearest supported value.

The default for visual densities is zero for both vertical and horizontal densities, which corresponds to the default visual density of components in the Material Design specification.

As a rule of thumb, a change of 1 or -1 in density corresponds to 4 logical pixels. However, this is not a strict relationship since components interpret the density values appropriately for their needs.

A larger value translates to a spacing increase (less dense), and a smaller value translates to a spacing decrease (more dense).

In Material Design 3, the [visualDensity] does not override the default visual for the following components which are set to [VisualDensity.standard] for all platforms:

- [IconButton] - To override the default value of [IconButton.visualDensity], use [ThemeData.iconButtonTheme] instead.
- [Checkbox] - To override the default value of [Checkbox.visualDensity], use [ThemeData.checkboxTheme] instead.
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

Creates a copy of this theme but with the given fields replaced with the new values.

The [brightness] value is applied to the [colorScheme].

### extension

```dart
T? extension()
```

Used to obtain a particular [ThemeExtension] from [extensions].

Obtain with `Theme.of(context).extension<MyThemeExtension>()`.

See [extensions] for an interactive example.

### getAdaptation

```dart
Adaptation<T>? getAdaptation()
```

Used to obtain a particular [Adaptation] from [adaptationMap].

To get an adaptation, use `Theme.of(context).getAdaptation<MyAdaptation>()`.
