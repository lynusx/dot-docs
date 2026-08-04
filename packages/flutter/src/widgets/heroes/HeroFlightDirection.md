---
title: HeroFlightDirection
slug: HeroFlightDirection-enum
---

Direction of the hero's flight based on the navigation operation.

## 枚举值

### push
A flight triggered by a route push.

The animation goes from 0 to 1.

If no custom [HeroFlightShuttleBuilder] is supplied, the top route's [Hero] child is shown in flight.

### pop
A flight triggered by a route pop.

The animation goes from 1 to 0.

If no custom [HeroFlightShuttleBuilder] is supplied, the bottom route's [Hero] child is shown in flight.

