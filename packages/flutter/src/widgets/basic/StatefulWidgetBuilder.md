---
title: StatefulWidgetBuilder
slug: StatefulWidgetBuilder-typedef
---

```dart
typedef StatefulWidgetBuilder =
    Widget Function(BuildContext context, StateSetter setState)
```

Signature for the builder callback used by [StatefulBuilder].

Call `setState` to schedule the [StatefulBuilder] to rebuild.

