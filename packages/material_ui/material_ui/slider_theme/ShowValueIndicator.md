---
title: ShowValueIndicator
slug: ShowValueIndicator-enum
---

Describes the conditions under which the value indicator on a [Slider] will be shown. Used in [Slider.showValueIndicator] and [SliderThemeData.showValueIndicator].

See also:

- [Slider], a Material Design slider widget.
- [SliderThemeData], which describes the actual configuration of a slider theme.

## 枚举值

### onlyForDiscrete

The value indicator will only be shown while dragging for discrete sliders (sliders where [Slider.divisions] is non-null).

### onlyForContinuous

The value indicator will only be shown while dragging for continuous sliders (sliders where [Slider.divisions] is null).

### always

The value indicator is shown while dragging.

### onDrag

The value indicator is shown while dragging.

### alwaysVisible

The value indicator is always displayed as long as the slider has a [Slider.onChanged] callback.

### never

The value indicator will never be shown.
