---
title: CupertinoPageTransitionsBuilder
slug: CupertinoPageTransitionsBuilder-class
---

A [PageTransitionsBuilder] that provides an iOS-style page transition animation.

The page slides in from the right and exits in reverse. It also shifts to the left in a parallax motion when another page enters to cover it. This transition is commonly seen in native iOS applications.

In a [CupertinoApp], this transition is used automatically when navigating with [CupertinoPageRoute].

See also:

- [CupertinoPageRoute], which uses this transition style by default for Cupertino apps.
- [CupertinoPageTransition], the widget that implements the iOS page transition animation.
- [MaterialPageRoute], an adaptive [PageRoute] that can use this builder through [PageTransitionsTheme].
- [PageTransitionsTheme], which defines the page transitions used by [MaterialPageRoute] for different target platforms.

## 构造函数

### new

```dart
const CupertinoPageTransitionsBuilder()
```

Constructs a page transition animation that matches the iOS transition.

