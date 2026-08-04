---
title: MaterialRouteTransitionMixin
slug: MaterialRouteTransitionMixin-mixin
---

A mixin that provides platform-adaptive transitions for a [PageRoute].

{@template flutter.material.materialRouteTransitionMixin}
For Android, the entrance transition for the page zooms in and fades in while the exiting page zooms out and fades out. The exit transition is similar, but in reverse.

For iOS, the page slides in from the right and exits in reverse. The page also shifts to the left in parallax when another page enters to cover it. (These directions are flipped in environments with a right-to-left reading direction.)
{@endtemplate}

See also:

- [PageTransitionsTheme], which defines the default page transitions used by the [MaterialRouteTransitionMixin.buildTransitions].
- [ZoomPageTransitionsBuilder], which is the default page transition used by the [PageTransitionsTheme].
- [CupertinoPageTransitionsBuilder], which is the default page transition for iOS and macOS.

## 实例方法

### buildContent

```dart
Widget buildContent(BuildContext context)
```

Builds the primary contents of the route.

