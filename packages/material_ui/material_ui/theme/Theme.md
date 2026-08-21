---
title: Theme
slug: Theme-class
---

为后代组件应用主题。

主题描述了应用的颜色和排版选择。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=oTvQDJOBXmM) 上了解更多关于 [Theme] 的信息。

后代组件使用 [Theme.of] 获取当前主题的 [ThemeData] 对象。当组件使用 [Theme.of] 时，如果之后主题发生变化，该组件会自动重建，以应用这些变化。

[Theme] 组件隐含了一个 [IconTheme] 组件，其取值为该 [Theme] 的 [data] 中的 [ThemeData.iconTheme]。

为了与后代 Cupertino 组件无缝交互，[Theme] 组件会为其后代提供一个 [CupertinoTheme]，其 [CupertinoThemeData] 继承自最近的祖先 [CupertinoTheme]；如果不存在这样的祖先，则从该 [Theme] 的 Material [data] 派生而来。由 Material 派生的 [CupertinoThemeData] 中的取值可以通过 [ThemeData.cupertinoOverrideTheme] 覆盖。继承而来的 [CupertinoThemeData] 中的取值，可以通过用 [CupertinoTheme] 包裹目标子树来覆盖。

另请参阅：

- [ThemeData]，描述了主题的实际配置。
- [AnimatedTheme]，在 [ThemeData] 变化时对其进行动画过渡，而不是一次性切换主题。
- [MaterialApp]，包含一个通过 [MaterialApp.theme] 参数配置的 [AnimatedTheme] 组件。

## 构造函数

### new

```dart
const Theme({super.key, required ThemeData data, required Widget child})
```

将给定的主题 [data] 应用到 [child]。

## 静态方法

### brightnessOf

```dart
Brightness brightnessOf(BuildContext context)
```

根据给定 [context] 中 [ThemeData.brightness] 的取值，获取应用于后代 Material 组件的 [Brightness]。

如果在给定 [context] 中找不到 [InheritedTheme]，或者其 `brightness` 为 null，将回退使用 [MediaQueryData.platformBrightness]。

另请参阅：

- [maybeBrightnessOf]，如果不存在有效的 [InheritedTheme] 或 [MediaQuery]，会返回 null。
- [ThemeData.brightness]，对于后代 Material 组件，此属性的优先级高于 [MediaQueryData.platformBrightness]。

### maybeBrightnessOf

```dart
Brightness? maybeBrightnessOf(BuildContext context)
```

根据给定 [context] 中 [ThemeData.brightness] 的取值，获取应用于后代 Material 组件的 [Brightness]。

如果在给定 [context] 中找不到 [InheritedTheme] 或 [MediaQuery]，将返回 null。

另请参阅：

- [ThemeData.brightness]，对于后代 Material 组件，此属性的优先级高于 [MediaQueryData.platformBrightness]。
- [brightnessOf]，如果不存在有效的 [InheritedTheme] 或 [MediaQuery]，会返回一个默认值，而不是返回 null。

### of

```dart
ThemeData of(BuildContext context)
```

包裹给定上下文的最近一个 [Theme] 实例的数据。

如果给定上下文被提供 [MaterialLocalizations] 的 [Localizations] 组件包裹，返回的数据会根据最近可用的 [MaterialLocalizations] 进行本地化。

如果给定构建上下文中没有 [Theme]，默认使用 [ThemeData.fallback]。

典型用法如下：

```dart
@override
Widget build(BuildContext context) {
  return Text(
    'Example',
    style: Theme.of(context).textTheme.titleLarge,
  );
}
```

当 [Theme] 实际上是在同一个 `build` 函数中创建的（可能是间接创建的，例如作为 [MaterialApp] 的一部分），`build` 函数的 `context` 参数无法用于查找该 [Theme]（因为它位于被返回组件的"上方"）。在这种情况下，可以使用下面借助 [Builder] 的技巧，提供一个位于 [Theme]"下方"的新 [BuildContext] 作用域：

```dart
@override
Widget build(BuildContext context) {
  return MaterialApp(
    theme: ThemeData.light(),
    home: Builder(
      // 创建一个内层 BuildContext，以便我们能够
      // 通过 Theme.of() 引用该 Theme。
      builder: (BuildContext context) {
        return Center(
          child: Text(
            'Example',
            style: Theme.of(context).textTheme.titleLarge,
          ),
        );
      },
    ),
  );
}
```

另请参阅：

- [ColorScheme.of]，一个便捷方法，返回最近的 [Theme] 祖先的 [ThemeData.colorScheme]（等价于 `Theme.of(context).colorScheme`）。
- [TextTheme.of]，一个便捷方法，返回最近的 [Theme] 祖先的 [ThemeData.textTheme]（等价于 `Theme.of(context).textTheme`）。
- [IconTheme.of]，返回最近 [Theme] 的 [ThemeData.iconTheme]；如果没有 [IconTheme] 祖先，则返回 [IconThemeData.fallback]。

## 实例属性

### child

组件树中位于此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### data

为后代组件指定颜色和排版取值。
