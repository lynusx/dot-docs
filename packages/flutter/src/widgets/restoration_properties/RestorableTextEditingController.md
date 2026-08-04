---
title: RestorableTextEditingController
slug: RestorableTextEditingController-class
---

A [RestorableProperty] that knows how to store and restore a [TextEditingController].

The [TextEditingController] is accessible via the [value] getter. During state restoration, the property will restore [TextEditingController.text] to the value it had when the restoration data it is getting restored from was collected.

## 构造函数

### new

```dart
RestorableTextEditingController({String? text})
```

Creates a [RestorableTextEditingController].

This constructor treats a null `text` argument as if it were the empty string.

### fromValue

```dart
RestorableTextEditingController.fromValue(TextEditingValue value)
```

Creates a [RestorableTextEditingController] from an initial [TextEditingValue].

This constructor treats a null `value` argument as if it were [TextEditingValue.empty].

