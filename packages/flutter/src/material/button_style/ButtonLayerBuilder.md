---
title: ButtonLayerBuilder
slug: ButtonLayerBuilder-typedef
---

```dart
typedef ButtonLayerBuilder =
    Widget Function(
      BuildContext context,
      Set<WidgetState> states,
      Widget? child,
    )
```

The type for [ButtonStyle.backgroundBuilder] and [ButtonStyle.foregroundBuilder].

The [states] parameter is the button's current pressed/hovered/etc state. The [child] is typically a descendant of the returned widget.

