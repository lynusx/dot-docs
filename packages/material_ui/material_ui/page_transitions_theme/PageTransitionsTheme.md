---
title: PageTransitionsTheme
slug: PageTransitionsTheme-class
---

为不同的 [TargetPlatform] 定义 [MaterialPageRoute] 使用的页面过渡动画。

[MaterialPageRoute.buildTransitions] 方法通过 `Theme.of(context).pageTransitionsTheme` 查找当前的 [PageTransitionsTheme]，并委托给 [buildTransitions]。

如果找不到与平台匹配的构建器，则使用 [ZoomPageTransitionsBuilder]。

<callout-box>

此示例展示了一个定义自定义 [PageTransitionsTheme] 的 [MaterialApp]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/page_transitions_theme/page_transitions_theme.0.dart#body}

</callout-box>

另请参阅：

- [ThemeData.pageTransitionsTheme]，为整体主题定义默认的页面过渡效果。
- [FadeUpwardsPageTransitionsBuilder]，定义了一种类似 Android O 提供的页面过渡效果。
- [OpenUpwardsPageTransitionsBuilder]，定义了一种类似 Android P 提供的页面过渡效果。
- [ZoomPageTransitionsBuilder]，定义了类似 Android Q 提供效果的默认页面过渡。
- [FadeForwardsPageTransitionsBuilder]，定义了类似 Android U 提供效果的默认页面过渡。
- [CupertinoPageTransitionsBuilder]，定义了一种与原生 iOS 页面过渡效果一致的水平页面过渡。

## 构造函数

### new

```dart
const PageTransitionsTheme({
  Map<TargetPlatform, PageTransitionsBuilder> _builders = _defaultBuilders,
})
```

构造一个根据平台选择过渡效果的对象。

默认情况下，构建器列表为：[TargetPlatform.android]、[TargetPlatform.windows] 和 [TargetPlatform.linux] 使用 [ZoomPageTransitionsBuilder]，[TargetPlatform.iOS] 和 [TargetPlatform.macOS] 使用 [CupertinoPageTransitionsBuilder]。

## 实例属性

### builders

无设置器
此主题支持的 [PageTransitionsBuilder] 集合。

## 实例方法

### buildTransitions

```dart
Widget buildTransitions(
  PageRoute<T> route,
  BuildContext context,
  Animation<double> animation,
  Animation<double> secondaryAnimation,
  Widget child,
)
```

委托给当前 [ThemeData.platform] 对应的构建器。如果找不到当前平台对应的构建器，则使用 [ZoomPageTransitionsBuilder]。

[MaterialPageRoute.buildTransitions] 会委托给此方法。

### delegatedTransition

```dart
DelegatedTransitionBuilder? delegatedTransition(
  TargetPlatform platform,
)
```

为目标平台提供委托过渡效果。

{@macro flutter.widgets.delegatedTransition}
