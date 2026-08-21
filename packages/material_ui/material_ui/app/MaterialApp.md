---
title: MaterialApp
slug: MaterialApp-class
---

一个使用 Material Design 的应用。

一个便捷的组件，封装了 Material Design 应用通常需要的多个组件。它在 [WidgetsApp] 的基础上添加了 Material Design 特有的功能，例如 [AnimatedTheme] 和 [GridPaper]。

[MaterialApp] 会将其 [WidgetsApp.textStyle] 配置为一种刺眼的红/黄文本样式，用于提醒开发者尚未定义默认文本样式。通常应用的 [Scaffold] 会构建一个 [Material] 组件，该组件的默认 [Material.textStyle] 会为整个脚手架定义文本样式。

[MaterialApp] 会按以下顺序配置顶层 [Navigator] 以查找路由：

1. 对于 `/` 路由，如果 [home] 属性非空，则使用它。

2. 否则，如果 [routes] 表中有对应该路由的条目，则使用该表。

3. 否则，如果提供了 [onGenerateRoute]，则调用它。对于任何未被 [home] 和 [routes] 处理的 _有效_ 路由，它都应返回一个非空值。

4. 最后，如果以上都失败，则调用 [onUnknownRoute]。

如果创建了 [Navigator]，则上述选项中至少要有一个能处理 `/` 路由，因为当启动时指定了无效的 [initialRoute] 时会用到它（例如，Android 上其他应用通过 intent 启动本应用时；参见 [dart:ui.PlatformDispatcher.defaultRouteName]）。

此组件还会配置顶层 [Navigator]（如果存在）的观察者，以执行 [Hero] 动画。

{@template material_ui.MaterialApp.defaultSelectionStyle}
[MaterialApp] 会自动创建一个 [DefaultSelectionStyle]。如果 [ThemeData.textSelectionTheme] 中的颜色非空，则使用这些颜色；否则，[MaterialApp] 会将 [DefaultSelectionStyle.selectionColor] 设置为不透明度为 0.4 的 [ColorScheme.primary]，并将 [DefaultSelectionStyle.cursorColor] 设置为 [ColorScheme.primary]。
{@endtemplate}

如果 [home]、[routes]、[onGenerateRoute] 和 [onUnknownRoute] 均为空，且 [builder] 非空，则不会创建 [Navigator]。

<callout-box>

此示例展示了如何创建一个禁用了"调试"横幅的 [MaterialApp]，其 [home] 路由会在应用启动时显示。

![The MaterialApp displays a Scaffold ](https://flutter.github.io/assets-for-api-docs/assets/material/basic_material_app.png)

```dart
MaterialApp(
  home: Scaffold(
    appBar: AppBar(
      title: const Text('Home'),
    ),
  ),
  debugShowCheckedModeBanner: false,
)
```

</callout-box>

<callout-box>

此示例展示了如何创建一个 [MaterialApp]，使用 [routes] 这个 `Map` 来定义"home"路由和一个"about"路由。

```dart
MaterialApp(
  routes: <String, WidgetBuilder>{
    '/': (BuildContext context) {
      return Scaffold(
        appBar: AppBar(
          title: const Text('Home Route'),
        ),
      );
    },
    '/about': (BuildContext context) {
      return Scaffold(
        appBar: AppBar(
          title: const Text('About Route'),
        ),
      );
     }
   },
)
```

</callout-box>

<callout-box>

此示例展示了如何创建一个 [MaterialApp]，为其定义 [theme]，供应用中的 Material 组件使用。

![The MaterialApp displays a Scaffold with a dark background and a blue / grey AppBar at the top](https://flutter.github.io/assets-for-api-docs/assets/material/theme_material_app.png)

```dart
MaterialApp(
  theme: ThemeData(
    brightness: Brightness.dark,
    primaryColor: Colors.blueGrey
  ),
  home: Scaffold(
    appBar: AppBar(
      title: const Text('MaterialApp Theme'),
    ),
  ),
)
```

</callout-box>

## 故障排查

### 为什么我的应用文本是带黄色下划线的红色？

缺少 [Material] 祖先的 [Text] 组件会以刺眼的红/黄文本样式渲染。

![](https://flutter.github.io/assets-for-api-docs/assets/material/material_app_unspecified_textstyle.png)

典型的解决方法是为该组件添加一个 [Scaffold] 祖先。[Scaffold] 会创建一个 [Material] 组件，用于定义其默认文本样式。

```dart
const MaterialApp(
  title: 'Material App',
  home: Scaffold(
    body: Center(
      child: Text('Hello World'),
    ),
  ),
)
```

另请参阅：

- [Scaffold]，提供标准的应用元素，如 [AppBar] 和 [Drawer]。
- [Navigator]，用于管理应用的页面栈。
- [MaterialPageRoute]，以 Material 风格定义应用页面之间的转场方式。
- [WidgetsApp]，定义了基本的应用元素，但不依赖 Material 库。
- Flutter 国际化教程，<https://flutter.dev/to/internationalization/>。

## 构造函数

### new

```dart
const MaterialApp({
  super.key,
  GlobalKey<NavigatorState>? navigatorKey,
  GlobalKey<ScaffoldMessengerState>? scaffoldMessengerKey,
  Widget? home,
  Map<String, WidgetBuilder>? routes = const <String, WidgetBuilder>{},
  String? initialRoute,
  RouteFactory? onGenerateRoute,
  InitialRouteListFactory? onGenerateInitialRoutes,
  RouteFactory? onUnknownRoute,
  NotificationListenerCallback<NavigationNotification>?
  onNavigationNotification,
  List<NavigatorObserver>? navigatorObservers = const <NavigatorObserver>[],
  TransitionBuilder? builder,
  String? title = '',
  GenerateAppTitle? onGenerateTitle,
  Color? color,
  ThemeData? theme,
  ThemeData? darkTheme,
  ThemeData? highContrastTheme,
  ThemeData? highContrastDarkTheme,
  ThemeMode? themeMode = ThemeMode.system,
  Duration themeAnimationDuration = kThemeAnimationDuration,
  Curve themeAnimationCurve = Curves.linear,
  Locale? locale,
  Iterable<LocalizationsDelegate<dynamic>>? localizationsDelegates,
  LocaleListResolutionCallback? localeListResolutionCallback,
  LocaleResolutionCallback? localeResolutionCallback,
  Iterable<Locale> supportedLocales = const <Locale>[Locale('en', 'US')],
  bool debugShowMaterialGrid = false,
  bool showPerformanceOverlay = false,
  bool checkerboardRasterCacheImages = false,
  bool checkerboardOffscreenLayers = false,
  bool showSemanticsDebugger = false,
  bool debugShowCheckedModeBanner = true,
  Map<ShortcutActivator, Intent>? shortcuts,
  Map<Type, Action<Intent>>? actions,
  String? restorationScopeId,
  ScrollBehavior? scrollBehavior,
  bool useInheritedMediaQuery = false,
  AnimationStyle? themeAnimationStyle,
})
```

创建一个 MaterialApp。

[home]、[routes]、[onGenerateRoute]、[builder] 中至少要有一个非空。如果只提供了 [routes]，则它必须包含 [Navigator.defaultRouteName]（`/`）对应的条目，因为当应用以指定了不受支持路由的 intent 启动时，会使用该路由。

此类会创建一个 [WidgetsApp] 实例。

### router

```dart
const MaterialApp.router({
  super.key,
  GlobalKey<ScaffoldMessengerState>? scaffoldMessengerKey,
  RouteInformationProvider? routeInformationProvider,
  RouteInformationParser<Object>? routeInformationParser,
  RouterDelegate<Object>? routerDelegate,
  RouterConfig<Object>? routerConfig,
  BackButtonDispatcher? backButtonDispatcher,
  TransitionBuilder? builder,
  String? title,
  GenerateAppTitle? onGenerateTitle,
  NotificationListenerCallback<NavigationNotification>?
  onNavigationNotification,
  Color? color,
  ThemeData? theme,
  ThemeData? darkTheme,
  ThemeData? highContrastTheme,
  ThemeData? highContrastDarkTheme,
  ThemeMode? themeMode = ThemeMode.system,
  Duration themeAnimationDuration = kThemeAnimationDuration,
  Curve themeAnimationCurve = Curves.linear,
  Locale? locale,
  Iterable<LocalizationsDelegate<dynamic>>? localizationsDelegates,
  LocaleListResolutionCallback? localeListResolutionCallback,
  LocaleResolutionCallback? localeResolutionCallback,
  Iterable<Locale> supportedLocales = const <Locale>[Locale('en', 'US')],
  bool debugShowMaterialGrid = false,
  bool showPerformanceOverlay = false,
  bool checkerboardRasterCacheImages = false,
  bool checkerboardOffscreenLayers = false,
  bool showSemanticsDebugger = false,
  bool debugShowCheckedModeBanner = true,
  Map<ShortcutActivator, Intent>? shortcuts,
  Map<Type, Action<Intent>>? actions,
  String? restorationScopeId,
  ScrollBehavior? scrollBehavior,
  bool useInheritedMediaQuery = false,
  AnimationStyle? themeAnimationStyle,
})
```

创建一个使用 [Router]（而非 [Navigator]）的 [MaterialApp]。

{@macro flutter.widgets.WidgetsApp.router}

## 静态方法

### createMaterialHeroController

```dart
HeroController createMaterialHeroController()
```

用于 Material 页面转场的 [HeroController]。

由 [MaterialApp] 使用。

## 实例属性

### actions

{@macro flutter.widgets.widgetsApp.actions}
<callout-box>

此示例展示了如何为默认动作添加一个处理 [ActivateAction] 的动作，而无需自行添加 [Actions] 组件。

或者，你也可以在 [WidgetsApp] 及其子组件之间插入一个只包含你想添加的映射的 [Actions] 组件，效果相同。

```dart
Widget build(BuildContext context) {
  return WidgetsApp(
    actions: <Type, Action<Intent>>{
      ... WidgetsApp.defaultActions,
      ActivateAction: CallbackAction<Intent>(
        onInvoke: (Intent intent) {
          // 在此处执行某些操作……
          return null;
        },
      ),
    },
    color: const Color(0xFFFF0000),
    builder: (BuildContext context, Widget? child) {
      return const Placeholder();
    },
  );
}
```

</callout-box>
{@macro flutter.widgets.widgetsApp.actions.seeAlso}

### backButtonDispatcher

{@macro flutter.widgets.widgetsApp.backButtonDispatcher}

### builder

{@macro flutter.widgets.widgetsApp.builder}

Material 特有的功能（例如 [showDialog] 和 [showMenu]）以及组件（例如 [Tooltip]、[PopupMenuButton]）同样需要 [Navigator] 才能正常工作。

### checkerboardOffscreenLayers

开启渲染到离屏位图的图层的棋盘格标记。

### checkerboardRasterCacheImages

开启光栅缓存图像的棋盘格标记。

### color

{@macro flutter.widgets.widgetsApp.color}

### darkTheme

系统请求"深色模式"时使用的 [ThemeData]。

部分宿主平台允许用户选择系统级的"深色模式"，或者应用可能希望仅为本应用提供选择深色主题的能力。在这些情况下会使用这个主题。[themeMode] 将控制使用哪个主题。

此主题应将 [ThemeData.brightness] 设置为 [Brightness.dark]。

如果该值为空，则改用 [theme]。如果 [darkTheme] 和 [theme] 均为空，则默认使用 [ThemeData.light()] 的值。

另请参阅：

- [themeMode]，控制使用哪个主题。
- [MediaQueryData.platformBrightness]，表示平台期望的亮度，用于在 [MaterialApp] 中自动切换 [theme] 和 [darkTheme]。
- [ThemeData.brightness]，通常设置为 [MediaQueryData.platformBrightness] 的值。

### debugShowCheckedModeBanner

{@macro flutter.widgets.widgetsApp.debugShowCheckedModeBanner}

### debugShowMaterialGrid

开启一个 [GridPaper] 叠加层，为 Material 应用绘制基线网格。

仅在调试模式下可用。

另请参阅：

- <https://material.io/design/layout/spacing-methods.html>

### highContrastDarkTheme

系统同时请求"深色模式"和"高对比度"时使用的 [ThemeData]。

部分宿主平台（例如 iOS）允许用户通过辅助功能设置提高对比度。

此主题应将 [ThemeData.brightness] 设置为 [Brightness.dark]。

如果该值为空，则改用 [darkTheme]。

另请参阅：

- [MediaQueryData.highContrast]，表示平台是否期望提高对比度。

### highContrastTheme

系统请求"高对比度"时使用的 [ThemeData]。

部分宿主平台（例如 iOS）允许用户通过辅助功能设置提高对比度。

如果该值为空，则改用 [theme]。

另请参阅：

- [MediaQueryData.highContrast]，表示平台是否期望提高对比度。

### home

{@macro flutter.widgets.widgetsApp.home}

### initialRoute

{@macro flutter.widgets.widgetsApp.initialRoute}

### locale

{@macro flutter.widgets.widgetsApp.locale}

### localeListResolutionCallback

{@macro flutter.widgets.widgetsApp.localeListResolutionCallback}

此回调会被传递给此组件所构建的 [WidgetsApp]。

### localeResolutionCallback

{@macro flutter.widgets.LocaleResolutionCallback}

此回调会被传递给此组件所构建的 [WidgetsApp]。

### localizationsDelegates

{@macro flutter.widgets.widgetsApp.localizationsDelegates}

需要为 [GlobalMaterialLocalizations] 所列语言区域之一提供翻译的国际化应用应指定此参数，并列出应用能够处理的 [supportedLocales]。

```dart
// The GlobalWidgetsLocalizations class requires the following import:
// import 'package:flutter_localizations/flutter_localizations.dart';

const MaterialApp(
  localizationsDelegates: <LocalizationsDelegate<Object>>[
    // ... app-specific localization delegate(s) here
    GlobalMaterialLocalizations.delegate,
    GlobalWidgetsLocalizations.delegate,
  ],
  supportedLocales: <Locale>[
    Locale('en', 'US'), // English
    Locale('he', 'IL'), // Hebrew
    // ... other locales the app supports
  ],
  // ...
)
```

## 为新语言区域添加本地化

以下内容适用于应用要为 [GlobalMaterialLocalizations] 尚不支持的语言添加翻译这一少见场景。

生成 [WidgetsLocalizations] 和 [MaterialLocalizations] 的代理会被自动包含。应用可以通过创建 [LocalizationsDelegate<WidgetsLocalizations>] 或 [LocalizationsDelegate<MaterialLocalizations>] 的实现（其 load 方法返回自定义版本的 [WidgetsLocalizations] 或 [MaterialLocalizations]）来提供自己的本地化版本。

例如：要为 [MaterialLocalizations] 添加对某个尚不支持的语言区域（比如 `const Locale('foo', 'BR')`）的支持，首先要创建一个提供翻译的 [MaterialLocalizations] 子类：

```dart
class FooLocalizations extends MaterialLocalizations {
  FooLocalizations();
  @override
  String get okButtonLabel => 'foo';
  // ...
  // lots of other getters and methods to override!
}
```

接着，必须创建一个 [LocalizationsDelegate] 子类，用于提供 [MaterialLocalizations] 子类的实例。在本例中，这本质上只是一个构造 `FooLocalizations` 对象的方法。这里使用 [SynchronousFuture]，是因为"加载"本地化对象时不涉及任何异步工作。

```dart
// continuing from previous example...
class FooLocalizationsDelegate extends LocalizationsDelegate<MaterialLocalizations> {
  const FooLocalizationsDelegate();
  @override
  bool isSupported(Locale locale) {
    return locale == const Locale('foo', 'BR');
  }
  @override
  Future<FooLocalizations> load(Locale locale) {
    assert(locale == const Locale('foo', 'BR'));
    return SynchronousFuture<FooLocalizations>(FooLocalizations());
  }
  @override
  bool shouldReload(FooLocalizationsDelegate old) => false;
}
```

用 `FooLocalizationsDelegate` 构造 [MaterialApp] 会覆盖自动包含的 [MaterialLocalizations] 代理，因为每种 [LocalizationsDelegate.type] 只会使用第一个代理，而自动包含的代理会被添加到应用 [localizationsDelegates] 列表的末尾。

```dart
// continuing from previous example...
const MaterialApp(
  localizationsDelegates: <LocalizationsDelegate<Object>>[
    FooLocalizationsDelegate(),
  ],
  // ...
)
```

另请参阅：

- [supportedLocales]，必须与 [localizationsDelegates] 一同指定。
- [GlobalMaterialLocalizations]，一个为多种语言提供 Material 本地化的 [localizationsDelegates] 值。
- Flutter 国际化教程，<https://flutter.dev/to/internationalization/>。

### navigatorKey

{@macro flutter.widgets.widgetsApp.navigatorKey}

### navigatorObservers

{@macro flutter.widgets.widgetsApp.navigatorObservers}

### onGenerateInitialRoutes

{@macro flutter.widgets.widgetsApp.onGenerateInitialRoutes}

### onGenerateRoute

{@macro flutter.widgets.widgetsApp.onGenerateRoute}

### onGenerateTitle

{@macro flutter.widgets.widgetsApp.onGenerateTitle}

此值会原样传递给 [WidgetsApp.onGenerateTitle]。

### onNavigationNotification

{@macro flutter.widgets.widgetsApp.onNavigationNotification}

### onUnknownRoute

{@macro flutter.widgets.widgetsApp.onUnknownRoute}

### restorationScopeId

{@macro flutter.widgets.widgetsApp.restorationScopeId}

### routeInformationParser

{@macro flutter.widgets.widgetsApp.routeInformationParser}

### routeInformationProvider

{@macro flutter.widgets.widgetsApp.routeInformationProvider}

### routerConfig

{@macro flutter.widgets.widgetsApp.routerConfig}

### routerDelegate

{@macro flutter.widgets.widgetsApp.routerDelegate}

### routes

应用的顶层路由表。

当使用 [Navigator.pushNamed] 推送一个具名路由时，会在此映射中查找路由名。如果该名称存在，则使用关联的 [WidgetBuilder] 构造一个 [MaterialPageRoute]，以合适的转场方式（包括 [Hero] 动画）切换到新路由。

{@macro flutter.widgets.widgetsApp.routes}

### scaffoldMessengerKey

构建 [ScaffoldMessenger] 时使用的键。

如果指定了 [scaffoldMessengerKey]，则无需先通过 [ScaffoldMessenger.of] 从 [BuildContext] 获取，即可直接操作 [ScaffoldMessenger]：使用 [scaffoldMessengerKey] 的 [GlobalKey.currentState] 获取器即可。

### scrollBehavior

{@macro cupertino_ui.materialApp.scrollBehavior}

如果为空，则默认使用 [MaterialScrollBehavior]。

另请参阅：

- [ScrollConfiguration]，控制子树中 [Scrollable] 组件的行为。

### shortcuts

{@macro flutter.widgets.widgetsApp.shortcuts}
<callout-box>

此示例展示了如何为默认快捷键添加一个针对 [LogicalKeyboardKey.select] 的快捷键，而无需自行添加 [Shortcuts] 组件。

或者，你也可以在 [WidgetsApp] 及其子组件之间插入一个只包含你想添加的映射的 [Shortcuts] 组件，效果相同。

```dart
Widget build(BuildContext context) {
  return WidgetsApp(
    shortcuts: <ShortcutActivator, Intent>{
      ... WidgetsApp.defaultShortcuts,
      const SingleActivator(LogicalKeyboardKey.select): const ActivateIntent(),
    },
    color: const Color(0xFFFF0000),
    builder: (BuildContext context, Widget? child) {
      return const Placeholder();
    },
  );
}
```

</callout-box>
{@macro flutter.widgets.widgetsApp.shortcuts.seeAlso}

### showPerformanceOverlay

开启性能叠加层。

另请参阅：

- <https://flutter.dev/to/performance-overlay>

### showSemanticsDebugger

开启一个叠加层，用于显示框架报告的辅助功能信息。

### supportedLocales

{@macro flutter.widgets.widgetsApp.supportedLocales}

它会原样传递给此组件所构建的 [WidgetsApp]。

另请参阅：

- [localizationsDelegates]，本地化应用必须指定该属性。
- [GlobalMaterialLocalizations]，一个为多种语言提供 Material 本地化的 [localizationsDelegates] 值。
- Flutter 国际化教程，<https://flutter.dev/to/internationalization/>。

### theme

此应用 Material 组件的默认视觉属性，例如颜色、字体和形状。

也可以指定第二个 [darkTheme]（[ThemeData] 值），用于提供深色版本的用户界面。如果提供了 [darkTheme]，[themeMode] 将控制使用哪个主题。

此属性的默认值为 [ThemeData.light()] 的值。

另请参阅：

- [themeMode]，控制使用哪个主题。
- [MediaQueryData.platformBrightness]，表示平台期望的亮度，用于在 [MaterialApp] 中自动切换 [theme] 和 [darkTheme]。
- [ThemeData.brightness]，表示主题颜色的 [Brightness]。

### themeAnimationCurve

主题变化动画所使用的曲线。

默认值为 [Curves.linear]。

如果 [themeAnimationDuration] 为 [Duration.zero]，则忽略此项。

另请参阅：[themeAnimationDuration]，定义动画持续时间。

### themeAnimationDuration

主题变化动画的持续时间。

当主题发生变化时（无论是 [theme]、[darkTheme] 还是 [themeMode] 参数发生变化），都会随时间推移动画过渡到新主题。[themeAnimationDuration] 决定此动画持续的时长。

要让主题立即变化，可以将此值设为 [Duration.zero]。

默认值为 [kThemeAnimationDuration]。

另请参阅：[themeAnimationCurve]，定义动画所使用的曲线。

### themeAnimationStyle

用于覆盖主题动画的曲线和持续时间。

如果提供了 [AnimationStyle.duration]，则会用它覆盖底层 [AnimatedTheme] 组件的主题动画持续时间。如果为空，则使用 [themeAnimationDuration]。否则默认值为 200ms。

如果提供了 [AnimationStyle.curve]，则会用它覆盖底层 [AnimatedTheme] 组件的主题动画曲线。如果为空，则使用 [themeAnimationCurve]。否则默认值为 [Curves.linear]。

要禁用主题动画，可使用 [AnimationStyle.noAnimation]。

<callout-box>

此示例展示了如何使用 [AnimationStyle] 覆盖 [MaterialApp] 组件中的主题动画曲线和持续时间。

{@template material_ui.dartpad_guide}
<small>

要查看实际效果，请在 [DartPad](https://dartpad.dev/) 上复制并运行此代码片段。

</small>
{@endtemplate}

{@example /example/lib/app/app.0.dart#body}

</callout-box>

### themeMode

当同时提供了 [theme] 和 [darkTheme] 时，决定应用使用哪个主题。

如果设置为 [ThemeMode.system]，则会根据用户的系统偏好选择使用哪个主题。如果 [MediaQuery.platformBrightnessOf] 为 [Brightness.light]，则使用 [theme]。如果为 [Brightness.dark]，则使用 [darkTheme]（如果它为空，则改用 [theme]）。

如果设置为 [ThemeMode.light]，则始终使用 [theme]，无论用户的系统偏好如何。

如果设置为 [ThemeMode.dark]，则始终使用 [darkTheme]，无论用户的系统偏好如何。如果 [darkTheme] 为空，则回退使用 [theme]。

默认值为 [ThemeMode.system]。

另请参阅：

- [theme]，选择浅色模式时使用。
- [darkTheme]，选择深色模式时使用。
- [ThemeData.brightness]，向系统的各个部分表明正在使用哪种主题。

### title

{@macro flutter.widgets.widgetsApp.title}

此值会原样传递给 [WidgetsApp.title]。

### useInheritedMediaQuery

{@macro flutter.widgets.widgetsApp.useInheritedMediaQuery}
