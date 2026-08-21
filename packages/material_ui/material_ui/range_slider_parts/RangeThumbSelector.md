---
title: RangeThumbSelector
slug: RangeThumbSelector-typedef
---

```dart
typedef RangeThumbSelector =
    Thumb? Function(
      TextDirection textDirection,
      RangeValues values,
      double tapValue,
      Size thumbSize,
      Size trackSize,
      double dx,
    )
```

决定应该选中哪个滑块(如果有的话)。

默认实现会找到最近的滑块,但如果两个滑块彼此靠得很近,会等待由 [dx] 定义的移动量,以此来确定被选中的滑块。

重写 [SliderThemeData.thumbSelector] 可实现自定义滑块选择逻辑。
