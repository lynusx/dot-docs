---
title: ExpansionPanelRadio
slug: ExpansionPanelRadio-class
---

An expansion panel that allows for radio-like functionality. This means that at any given time, at most, one [ExpansionPanelRadio] can remain expanded.

A unique identifier [value] must be assigned to each panel. This identifier allows the [ExpansionPanelList] to determine which [ExpansionPanelRadio] instance should be expanded.

See [ExpansionPanelList.radio] for a sample implementation.

## 构造函数

### new

```dart
ExpansionPanelRadio({
  required Object value,
  required ExpansionPanelHeaderBuilder headerBuilder,
  required Widget body,
  bool canTapOnHeader,
  Color? backgroundColor,
  Color? splashColor,
  Color? highlightColor,
})
```

An expansion panel that allows for radio functionality.

A unique [value] must be passed into the constructor.

## 实例属性

### value
The value that uniquely identifies a radio panel so that the currently selected radio panel can be identified.

