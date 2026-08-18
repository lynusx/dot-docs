---
title: CupertinoRouteTransitionMixin
slug: CupertinoRouteTransitionMixin-mixin
---

A mixin that replaces the entire screen with an iOS transition for a [PageRoute].

{@template flutter.cupertino.cupertinoRouteTransitionMixin}
The page slides in from the right and exits in reverse. The page also shifts to the left in parallax when another page enters to cover it.

The page slides in from the bottom and exits in reverse with no parallax effect for fullscreen dialogs.
{@endtemplate}

See also:

- [MaterialRouteTransitionMixin], which is a mixin that provides platform-appropriate transitions for a [PageRoute].
- [CupertinoPageRoute], which is a [PageRoute] that leverages this mixin.

## 静态属性

### kTransitionDuration

The duration of the page transition.

A relatively rigorous eyeball estimation.

## 静态方法

### buildPageTransitions

```dart
Widget buildPageTransitions(
  PageRoute<T> route,
  BuildContext context,
  Animation<double> animation,
  Animation<double> secondaryAnimation,
  Widget child,
)
```

Returns a [CupertinoFullscreenDialogTransition] if [route] is a full screen dialog, otherwise a [CupertinoPageTransition] is returned.

Used by [CupertinoPageRoute.buildTransitions].

This method can be applied to any [PageRoute], not just [CupertinoPageRoute]. It's typically used to provide a Cupertino style horizontal transition for material widgets when the target platform is [TargetPlatform.iOS].

See also:

- [CupertinoPageTransitionsBuilder], which uses this method to define a [PageTransitionsBuilder] for the [PageTransitionsTheme].

## 实例属性

### previousTitle

no setter
The title string of the previous [CupertinoPageRoute].

The [ValueListenable]'s value is readable after the route is installed onto a [Navigator]. The [ValueListenable] will also notify its listeners if the value changes (such as by replacing the previous route).

The [ValueListenable] itself will be null before the route is installed. Its content value will be null if the previous route has no title or is not a [CupertinoPageRoute].

See also:

- [ValueListenableBuilder], which can be used to listen and rebuild widgets based on a ValueListenable.

### title

no setter
{@template flutter.cupertino.CupertinoRouteTransitionMixin.title}
A title string for this route.

Used to auto-populate [CupertinoNavigationBar] and [CupertinoSliverNavigationBar]'s `middle`/`largeTitle` widgets when one is not manually supplied.
{@endtemplate}

## 实例方法

### buildContent

```dart
Widget buildContent(BuildContext context)
```

Builds the primary contents of the route.
