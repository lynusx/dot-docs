---
title: Localizations
slug: Localizations-class
---

为其 `child` 定义 [Locale]，以及该子组件所依赖的本地化资源。

## 定义本地化资源

{@tool snippet}

以下这个类是基于 [Dart `intl` 包](https://github.com/dart-lang/i18n/tree/main/pkgs/intl) 定义的，但并非一定要使用 `intl` 包。

```dart
class MyLocalizations {
  MyLocalizations(this.locale);

  final Locale locale;

  static Future<MyLocalizations> load(Locale locale) {
    return initializeMessages(locale.toString())
      .then((void _) {
        return MyLocalizations(locale);
      });
  }

  static MyLocalizations of(BuildContext context) {
    return Localizations.of<MyLocalizations>(context, MyLocalizations)!;
  }

  String title() => Intl.message('<title>', name: 'title', locale: locale.toString());
  // ... more Intl.message() methods like title()
}
```

{@end-tool}
基于 `intl` 包的类会导入一个生成的消息目录（message catalog），该目录提供 `initializeMessages()` 函数以及每个 locale 各自的 `Intl.message()` 存储。这个消息目录由 `intl` 工具生成，该工具会分析源代码中包含 `Intl.message()` 调用的类——在这个例子里就是 `MyLocalizations` 类。

也可以在遵循此示例结构的前提下，选用其他方式来加载和查询本地化资源。

## 加载本地化资源

本地化资源由 [LocalizationsDelegate] 的 `delegates` 列表来加载。每个 delegate 本质上都是一组本地化资源的工厂。之所以存在多个 delegate，是因为应用内的本地化数据可能来自多个来源。

delegate 通常是继承自 [LocalizationsDelegate] 并重写 [LocalizationsDelegate.load] 的简单子类。例如上面定义的 `MyLocalizations` 类所对应的 delegate 会是这样：

```dart
// continuing from previous example...
class _MyDelegate extends LocalizationsDelegate<MyLocalizations> {
  @override
  Future<MyLocalizations> load(Locale locale) => MyLocalizations.load(locale);

  @override
  bool isSupported(Locale locale) {
    // in a real implementation this would only return true for
    // locales that are definitely supported.
    return true;
  }

  @override
  bool shouldReload(_MyDelegate old) => false;
}
```

每个 delegate 都可以看作是封装了一组本地化资源的对象工厂。这些对象通过运行时类型，用 [Localizations.of] 来获取。

[WidgetsApp] 类会创建一个 [Localizations] 组件，因此大多数应用无需自行创建。widget app 的 [Localizations] delegate 可以通过 [WidgetsApp.localizationsDelegates] 进行初始化。[MaterialApp] 类也提供了一个 `localizationsDelegates` 参数，该参数只是被直接传递给了 [WidgetsApp]。

## 在用户界面中获取本地化资源

应用应通过 `Localizations.of<MyLocalizations>(context, MyLocalizations)` 来获取本地化资源集合，其中 MyLocalizations 是应用自定义的类，为每个资源都定义了一个函数。按惯例，这通常是通过自定义本地化资源类（上例中的 `MyLocalizations`）上的一个静态 `.of` 方法来完成的。

例如，使用上面定义的 `MyLocalizations` 类，可以像下面这样查询一个本地化的标题字符串：

```dart
// continuing from previous example...
MyLocalizations.of(context).title()
```

如果 [Localizations] 因为新的 `locale` 而被重建，那么对应于 [BuildContext] `context` 的组件子树会在相应资源加载完成后被重建。

此类本质上是一个 [InheritedWidget]。如果它因为新的 `locale`、不同的 delegate 列表，或者其任一 delegate 的 [LocalizationsDelegate.shouldReload()] 方法返回 true 而被重建，那么通过调用 `Localizations.of(context)` 建立了依赖关系的组件，会在新 locale 的资源加载完成后被重建。

[Localizations] 组件还会实例化一个 [Directionality]，以支持本地化资源所对应的 [Directionality.textDirection]。

## 构造函数

### new

```dart
Localizations({
  Key? key,
  required Locale locale,
  required List<LocalizationsDelegate<dynamic>> delegates,
  Widget? child,
  bool isApplicationLevel = false,
})
```

创建一个可以从中获取本地化数据（如翻译后的字符串）的组件。

### override

```dart
Localizations.override({
  Key? key,
  required BuildContext context,
  Locale? locale,
  List<LocalizationsDelegate<dynamic>>? delegates,
  Widget? child,
})
```

为 `child` 覆盖继承来的 [Locale] 或 [LocalizationsDelegate]。

此工厂构造函数用于处理（通常较少见的）情况：应用的某一部分需要按照与设备所定义的 locale 不同的 locale 来本地化，或者其本地化数据需要来自与 [WidgetsApp.localizationsDelegates] 所定义列表不同的 [LocalizationsDelegate] 列表。

例如，你可以指定 `myWidget` 只按照美式英语 locale 进行本地化：

```dart
Widget build(BuildContext context) {
  return Localizations.override(
    context: context,
    locale: const Locale('en', 'US'),
    child: myWidget,
  );
}
```

`locale` 和 `delegates` 参数默认取自最近的 [Localizations] 祖先的 [Localizations.locale] 和 [Localizations.delegates] 值。

若要为整个应用覆盖 [Localizations.locale] 或 [Localizations.delegates]，请指定 [WidgetsApp.locale] 或 [WidgetsApp.localizationsDelegates]（或者为 [MaterialApp] 指定相同的参数）。

## 静态方法

### localeOf

```dart
Locale localeOf(BuildContext context)
```

对应于 [BuildContext] `context` 的组件树中 Localizations 组件的 locale。

如果作用域内没有 [Localizations] 组件，[Localizations.localeOf] 方法将抛出异常。

### maybeLocaleOf

```dart
Locale? maybeLocaleOf(BuildContext context)
```

对应于 [BuildContext] `context` 的组件树中 Localizations 组件的 locale。

如果作用域内没有 [Localizations] 组件，此函数将返回 null。

### of

```dart
T? of(BuildContext context, Type type)
```

返回对应于给定 `context` 的组件树中，给定 `type` 的本地化资源对象。

如果给定 `context` 内不存在给定 `type` 的资源对象，则返回 null。

此方法通常由 `type` 类上的一个静态工厂方法使用。例如，Flutter 的 MaterialLocalizations 类通过如下定义的方法来查询 Material 资源：

```dart
static MaterialLocalizations of(BuildContext context) {
  return Localizations.of<MaterialLocalizations>(context, MaterialLocalizations)!;
}
```

## 实例属性

### child

此组件在组件树中下方的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### delegates

此列表共同定义了可以通过 [Localizations.of] 获取的本地化资源对象。

### isApplicationLevel

此组件是否是代表应用 locale 的主本地化组件。

### locale

通过 [Localizations.of] 返回的资源将特定于此 locale。
