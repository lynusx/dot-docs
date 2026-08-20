---
title: PageTransitionsTheme
slug: PageTransitionsTheme-class
---

Defines the page transition animations used by [MaterialPageRoute] for different [TargetPlatform]s.

The [MaterialPageRoute.buildTransitions] method looks up the current [PageTransitionsTheme] with `Theme.of(context).pageTransitionsTheme` and delegates to [buildTransitions].

If a builder with a matching platform is not found, then the [ZoomPageTransitionsBuilder] is used.

<callout-box>

This example shows a [MaterialApp] that defines a custom [PageTransitionsTheme].

{@macro material_ui.dartpad_guide}

{@example /example/lib/page_transitions_theme/page_transitions_theme.0.dart#body}

</callout-box>

See also:

- [ThemeData.pageTransitionsTheme], which defines the default page transitions for the overall theme.
- [FadeUpwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android O.
- [OpenUpwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android P.
- [ZoomPageTransitionsBuilder], which defines the default page transition that's similar to the one provided by Android Q.
- [FadeForwardsPageTransitionsBuilder], which defines the default page transition that's similar to the one provided by Android U.
- [CupertinoPageTransitionsBuilder], which defines a horizontal page transition that matches native iOS page transitions.

## 构造函数

### new

```dart
const PageTransitionsTheme({
  Map<TargetPlatform, PageTransitionsBuilder> _builders = _defaultBuilders,
})
```

Constructs an object that selects a transition based on the platform.

By default the list of builders is: [ZoomPageTransitionsBuilder] for [TargetPlatform.android], [TargetPlatform.windows] and [TargetPlatform.linux] and [CupertinoPageTransitionsBuilder] for [TargetPlatform.iOS] and [TargetPlatform.macOS].

## 实例属性

### builders

no setter
The [PageTransitionsBuilder]s supported by this theme.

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

Delegates to the builder for the current [ThemeData.platform]. If a builder for the current platform is not found, then the [ZoomPageTransitionsBuilder] is used.

[MaterialPageRoute.buildTransitions] delegates to this method.

### delegatedTransition

```dart
DelegatedTransitionBuilder? delegatedTransition(
  TargetPlatform platform,
)
```

Provides the delegate transition for the target platform.

{@macro flutter.widgets.delegatedTransition}
