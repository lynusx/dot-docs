---
title: debugWidgetBuilderValue
slug: debugWidgetBuilderValue-function
---

```dart
void debugWidgetBuilderValue(Widget widget, Widget? built)
```

Asserts that the `built` widget is not null.

Used when the given `widget` calls a builder function to check that the function returned a non-null value, as typically required.

Does nothing when asserts are disabled.

