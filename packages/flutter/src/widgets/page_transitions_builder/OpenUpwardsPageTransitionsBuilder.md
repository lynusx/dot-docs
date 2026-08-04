---
title: OpenUpwardsPageTransitionsBuilder
slug: OpenUpwardsPageTransitionsBuilder-class
---

A page transition builder that animates incoming pages by revealing them from bottom to top with a clipping effect.

This transition combines several animations:
- A clip animation that gradually reveals the new page from bottom to top
- A subtle upward slide of the new page (5% translation)
- A slight upward movement of the old page (2.5% translation)
- A darkening scrim effect on the background

The resulting animation creates a layered effect where the new page appears to open upward from the bottom of the screen while the previous page slides back slightly.

See also:

- [FadeUpwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android O.
- [ZoomPageTransitionsBuilder], which defines the default page transition that's similar to the one provided in Android Q.
- [CupertinoPageTransitionsBuilder], which defines a horizontal page transition that matches native iOS page transitions.
- [PredictiveBackPageTransitionsBuilder], which defines a page transition that allows peeking behind the current route on Android.
- [FadeForwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android U.

## 构造函数

### new

```dart
const OpenUpwardsPageTransitionsBuilder()
```

Constructs a page transition animation that matches the transition used on Android P.

