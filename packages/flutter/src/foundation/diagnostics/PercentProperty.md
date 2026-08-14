---
title: PercentProperty
slug: PercentProperty-class
---

将 [double] 值限制在 0 到 1 之间并格式化为百分比的属性。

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

为表示百分比或分数的 double 值创建一个诊断属性。

对于 [PercentProperty] 对象，将 [showName] 设为 false 通常是合理的，因为该属性以百分比形式显示这一事实往往已经足以清晰表达其含义。
