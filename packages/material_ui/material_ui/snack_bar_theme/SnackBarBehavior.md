---
title: SnackBarBehavior
slug: SnackBarBehavior-enum
---

Defines where a [SnackBar] should appear within a [Scaffold] and how its location should be adjusted when the scaffold also includes a [FloatingActionButton] or a [BottomNavigationBar].

## 枚举值

### fixed

Fixes the [SnackBar] at the bottom of the [Scaffold].

The exception is that the [SnackBar] will be shown above a [BottomNavigationBar] or a [NavigationBar]. Additionally, the [SnackBar] will cause other non-fixed widgets inside [Scaffold] to be pushed above (for example, the [FloatingActionButton]).

### floating

This behavior will cause [SnackBar] to be shown above other widgets in the [Scaffold]. This includes being displayed above a [BottomNavigationBar] or a [NavigationBar], and a [FloatingActionButton] when its location is on the bottom. When the floating action button location is on the top, this behavior will cause the [SnackBar] to be shown above other widgets in the [Scaffold] except the floating action button.

See <https://material.io/design/components/snackbars.html> for more details.
