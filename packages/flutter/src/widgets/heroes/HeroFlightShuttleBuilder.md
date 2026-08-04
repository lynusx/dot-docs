---
title: HeroFlightShuttleBuilder
slug: HeroFlightShuttleBuilder-typedef
---

```dart
typedef HeroFlightShuttleBuilder =
    Widget Function(
      BuildContext flightContext,
      Animation<double> animation,
      HeroFlightDirection flightDirection,
      BuildContext fromHeroContext,
      BuildContext toHeroContext,
    )
```

A function that lets [Hero]es self supply a [Widget] that is shown during the hero's flight from one route to another instead of default (which is to show the destination route's instance of the Hero).

