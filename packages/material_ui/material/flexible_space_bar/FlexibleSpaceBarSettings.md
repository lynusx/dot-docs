---
title: FlexibleSpaceBarSettings
slug: FlexibleSpaceBarSettings-class
---

Provides sizing and opacity information to a [FlexibleSpaceBar].

See also:

- [FlexibleSpaceBar] which creates a flexible space bar.

## 构造函数

### new

```dart
const FlexibleSpaceBarSettings({
  Key? key,
  required double toolbarOpacity,
  required double minExtent,
  required double maxExtent,
  required double currentExtent,
  required Widget child,
  bool? isScrolledUnder,
  bool? hasLeading,
})
```

Creates a Flexible Space Bar Settings widget.

Used by [Scaffold] and [SliverAppBar]. [child] must have a [FlexibleSpaceBar] widget in its tree for the settings to take affect.

## 实例属性

### currentExtent

If the [FlexibleSpaceBar.title] or the [FlexibleSpaceBar.background] is not null, then this value is used to calculate the relative scale of these elements upon initialization.

### hasLeading

True if the FlexibleSpaceBar has a leading widget.

This value is used by the [FlexibleSpaceBar] to determine if there should be a gap between the leading widget and the title.

Null if the caller hasn't determined if the FlexibleSpaceBar has a leading widget.

### isScrolledUnder

True if the FlexibleSpaceBar overlaps the primary scrollable's contents.

This value is used by the [AppBar] to resolve [AppBar.backgroundColor] against [WidgetState.scrolledUnder], i.e. to enable apps to specify different colors when content has been scrolled up and behind the app bar.

Null if the caller hasn't determined if the FlexibleSpaceBar overlaps the primary scrollable's contents.

### maxExtent

Maximum height of the resulting [FlexibleSpaceBar] when fully expanded.

### minExtent

Minimum height of the resulting [FlexibleSpaceBar] when fully collapsed.

### toolbarOpacity

Affects how transparent the text within the toolbar appears.
