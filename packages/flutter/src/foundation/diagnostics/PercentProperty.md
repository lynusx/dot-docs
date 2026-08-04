---
title: PercentProperty
slug: PercentProperty-class
---

Property which clamps a [double] to between 0 and 1 and formats it as a percentage.

## 构造函数

### new

```dart
PercentProperty(
  String? name,
  super.fraction, {
  String? ifNull,
  bool showName,
  String? tooltip,
  String? unit,
  DiagnosticLevel level,
})
```

Create a diagnostics property for doubles that represent percentages or fractions.

Setting [showName] to false is often reasonable for [PercentProperty] objects, as the fact that the property is shown as a percentage tends to be sufficient to disambiguate its meaning.

