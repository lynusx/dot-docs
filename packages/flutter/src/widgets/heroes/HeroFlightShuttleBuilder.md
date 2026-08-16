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

一个函数，让 [Hero] 自行提供在其从一个路由飞跃到另一个路由过程中所显示的 [Widget]，取代默认行为（默认是显示目标路由中 Hero 的实例）。
