---
title: RangeValues
slug: RangeValues-class
---

Object for representing range slider thumb values.

This object is passed into [RangeSlider.values] to set its values, and it is emitted in [RangeSlider.onChanged], [RangeSlider.onChangeStart], and [RangeSlider.onChangeEnd] when the values change.

## 构造函数

### new

```dart
const RangeValues(double start, double end)
```

Creates pair of start and end values.

## 实例属性

### end

The value of the end thumb.

For LTR text direction, the end is the right thumb, and for RTL text direction, the end is the left thumb.

### start

The value of the start thumb.

For LTR text direction, the start is the left thumb, and for RTL text direction, the start is the right thumb.
