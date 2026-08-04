---
title: CupertinoScrollBehavior
slug: CupertinoScrollBehavior-class
---

Describes how [Scrollable] widgets behave for [CupertinoApp]s.

{@macro flutter.widgets.scrollBehavior}

Setting a [CupertinoScrollBehavior] will result in descendant [Scrollable] widgets using [BouncingScrollPhysics] by default. No [GlowingOverscrollIndicator] is applied when using a [CupertinoScrollBehavior] either, regardless of platform. When executing on desktop platforms, a [CupertinoScrollbar] is applied to the child.

See also:

- [ScrollBehavior], the default scrolling behavior extended by this class.

## 构造函数

### new

```dart
const CupertinoScrollBehavior()
```

Creates a CupertinoScrollBehavior that uses [BouncingScrollPhysics] and adds [CupertinoScrollbar]s on desktop platforms.

