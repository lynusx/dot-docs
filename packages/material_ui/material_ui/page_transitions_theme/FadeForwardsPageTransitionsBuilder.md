---
title: FadeForwardsPageTransitionsBuilder
slug: FadeForwardsPageTransitionsBuilder-class
---

Used by [PageTransitionsTheme] to define a horizontal [MaterialPageRoute] page transition animation that looks like the default page transition used on Android U.

<callout-box>

This example shows the default page transition on Android.

{@macro material_ui.dartpad_guide}

{@example /example/lib/page_transitions_theme/page_transitions_theme.3.dart#body}

</callout-box>

See also:

- [FadeUpwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android O.
- [OpenUpwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android P.
- [ZoomPageTransitionsBuilder], which defines the default page transition that's similar to the one provided in Android Q.
- [CupertinoPageTransitionsBuilder], which defines a horizontal page transition that matches native iOS page transitions.
- [PredictiveBackPageTransitionsBuilder], which defines a page transition that allows peeking behind the current route on Android.
- [FadeForwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android U.

## 构造函数

### new

```dart
const FadeForwardsPageTransitionsBuilder({Color? backgroundColor})
```

Constructs a page transition animation that matches the transition used on Android U.

## 静态属性

### kTransitionMilliseconds

The value of [transitionDuration] in milliseconds.

Eyeballed on a physical Pixel 9 running Android 16. This does not match the actual value used by native Android, which is 800ms, because native Android is using Material 3 Expressive springs that are not currently supported by Flutter. So for now at least, this is an approximation.

## 实例属性

### backgroundColor

The background color during transition between two routes.

When a new page fades in and the old page fades out, this background color helps avoid a black background between two page.

Defaults to [ColorScheme.surface]
