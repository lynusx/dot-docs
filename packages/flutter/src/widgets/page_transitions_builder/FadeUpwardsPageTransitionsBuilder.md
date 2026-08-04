---
title: FadeUpwardsPageTransitionsBuilder
slug: FadeUpwardsPageTransitionsBuilder-class
---

A page transition builder that animates incoming pages by fading and sliding them upwards.

This transition combines two animations:
- A fade-in effect using an ease-in curve
- An upward slide starting from 25% below the top of the screen

The resulting animation creates a smooth entrance effect where the new page appears to rise up while simultaneously becoming visible.

See also:

- [OpenUpwardsPageTransitionsBuilder], which defines a page transition that's similar to the one provided by Android P.
- [ZoomPageTransitionsBuilder], which defines the default page transition that's similar to the one provided in Android Q.
- [CupertinoPageTransitionsBuilder], which defines a horizontal page transition that matches native iOS page transitions.
- [PredictiveBackPageTransitionsBuilder], which defines a page transition that allows peeking behind the current route on Android U and above.

## 构造函数

### new

```dart
const FadeUpwardsPageTransitionsBuilder()
```

Constructs a page transition animation that slides the page up.

