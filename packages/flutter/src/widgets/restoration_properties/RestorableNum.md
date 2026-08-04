---
title: RestorableNum
slug: RestorableNum-class
---

A [RestorableProperty] that knows how to store and restore a [num].

{@template flutter.widgets.RestorableNum}
The current [value] of this property is stored in the restoration data. During state restoration the property is restored to the value it had when the restoration data it is getting restored from was collected.

If no restoration data is available, [value] is initialized to the `defaultValue` given in the constructor.
{@endtemplate}

Instead of using the more generic [RestorableNum] directly, consider using one of the more specific subclasses (e.g. [RestorableDouble] to store a [double] and [RestorableInt] to store an [int]).

See also:

- [RestorableNumN] for the nullable version of this class.

## 构造函数

### new

```dart
RestorableNum(super.defaultValue)
```

Creates a [RestorableNum].

{@template flutter.widgets.RestorableNum.constructor}
If no restoration data is available to restore the value in this property from, the property will be initialized with the provided `defaultValue`.
{@endtemplate}

