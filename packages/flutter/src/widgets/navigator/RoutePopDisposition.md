---
title: RoutePopDisposition
slug: RoutePopDisposition-enum
---

Indicates whether the current route should be popped.

Used as the return value for [Route.willPop].

See also:

- [WillPopScope], a widget that hooks into the route's [Route.willPop] mechanism.

## 枚举值

### pop
Pop the route.

If [Route.willPop] or [Route.popDisposition] return [pop] then the back button will actually pop the current route.

### doNotPop
Do not pop the route.

If [Route.willPop] or [Route.popDisposition] return [doNotPop] then the back button will be ignored.

### bubble
Delegate this to the next level of navigation.

If [Route.willPop] or [Route.popDisposition] return [bubble] then the back button will be handled by the [SystemNavigator], which will usually close the application.

