---
title: RangeValues
slug: RangeValues-class
---

用于表示范围滑块滑块值的对象。

此对象传入 [RangeSlider.values] 以设置其值,并在值发生变化时通过 [RangeSlider.onChanged]、[RangeSlider.onChangeStart] 和 [RangeSlider.onChangeEnd] 发出。

## 构造函数

### new

```dart
const RangeValues(double start, double end)
```

创建一对起始值和结束值。

## 实例属性

### end

结束滑块的值。

在从左到右(LTR)文本方向下,结束滑块是右侧的滑块;在从右到左(RTL)文本方向下,结束滑块是左侧的滑块。

### start

起始滑块的值。

在从左到右(LTR)文本方向下,起始滑块是左侧的滑块;在从右到左(RTL)文本方向下,起始滑块是右侧的滑块。
