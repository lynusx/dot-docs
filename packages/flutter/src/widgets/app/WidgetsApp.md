---
title: WidgetsApp
slug: WidgetsApp-class
---

一个便捷组件，包装了应用常用的一系列组件。

[WidgetsApp] 的主要作用之一，是将系统的返回按钮与弹出 [Navigator] 或退出应用绑定起来。

[MaterialApp] 和 [CupertinoApp] 都使用它来实现应用的基础功能。

在"另请参阅"部分可以找到 [WidgetsApp] 所包装的许多组件的引用。

另请参阅：

- [CheckedModeBanner]，在调试模式下运行时显示 "DEBUG" 字样的 [Banner]。
- [DefaultTextStyle]，应用于没有显式指定样式的后代 [Text] 组件的文字样式。
- [MediaQuery]，建立一个子树，在其中媒体查询会解析为一个 [MediaQueryData]。
- [Localizations]，为其 `child` 定义 [Locale]。
- [Title]，一个向操作系统描述本应用的组件。
- [Navigator]，一个按栈规则管理一组子组件的组件。
- [Overlay]，一个管理一组可独立管理的条目所构成的 [Stack] 的组件。
- [SemanticsDebugger]，一个将子组件的语义可视化的组件。

## 构造函数

### new

```dart
WidgetsApp({
  Key? key,
  GlobalKey<NavigatorState>? navigatorKey,
  RouteFactory? onGenerateRoute,
  InitialRouteListFactory? onGenerateInitialRoutes,
  RouteFactory? onUnknownRoute,
  NotificationListenerCallback<NavigationNotification>?
  onNavigationNotification,
  List<NavigatorObserver>? navigatorObservers = const <NavigatorObserver>[],
  String? initialRoute,
  PageRouteFactory? pageRouteBuilder,
  Widget? home,
  Map<String, WidgetBuilder>? routes = const <String, WidgetBuilder>{},
  TransitionBuilder? builder,
  String? title,
  GenerateAppTitle? onGenerateTitle,
  TextStyle? textStyle,
  required Color color,
  Locale? locale,
  Iterable<LocalizationsDelegate<dynamic>>? localizationsDelegates,
  LocaleListResolutionCallback? localeListResolutionCallback,
  LocaleResolutionCallback? localeResolutionCallback,
  Iterable<Locale> supportedLocales = const <Locale>[Locale('en', 'US')],
  bool showPerformanceOverlay = false,
  bool showSemanticsDebugger = false,
  bool debugShowWidgetInspector = false,
  bool debugShowCheckedModeBanner = true,
  ExitWidgetSelectionButtonBuilder? exitWidgetSelectionButtonBuilder,
  MoveExitWidgetSelectionButtonBuilder? moveExitWidgetSelectionButtonBuilder,
  TapBehaviorButtonBuilder? tapBehaviorButtonBuilder,
  Map<ShortcutActivator, Intent>? shortcuts,
  Map<Type, Action<Intent>>? actions,
  String? restorationScopeId,
  bool useInheritedMediaQuery = false,
})
```

创建一个包装了应用常用的一系列组件的组件。

大多数调用者会想使用 [home] 或 [routes] 参数，或两者都用。[home] 参数是以下 [routes] 映射的一种便捷写法：

```dart
<String, WidgetBuilder>{ '/': (BuildContext context) => myWidget }
```

可以同时指定 [home] 和 [routes]，但前提是 [routes] 中**不**包含 `'/'` 对应的条目。反之，如果省略了 [home]，则 [routes] **必须**包含 `'/'` 对应的条目。

如果 [home] 或 [routes] 不为 null，路由的实现需要知道该如何正确构建 [PageRoute]。可以通过提供 [pageRouteBuilder] 参数来实现这一点。[MaterialApp] 和 [CupertinoApp] 分别使用 [pageRouteBuilder] 来创建 [MaterialPageRoute] 和 [CupertinoPageRoute]。

[builder] 参数的设计目的，是提供在应用可见内容之外再包装其他组件的能力。如果你只打算在应用中显示单一路由，建议使用 [home] 而不是 [builder]。

[WidgetsApp] 也可以通过 [onGenerateRoute] 和 [onUnknownRoute] 参数提供自定义的路由实现。这两个参数分别对应 [Navigator.onGenerateRoute] 和 [Navigator.onUnknownRoute]。如果 [home]、[routes] 和 [builder] 均为 null，或它们无法创建所请求的路由，则会调用 [onGenerateRoute]；如果该调用也失败，则会调用 [onUnknownRoute]。

调用 [pageRouteBuilder] 是为了创建一个包装新构建路由的 [PageRoute]。如果 [builder] 非空且 [onGenerateRoute] 参数为空，那么 [builder] 只会得到 context 和子组件，而 [pageRouteBuilder] 则会得到 [RouteSettings]；在这种配置下，[navigatorKey]、[onUnknownRoute]、[navigatorObservers] 和 [initialRoute] 属性必须保持默认值，因为它们不会起作用。

`supportedLocales` 参数必须是一个包含一个或多个元素的列表。默认情况下，supportedLocales 为 `[const Locale('en', 'US')]`。

{@tool dartpad}
本示例展示了一个使用 [WidgetsApp] 的基础 Flutter 应用。

** See code in examples/api/lib/widgets/app/widgets_app.widgets_app.0.dart **
{@end-tool}

### router

```dart
WidgetsApp.router({
  Key? key,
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
  TextStyle? textStyle,
  required Color color,
  Locale? locale,
  Iterable<LocalizationsDelegate<dynamic>>? localizationsDelegates,
  LocaleListResolutionCallback? localeListResolutionCallback,
  LocaleResolutionCallback? localeResolutionCallback,
  Iterable<Locale> supportedLocales = const <Locale>[Locale('en', 'US')],
  bool showPerformanceOverlay = false,
  bool showSemanticsDebugger = false,
  bool debugShowWidgetInspector = false,
  bool debugShowCheckedModeBanner = true,
  ExitWidgetSelectionButtonBuilder? exitWidgetSelectionButtonBuilder,
  MoveExitWidgetSelectionButtonBuilder? moveExitWidgetSelectionButtonBuilder,
  TapBehaviorButtonBuilder? tapBehaviorButtonBuilder,
  Map<ShortcutActivator, Intent>? shortcuts,
  Map<Type, Action<Intent>>? actions,
  String? restorationScopeId,
  bool useInheritedMediaQuery = false,
})
```

创建一个使用 [Router] 而非 [Navigator] 的 [WidgetsApp]。

{@template flutter.widgets.WidgetsApp.router}
如果提供了 [routerConfig]，则其他与路由相关的委托——[routeInformationParser]、[routeInformationProvider]、[routerDelegate] 和 [backButtonDispatcher]——都必须为 null。
{@endtemplate}

## 静态属性

### debugAllowBannerOverride

如果为 false，则阻止调试横幅显示出来。

被 `debugAllowBanner` VM service 扩展使用。

这就是当你按 "s" 截图时，`flutter run` 用来关闭横幅的机制。

### debugShowWidgetInspectorOverride

无 setter
如果为 true，将强制显示组件检查器。

已废弃。请改用 WidgetsBinding.instance.debugShowWidgetInspectorOverrideNotifier.value。

覆盖 [WidgetsApp] 中设置的 `debugShowWidgetInspector` 值。

被 `debugShowWidgetInspector` 调试扩展使用。

该检查器允许在你的设备或模拟器上选取一个位置，并查看与之关联的组件和渲染对象。设备上会显示所选组件的轮廓及一些概要信息，更详细的信息则显示在 IDE 或 DevTools 中。

### defaultActions

[WidgetsApp.actions] 的默认值。

### defaultShortcuts

无 setter
根据 [defaultTargetPlatform] 生成默认的快捷键绑定。

被 [WidgetsApp] 用来为 [WidgetsApp.shortcuts] 赋予默认值。

### showPerformanceOverlayOverride

如果为 true，将强制在所有实例中显示性能叠加层。

被 `showPerformanceOverlay` VM service 扩展使用。

## 实例属性

### actions

{@template flutter.widgets.widgetsApp.actions}
应用的 intent 键到 action 的默认映射表。

默认情况下，这是以 [defaultTargetPlatform] 为参数调用 [WidgetsApp.defaultActions] 的结果。为应用指定 [actions] 会覆盖默认值，因此如果你想修改默认的 [actions]，可以调用 [WidgetsApp.defaultActions]，修改返回的映射表，再将其作为本应用的 [actions] 传入。你也可以通过添加自己的 [Actions] 组件来追加绑定，或为某个组件子树覆盖特定的绑定。
{@endtemplate}

{@tool snippet}
本示例展示了如何为默认 actions 添加一个处理 [ActivateAction] 的单一 action，而无需添加自己的 [Actions] 组件。

另外，你也可以在 [WidgetsApp] 与其子组件之间插入一个只包含你想添加的映射的 [Actions] 组件，达到同样的效果。

```dart
Widget build(BuildContext context) {
  return WidgetsApp(
    actions: <Type, Action<Intent>>{
      ... WidgetsApp.defaultActions,
      ActivateAction: CallbackAction<Intent>(
        onInvoke: (Intent intent) {
          // Do something here...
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

{@end-tool}

{@template flutter.widgets.widgetsApp.actions.seeAlso}
另请参阅：

- [shortcuts] 参数，定义了应用的默认快捷键集合。
- [Shortcuts] 组件，定义键盘映射。
- [Actions] 组件，定义从 intent 到 action 的映射。
- [Intent] 和 [Action] 类，可用于定义新的 action。
  {@endtemplate}

### backButtonDispatcher

{@template flutter.widgets.widgetsApp.backButtonDispatcher}
一个决定是否处理 Android 返回按钮 intent 的委托。

该对象会被底层的 [Router] 使用。

如果未提供该参数，widgets app 默认会创建一个 [RootBackButtonDispatcher]。

另请参阅：

- [Router.backButtonDispatcher]，本组件构建 [Router] 时会接收该对象。
  {@endtemplate}

### builder

{@template flutter.widgets.widgetsApp.builder}
一个构建器，用于在 [Navigator] 之上（或在使用 [WidgetsApp.router] 构造函数时，在 [Router] 之上但在 [WidgetsApp] 组件创建的其他组件之下）插入组件，或用于完全替换 [Navigator]/[Router]。

例如，从传给该方法的 [BuildContext] 中，可以获取 [Directionality]、[Localizations]、[DefaultTextStyle]、[MediaQuery] 等。它们也可以被以某种方式覆盖，从而影响 [Navigator] 或 [Router] 中的所有路由。

这种用法很少见，但可用于希望覆盖这些默认值的应用，例如强制应用以从右到左模式运行（尽管使用的是英语），或覆盖 [MediaQuery] 的度量值（例如为 OEM 代码中插件显示的广告留出空间）。

如果要基于 [Localizations] 专门覆盖 [title]，请改用 [onGenerateTitle]。

[builder] 回调会接收两个参数：[BuildContext]（作为 `context`）和一个 [Navigator] 或 [Router] 组件（作为 `child`）。

如果没有通过 [home]、[routes]、[onGenerateRoute] 或 [onUnknownRoute] 为常规的 [WidgetsApp] 构造函数提供任何路由，则 `child` 将为 null，此时由 [builder] 负责提供应用的路由机制。

如果通过上述一个或多个属性为常规的 [WidgetsApp] 构造函数**确实**提供了路由，或者使用了 [WidgetsApp.router] 构造函数，则 `child` 不为 null，返回值应在其组件子树中包含该 `child`；如果没有包含，应用将不会有 [Navigator] 或 [Router]，并且与路由相关的属性（即 [navigatorKey]、[home]、[routes]、[onGenerateRoute]、[onUnknownRoute]、[initialRoute]、[navigatorObservers]、[routeInformationProvider]、[backButtonDispatcher]、[routerDelegate] 和 [routeInformationParser]）将被忽略。

如果 [builder] 为 null，效果等同于指定了一个直接返回 `child` 的构建器。此时，必须使用上述其他属性之一来提供路由。

除非通过以下方式之一提供了 [Navigator]——[builder] 为 null 时隐式提供、[builder] 包含了它的 `child` 参数、[builder] 显式提供了自己的 [Navigator]，或 [routerDelegate] 构建了一个——否则诸如 [Hero]、[Navigator.push] 和 [Navigator.pop] 之类的组件和 API 都将无法正常工作。
{@endtemplate}

### color

{@template flutter.widgets.widgetsApp.color}
在操作系统界面中用于本应用的主色。

例如，在 Android 上，这是应用切换器中用于该应用的颜色。
{@endtemplate}

### debugShowCheckedModeBanner

{@template flutter.widgets.widgetsApp.debugShowCheckedModeBanner}
在调试模式下打开一个小的 "DEBUG" 横幅，用以表明应用处于调试模式。该选项（在调试模式下）默认开启，要关闭它，请将构造函数参数设为 false。在发布模式下该选项无效。

如果你没有使用 WidgetsApp，但想在应用中显示该横幅，可以在应用中加入一个 [CheckedModeBanner] 组件。

该横幅旨在防止用户在应用处于调试模式时抱怨应用运行缓慢。在调试模式下，Flutter 会启用大量开销较大的诊断功能以辅助开发，因此调试模式下的性能并不能代表发布模式下的实际表现。
{@endtemplate}

### debugShowWidgetInspector

打开一个可以检查组件树的叠加层。

由于该检查器依赖于 [RenderObject.debugDescribeChildren]（不应在调试模式之外调用），因此它仅在调试模式下可用。

### exitWidgetSelectionButtonBuilder

构建 [WidgetInspector] 用于退出选择模式的组件。

这使得 [MaterialApp] 和 [CupertinoApp] 可以为各自的设计体系使用风格相符的按钮，而无需让 [WidgetInspector] 依赖 Material 或 Cupertino 包。

### home

{@template flutter.widgets.widgetsApp.home}
应用默认路由（[Navigator.defaultRouteName]，即 `/`）对应的组件。

除非指定了 [initialRoute]，否则这是应用正常启动时首先显示的路由。它同时也是当 [initialRoute] 无法显示时所展示的路由。

为了能在设置构造函数中 [home] 参数的代码里直接调用 [Theme.of]、[MediaQuery.of] 等方法，可以使用 [Builder] 组件来获取 [BuildContext]。

如果指定了 [home]，那么 [routes] 中不能再包含 `/` 对应的条目，因为该条目已由 [home] 取代。

只有在提供了路由（通过 [home]、[routes]、[onGenerateRoute] 或 [onUnknownRoute] 之一）时，才会构建 [Navigator]；如果没有提供，[builder] 就不能为 null。

使用 [home] 与使用 [builder] 的区别在于：[home] 子树会被插入到应用中 [Navigator]（以及 [Navigator] 所使用的 [Overlay]）之下。因此，使用 [home] 时，对话框会自动生效，[routes] 表会被使用，[Navigator.push] 和 [Navigator.pop] 等 API 也会按预期工作。相比之下，[builder] 返回的组件会被插入到应用 [Navigator]（如果有的话）**之上**。
{@endtemplate}

如果设置了该属性，还必须同时设置 [pageRouteBuilder] 属性，这样默认的路由处理程序才能知道该构建哪种 [PageRoute]。

### initialRoute

{@template flutter.widgets.widgetsApp.initialRoute}
如果构建了 [Navigator]，则表示要显示的第一个路由的名称。

默认值为 [dart:ui.PlatformDispatcher.defaultRouteName]，启动应用的代码可以覆盖该默认值。

如果路由名称以斜杠开头，则会被视为"深度链接"；在推入这个路由之前，会先依次推入通往它的各级路由。例如，如果路由是 `/a/b/c`，那么应用启动时会依次加载 `/`、`/a`、`/a/b`、`/a/b/c` 这四个路由。即便路由只是 `/a`，应用也会先加载 `/` 再加载 `/a`。你可以使用 [onGenerateInitialRoutes] 属性来覆盖这一行为。

中间的路由不要求一定存在。在上面的例子中，如果 `/a` 和 `/a/b` 没有匹配的路由，可以被跳过。但 `/a/b/c` 必须要有对应的路由，否则 [initialRoute] 会被忽略，转而使用 [Navigator.defaultRouteName]（即 `/`）。当应用是由指定了一个不存在的路由的 intent 启动时，可能出现这种情况。

只有在提供了路由（通过 [home]、[routes]、[onGenerateRoute] 或 [onUnknownRoute] 之一）时，才会构建 [Navigator]；如果没有提供，[initialRoute] 必须为 null，且 [builder] 不能为 null。

更改 [initialRoute] 不会产生任何效果，因为它只控制**初始**路由。要在应用运行期间更改路由，请使用 [Navigator] 或 [Router] 的 API。

另请参阅：

- [Navigator.initialRoute]，用于实现该属性。
- [Navigator.push]，用于推入额外的路由。
- [Navigator.pop]，用于从栈中移除一个路由。

{@endtemplate}

### locale

{@template flutter.widgets.widgetsApp.locale}
本应用 [Localizations] 组件的初始语言区域基于该值确定。

如果 `locale` 为 null，则使用系统的语言区域值。

如果该语言区域匹配 [supportedLocales] 中的某一项，[Localizations.locale] 的值将等于该语言区域；否则将取 [supportedLocales] 的第一个元素。
{@endtemplate}

另请参阅：

- [localeResolutionCallback]，可以覆盖默认的 [supportedLocales] 匹配算法。
- [localizationsDelegates]，共同定义了本应用所使用的全部本地化资源。

### localeListResolutionCallback

{@template flutter.widgets.widgetsApp.localeListResolutionCallback}
该回调负责在应用启动时以及用户更改设备语言区域时选择应用的语言区域。

提供 [localeListResolutionCallback] 后，Flutter 会首先尝试用它来解析语言区域。如果该回调或其结果为 null，会回退尝试 [localeResolutionCallback]。如果 [localeResolutionCallback] 和 [localeListResolutionCallback] 均为 null 或解析失败（返回 null），则会使用基础的回退算法。

各个可用回退方案的优先级依次为：

1. 首先尝试 [localeListResolutionCallback]；2. 然后尝试 [localeResolutionCallback]；3. 最后尝试 Flutter 的基础解析算法，如 [supportedLocales] 中所述。

正确本地化的项目应提供比 [supportedLocales] 中基础方法更高级的算法，因为该基础算法没有实现完整的算法（如 [Unicode TR35](https://unicode.org/reports/tr35/#LanguageMatching) 中定义的算法），而是为速度做了优化，牺牲了一些不常见边缘情况的准确度。
{@endtemplate}

该回调会考虑整个首选语言区域列表。

该算法应能处理首选语言区域列表为 null 或空的情况，这表示 Flutter 尚未从平台接收到语言区域信息。

另请参阅：

- [MaterialApp.localeListResolutionCallback]，用于设置其所创建的 [WidgetsApp] 的回调。
- [basicLocaleListResolution]，默认的语言区域解析算法。

### localeResolutionCallback

{@macro flutter.widgets.widgetsApp.localeListResolutionCallback}

该回调只考虑默认语言区域，即首选语言区域列表中的第一个。相比 [localeResolutionCallback]，更推荐设置 [localeListResolutionCallback]，因为它提供了完整的首选语言区域列表。

该算法应能处理 locale 为 null 的情况，这表示 Flutter 尚未从平台接收到语言区域信息。

另请参阅：

- [MaterialApp.localeResolutionCallback]，用于设置其所创建的 [WidgetsApp] 的回调。
- [basicLocaleListResolution]，默认的语言区域解析算法。

### localizationsDelegates

{@template flutter.widgets.widgetsApp.localizationsDelegates}
本应用 [Localizations] 组件的委托集合。

这些委托共同定义了本应用 [Localizations] 组件的全部本地化资源。
{@endtemplate}

### moveExitWidgetSelectionButtonBuilder

构建 [WidgetInspector] 用于移动"退出选择模式"按钮的组件。

这使得 [MaterialApp] 和 [CupertinoApp] 可以为各自的设计体系使用风格相符的按钮，而无需让 [WidgetInspector] 依赖 Material 或 Cupertino 包。

### navigatorKey

{@template flutter.widgets.widgetsApp.navigatorKey}
构建 [Navigator] 时使用的 key。

如果指定了 [navigatorKey]，就可以直接操作 [Navigator]，而无需先通过 [BuildContext] 用 [Navigator.of] 获取它：可以从 [navigatorKey] 出发，使用 [GlobalKey.currentState] 这个 getter。

如果更改了该值，会创建一个新的 [Navigator]，导致丢失应用的全部状态；此时也必须同时更改 [navigatorObservers]，因为之前的观察者是关联在之前那个 navigator 上的。

只有在 [onGenerateRoute] 不为 null 时才会构建 [Navigator]；如果它为 null，[navigatorKey] 也必须为 null。
{@endtemplate}

### navigatorObservers

{@template flutter.widgets.widgetsApp.navigatorObservers}
为本应用创建的 [Navigator] 所使用的观察者列表。

如果更改了 [navigatorKey]，必须用一份新创建的观察者列表来替换该列表。

只有在提供了路由（通过 [home]、[routes]、[onGenerateRoute] 或 [onUnknownRoute] 之一）时，才会构建 [Navigator]；如果没有提供，[navigatorObservers] 必须为空列表，且 [builder] 不能为 null。
{@endtemplate}

### onGenerateInitialRoutes

{@template flutter.widgets.widgetsApp.onGenerateInitialRoutes}
当提供了 [initialRoute] 时，用于生成初始路由的路由生成回调。

如果未设置该属性，底层的 [Navigator.onGenerateInitialRoutes] 将默认使用 [Navigator.defaultGenerateInitialRoutes]。
{@endtemplate}

### onGenerateRoute

{@template flutter.widgets.widgetsApp.onGenerateRoute}
当应用导航到某个命名路由时使用的路由生成回调。

如果在为指定的 [initialRoute] 构建路由时该回调返回 null，则所有路由都会被丢弃，转而使用 [Navigator.defaultRouteName]（即 `/`）。参见 [initialRoute]。

在应用正常运行期间，[onGenerateRoute] 回调只会应用于应用自身推入的路由名称，因此理应不会返回 null。

当 [routes] 中不包含所请求的路由时，会使用该回调。

只有在提供了路由（通过 [home]、[routes]、[onGenerateRoute] 或 [onUnknownRoute] 之一）时，才会构建 [Navigator]；如果没有提供，[builder] 不能为 null。
{@endtemplate}

如果未设置该属性，则必须设置 [routes] 或 [home] 属性之一，同时还必须设置 [pageRouteBuilder]，这样默认的处理程序才能知道该构建哪些路由和 [PageRoute]。

### onGenerateTitle

{@template flutter.widgets.widgetsApp.onGenerateTitle}
如果该回调函数非空，则会调用它来生成应用的标题字符串，否则使用 [title]。

[onGenerateTitle] 的 `context` 参数中包含 [WidgetsApp] 的 [Localizations] 组件，因此该回调可用于生成本地化的标题。

该回调函数不能返回 null。

每次 [WidgetsApp] 重建时都会调用 [onGenerateTitle] 回调。
{@endtemplate}

### onNavigationNotification

{@template flutter.widgets.widgetsApp.onNavigationNotification}
接收到 [NavigationNotification] 时使用的回调。

默认情况下，该回调会用导航状态更新引擎，并停止该通知的继续冒泡。

另请参阅：

- [NotificationListener.onNotification]，使用了该回调。
  {@endtemplate}

### onUnknownRoute

{@template flutter.widgets.widgetsApp.onUnknownRoute}
当 [onGenerateRoute] 未能生成路由时调用（[initialRoute] 除外）。

该回调通常用于错误处理。例如，该回调可以固定生成一个描述未找到路由的"未找到"页面。

未知路由既可能来自应用内部的错误，也可能来自外部推入路由的请求，例如来自 Android 的 intent。

只有在提供了路由（通过 [home]、[routes]、[onGenerateRoute] 或 [onUnknownRoute] 之一）时，才会构建 [Navigator]；如果没有提供，[builder] 不能为 null。
{@endtemplate}

### pageRouteBuilder

当应用导航到某个命名路由时使用的 [PageRoute] 生成回调。

[PageRoute] 表示 [Navigator] 中的一个页面，以便在页面之间正确执行动画过渡，并表示某个路由的"返回值"（例如用户在模态对话框中选择了哪个按钮）。

例如，可以使用该回调指定构建页面过渡时应使用 [MaterialPageRoute] 还是 [CupertinoPageRoute]。

[PageRouteFactory] 类型是泛型的，这意味着所提供的函数本身也必须是泛型的。例如（请特别注意闭包开头的 `<T>`）：

```dart
pageRouteBuilder: <T>(RouteSettings settings, WidgetBuilder builder) => PageRouteBuilder<T>(
  settings: settings,
  pageBuilder: (BuildContext context, Animation<double> animation, Animation<double> secondaryAnimation) => builder(context),
),
```

### restorationScopeId

{@template flutter.widgets.widgetsApp.restorationScopeId}
用于本应用状态恢复的标识符。

提供恢复 ID 会在组件层级中插入一个 [RootRestorationScope]，从而为后代组件启用状态恢复功能。

提供恢复 ID 还能让 [WidgetsApp] 构建的 [Navigator] 或 [Router] 恢复其状态（即恢复活跃 [Route] 的历史栈）。有关 [Route] 状态恢复的更多细节，请参见 [Navigator] 的文档。

另请参阅：

- [RestorationManager]，解释了 Flutter 中状态恢复的工作原理。
  {@endtemplate}

### routeInformationParser

{@template flutter.widgets.widgetsApp.routeInformationParser}
一个委托，用于将 [routeInformationProvider] 提供的路由信息解析为一种通用数据类型，供 [routerDelegate] 在后续阶段处理。

该对象会被底层的 [Router] 使用。

泛型类型 `T` 必须与 [routerDelegate] 的泛型类型一致。

另请参阅：

- [Router.routeInformationParser]，本组件构建 [Router] 时会接收该对象。
  {@endtemplate}

### routeInformationProvider

{@template flutter.widgets.widgetsApp.routeInformationProvider}
一个对象，通过 [RouteInformationProvider.value] 提供路由信息，并在其值发生变化时通知监听者。

该对象会被底层的 [Router] 使用。

如果未提供该参数，widgets app 默认会创建一个初始路由名等于 [dart:ui.PlatformDispatcher.defaultRouteName] 的 [PlatformRouteInformationProvider]。

另请参阅：

- [Router.routeInformationProvider]，本组件构建 [Router] 时会接收该对象。
  {@endtemplate}

### routerConfig

{@template flutter.widgets.widgetsApp.routerConfig}
一个用于配置底层 [Router] 的对象。

如果提供了 [routerConfig]，则其他与路由相关的委托——[routeInformationParser]、[routeInformationProvider]、[routerDelegate] 和 [backButtonDispatcher]——都必须为 null。

另请参阅：

- [Router.withConfig]，本组件构建 [Router] 时会接收该对象。
  {@endtemplate}

### routerDelegate

{@template flutter.widgets.widgetsApp.routerDelegate}
一个委托，使用 [routeInformationParser] 解析出的结果来配置某个组件（通常是 [Navigator]）。

该对象会被底层的 [Router] 使用。

泛型类型 `T` 必须与 [routeInformationParser] 的泛型类型一致。

另请参阅：

- [Router.routerDelegate]，本组件构建 [Router] 时会接收该对象。
  {@endtemplate}

### routes

应用的顶层路由表。

当使用 [Navigator.pushNamed] 推入一个命名路由时，会在该映射表中查找该路由名称。如果该名称存在，就会使用关联的 [WidgetBuilder] 来构建一个由 [pageRouteBuilder] 指定的 [PageRoute]，以执行合适的过渡效果（包括 [Hero] 动画），跳转到新的路由。

{@template flutter.widgets.widgetsApp.routes}
如果应用只有一个页面，可以改用 [home] 来指定它。

如果指定了 [home]，就相当于该表中隐含了 [Navigator.defaultRouteName] 路由（`/`）对应的条目，此时再在 [routes] 表中重复提供该路由会导致错误。

如果请求的路由未在该表中（也未通过 [home]）指定，则会转而调用 [onGenerateRoute] 回调来构建该页面。

只有在提供了路由（通过 [home]、[routes]、[onGenerateRoute] 或 [onUnknownRoute] 之一）时，才会构建 [Navigator]；如果没有提供，[builder] 不能为 null。
{@endtemplate}

如果 routes 映射表不为空，必须设置 [pageRouteBuilder] 属性，这样默认的路由处理程序才能知道该构建哪种 [PageRoute]。

### shortcuts

{@template flutter.widgets.widgetsApp.shortcuts}
应用的快捷键到 intent 的默认映射表。

默认情况下，该值设置为 [WidgetsApp.defaultShortcuts]。

传入该参数不会替换掉 [DefaultTextEditingShortcuts]。可以通过在组件树中较低层级使用 [Shortcuts] 组件来覆盖这些绑定。
{@endtemplate}

{@tool snippet}
本示例展示了如何为默认快捷键添加一个针对 [LogicalKeyboardKey.select] 的单一快捷键，而无需添加自己的 [Shortcuts] 组件。

另外，你也可以在 [WidgetsApp] 与其子组件之间插入一个只包含你想添加的映射的 [Shortcuts] 组件，达到同样的效果。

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

{@end-tool}

{@template flutter.widgets.widgetsApp.shortcuts.seeAlso}
另请参阅：

- [SingleActivator]，定义了单个按键与修饰键组合的快捷键，例如 "Delete" 或 "Control+C"。
- [Shortcuts] 组件，定义键盘映射。
- [Actions] 组件，定义从 intent 到 action 的映射。
- [Intent] 和 [Action] 类，可用于定义新的 action。
  {@endtemplate}

### showPerformanceOverlay

打开性能叠加层。

另请参阅：

- <https://flutter.dev/to/performance-overlay>

### showSemanticsDebugger

打开一个叠加层，用于显示框架报告的无障碍信息。

### supportedLocales

{@template flutter.widgets.widgetsApp.supportedLocales}
本应用已本地化支持的语言区域列表。

默认情况下只支持美式英语语言区域。应用应根据其支持的语言区域来配置该列表。

该列表不能为 null。其默认值就是 `[const Locale('en', 'US')]`。

列表的顺序很重要。默认的语言区域解析算法 [basicLocaleListResolution] 会按以下优先级尝试匹配：

1. [Locale.languageCode]、[Locale.scriptCode] 和 [Locale.countryCode]；2. 仅 [Locale.languageCode] 和 [Locale.scriptCode]；3. 仅 [Locale.languageCode] 和 [Locale.countryCode]；4. 仅 [Locale.languageCode]；5. 仅当所有首选语言区域都匹配失败时才使用 [Locale.countryCode]；6. 兜底返回 [supportedLocales] 的第一个元素。

当多个受支持的语言区域都符合这些标准时，只会返回第一个匹配的语言区域。

可以通过为 [localeListResolutionCallback] 提供一个值来覆盖默认的语言区域解析算法。所提供的 [basicLocaleListResolution] 为速度做了优化，未实现考虑语言之间距离的完整算法（如 [Unicode TR35](https://unicode.org/reports/tr35/#LanguageMatching) 中定义的算法）。

在支持有多种文字系统的语言时，建议显式指定 [Locale.scriptCode]。语言区域也可以不指定 [Locale.countryCode]，作为某个特定文字系统的通用回退。

一个完整支持、拥有多种文字系统的语言应当定义一个通用的仅语言语言区域（例如 'zh'）、语言+文字系统语言区域（例如 'zh_Hans' 和 'zh_Hant'），以及各种语言+文字系统+国家语言区域（例如 'zh_Hans_CN'）。完整定义所有这些受支持的语言区域并非严格要求，但可以在最多数情况下实现正确的语言区域解析。可以使用 [Locale.fromSubtags] 构造函数来指定这些语言区域：

```dart
// Full Chinese support for CN, TW, and HK
supportedLocales: <Locale>[
  const Locale.fromSubtags(languageCode: 'zh'), // generic Chinese 'zh'
  const Locale.fromSubtags(languageCode: 'zh', scriptCode: 'Hans'), // generic simplified Chinese 'zh_Hans'
  const Locale.fromSubtags(languageCode: 'zh', scriptCode: 'Hant'), // generic traditional Chinese 'zh_Hant'
  const Locale.fromSubtags(languageCode: 'zh', scriptCode: 'Hans', countryCode: 'CN'), // 'zh_Hans_CN'
  const Locale.fromSubtags(languageCode: 'zh', scriptCode: 'Hant', countryCode: 'TW'), // 'zh_Hant_TW'
  const Locale.fromSubtags(languageCode: 'zh', scriptCode: 'Hant', countryCode: 'HK'), // 'zh_Hant_HK'
],
```

省略其中一些回退项，可能会导致某些边缘情况解析不正确。例如，如果省略了 'zh_Hans' 和 'zh_Hans_CN'，台湾地区使用简体中文的用户（'zh_Hans_TW'）可能会被解析为繁体中文。
{@endtemplate}

另请参阅：

- [MaterialApp.supportedLocales]，用于设置其所创建的 [WidgetsApp] 的 `supportedLocales`。
- [localeResolutionCallback]，在设备语言区域发生变化时用于解析应用语言区域的应用回调。
- [localizationsDelegates]，共同定义了本应用所使用的全部本地化资源。
- [basicLocaleListResolution]，默认的语言区域解析算法。

### tapBehaviorButtonBuilder

构建 [WidgetInspector] 用于更改应用中点击组件时默认行为的组件。

这使得 [MaterialApp] 和 [CupertinoApp] 可以为各自的设计体系使用风格相符的按钮，而无需让 [WidgetInspector] 依赖 Material 或 Cupertino 包。

### textStyle

应用中 [Text] 的默认文字样式。

### title

{@template flutter.widgets.widgetsApp.title}
设备用来向用户标识本应用的一行简短描述。

在 Android 上，标题会显示在任务管理器的应用快照上方，用户按下"最近应用"按钮时会看到这些快照。在 iOS 上无法使用该值，而是优先使用应用 `Info.plist` 中的 `CFBundleDisplayName`（如果存在），否则使用 `CFBundleName`。在网页上，它会用作页面标题，显示在浏览器的已打开标签页列表中。

如果想提供本地化的标题，请改用 [onGenerateTitle]。
{@endtemplate}

### useInheritedMediaQuery

{@template flutter.widgets.widgetsApp.useInheritedMediaQuery}
已废弃。该设置现在会被忽略。

本组件从不会引入自己的 [MediaQuery]；这一职责由 [View] 组件负责。
{@endtemplate}
