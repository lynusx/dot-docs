---
title: PopNavigatorRouterDelegateMixin
slug: PopNavigatorRouterDelegateMixin-mixin
---

A mixin that wires [RouterDelegate.popRoute] to the [Navigator] it builds.

This mixin calls [Navigator.maybePop] when it receives an Android back button intent through the [RouterDelegate.popRoute]. Using this mixin guarantees that the back button still respects pageless routes in the navigator.

Only use this mixin if you plan to build a navigator in the [RouterDelegate.build].

## 实例属性

### navigatorKey
no setter
The key used for retrieving the current navigator.

When using this mixin, be sure to use this key to create the navigator.

