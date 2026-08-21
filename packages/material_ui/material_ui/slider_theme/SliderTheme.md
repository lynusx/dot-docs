---
title: SliderTheme
slug: SliderTheme-class
---

将滑块主题应用到后代 [Slider] 组件。

滑块主题描述了滑块各组成部分的颜色和形状选择。

后代组件通过 [SliderTheme.of] 获取当前主题的 [SliderThemeData] 对象。当某个组件使用 [SliderTheme.of] 时，一旦主题后续发生变化，该组件会自动重建。

滑块的大小取以下三者中的最大值：拇指形状的 [SliderComponentShape.getPreferredSize]、遮罩层形状的 [SliderComponentShape.getPreferredSize]，以及刻度形状的 [SliderTickMarkShape.getPreferredSize]。

另请参阅：

- [SliderThemeData]，用于描述滑块主题的实际配置。
- [SliderComponentShape]，可用于为 [Slider] 的拇指、遮罩层和数值指示器以及 [RangeSlider] 的遮罩层创建自定义形状。
- [SliderTrackShape]，可用于为 [Slider] 的轨道创建自定义形状。
- [SliderTickMarkShape]，可用于为 [Slider] 的刻度创建自定义形状。
- [RangeSliderThumbShape]，可用于为 [RangeSlider] 的拇指创建自定义形状。
- [RangeSliderValueIndicatorShape]，可用于为 [RangeSlider] 的数值指示器创建自定义形状。
- [RangeSliderTrackShape]，可用于为 [RangeSlider] 的轨道创建自定义形状。
- [RangeSliderTickMarkShape]，可用于为 [RangeSlider] 的刻度创建自定义形状。

## 构造函数

### new

```dart
const SliderTheme({
  super.key,
  required SliderThemeData data,
  required super.child,
})
```

将给定的主题 [data] 应用到 [child]。

## 静态方法

### of

```dart
SliderThemeData of(BuildContext context)
```

返回包裹给定上下文的最近一个 [SliderTheme] 实例中的数据。

如果给定的构建上下文中没有 [SliderTheme]，则默认使用环境中的 [ThemeData.sliderTheme]。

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

另请参阅：

- [SliderThemeData]，用于描述滑块主题的实际配置。

## 实例属性

### data

为后代滑块组件指定颜色和形状值。
