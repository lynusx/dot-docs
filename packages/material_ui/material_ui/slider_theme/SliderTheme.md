---
title: SliderTheme
slug: SliderTheme-class
---

Applies a slider theme to descendant [Slider] widgets.

A slider theme describes the colors and shape choices of the slider components.

Descendant widgets obtain the current theme's [SliderThemeData] object using [SliderTheme.of]. When a widget uses [SliderTheme.of], it is automatically rebuilt if the theme later changes.

The slider is as big as the largest of the [SliderComponentShape.getPreferredSize] of the thumb shape, the [SliderComponentShape.getPreferredSize] of the overlay shape, and the [SliderTickMarkShape.getPreferredSize] of the tick mark shape.

See also:

- [SliderThemeData], which describes the actual configuration of a slider theme.
- [SliderComponentShape], which can be used to create custom shapes for the [Slider]'s thumb, overlay, and value indicator and the [RangeSlider]'s overlay.
- [SliderTrackShape], which can be used to create custom shapes for the [Slider]'s track.
- [SliderTickMarkShape], which can be used to create custom shapes for the [Slider]'s tick marks.
- [RangeSliderThumbShape], which can be used to create custom shapes for the [RangeSlider]'s thumb.
- [RangeSliderValueIndicatorShape], which can be used to create custom shapes for the [RangeSlider]'s value indicator.
- [RangeSliderTrackShape], which can be used to create custom shapes for the [RangeSlider]'s track.
- [RangeSliderTickMarkShape], which can be used to create custom shapes for the [RangeSlider]'s tick marks.

## 构造函数

### new

```dart
const SliderTheme({
  super.key,
  required SliderThemeData data,
  required super.child,
})
```

Applies the given theme [data] to [child].

## 静态方法

### of

```dart
SliderThemeData of(BuildContext context)
```

Returns the data from the closest [SliderTheme] instance that encloses the given context.

Defaults to the ambient [ThemeData.sliderTheme] if there is no [SliderTheme] in the given build context.

<callout-box>

```dart
class Launch extends StatefulWidget {
  const Launch({super.key});

  @override
  State createState() => LaunchState();
}

class LaunchState extends State<Launch> {
  double _rocketThrust = 0;

  @override
  Widget build(BuildContext context) {
    return SliderTheme(
      data: SliderTheme.of(context).copyWith(activeTrackColor: const Color(0xff804040)),
      child: Slider(
        onChanged: (double value) { setState(() { _rocketThrust = value; }); },
        value: _rocketThrust,
      ),
    );
  }
}
```

</callout-box>

See also:

- [SliderThemeData], which describes the actual configuration of a slider theme.

## 实例属性

### data

Specifies the color and shape values for descendant slider widgets.
