---
title: CupertinoNavigationBarBackButton
slug: CupertinoNavigationBarBackButton-class
---

A nav bar back button typically used in [CupertinoNavigationBar].

This is automatically inserted into [CupertinoNavigationBar] and [CupertinoSliverNavigationBar]'s `leading` slot when `automaticallyImplyLeading` is true.

When manually inserted, the [CupertinoNavigationBarBackButton] should only be used in routes that can be popped unless a custom [onPressed] is provided.

Shows a back chevron and the previous route's title when available from the previous [CupertinoPageRoute.title]. If [previousPageTitle] is specified, it will be shown instead.

## 构造函数

### new

```dart
const CupertinoNavigationBarBackButton({
  super.key,
  Color? color,
  String? previousPageTitle,
  VoidCallback? onPressed,
})
```

Construct a [CupertinoNavigationBarBackButton] that can be used to pop the current route.

## 实例属性

### color

The [Color] of the back button.

Can be used to override the color of the back button chevron and label.

Defaults to [CupertinoTheme]'s `primaryColor` if null.

### onPressed

An override callback to perform instead of the default behavior which is to pop the [Navigator].

It can, for instance, be used to pop the platform's navigation stack via [SystemNavigator] instead of Flutter's [Navigator] in add-to-app situations.

Defaults to null.

### previousPageTitle

An override for showing the previous route's title. If null, it will be automatically derived from [CupertinoPageRoute.title] if the current and previous routes are both [CupertinoPageRoute]s.
