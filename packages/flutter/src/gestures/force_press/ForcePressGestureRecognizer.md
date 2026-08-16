---
title: ForcePressGestureRecognizer
slug: ForcePressGestureRecognizer-class
---

在具备力度传感器的设备上识别力度按压（force press）手势。

只有来自单个指针的力度会被用于触发事件。只要指针按压的力度未超过 [ForcePressGestureRecognizer.startPressure]，点击识别器就会在指针抬起时胜过此识别器。只要指针在按压期间的压力始终未超过 [ForcePressGestureRecognizer.startPressure]，长按识别器就会在按压时长超过阈值时间时获胜。

截至 2018 年 11 月，6S 及更高代次的 iPhone 设备（iPhone XR 除外）都具备力度触控功能。此外，少数 Android 设备也具备此功能。

像 Pixel 2 和 Pixel 3 这类使用模拟屏幕压力传感器的设备，不会发送任何与力度按压相关的回调。

上报的压力值始终在 0.0 到 1.0 的范围内，其中 1.0 表示最大压力，0.0 表示最小压力。如果使用自定义的 [interpolation] 回调，上报的压力值将对应该自定义曲线。

## 构造函数

### new

```dart
ForcePressGestureRecognizer({
  double startPressure = 0.4,
  double peakPressure = 0.85,
  GestureForceInterpolation interpolation = _inverseLerp,
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

创建一个力度按压手势识别器。

[startPressure] 默认值为 0.4，[peakPressure] 默认值为 0.85，其中 0.0 表示无压力，1.0 表示最大压力。

[startPressure]、[peakPressure] 和 [interpolation] 参数不能为 null。[peakPressure] 参数必须大于 [startPressure]。对于介于 `pressureMin` 和 `pressureMax` 之间的 `pressure` 值，[interpolation] 回调必须始终返回一个 0.0 到 1.0 范围内的值。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### interpolation

用于将设备原始压力值转换为 0.0 到 1.0 范围内数值的函数。

此函数接收设备的最小压力值、最大压力值和原始触摸压力值，并返回一个 0.0 到 1.0 范围内的值，表示插值后的触摸压力。

对于介于最小压力和最大压力之间的压力值，此函数必须始终返回 0.0 到 1.0 范围内的值。对于不希望支持的值，可以返回 `double.NaN`。

默认情况下，此函数采用线性插值；不过，更改此函数有助于适配不同设备对压力响应方式的差异，或改变压力反馈动画的渲染效果。

例如，可以使用缓入（ease-in）曲线来确定插值结果：

```dart
double interpolateWithEasing(double min, double max, double t) {
   final double lerp = (t - min) / (max - min);
   return Curves.easeIn.transform(lerp);
}
```

### onEnd

指针不再与屏幕接触。

指针的位置通过回调的 `details` 参数提供，该参数是一个 [ForcePressDetails] 对象。

### onPeak

指针与屏幕保持接触，且刚刚以超过 [peakPressure] 的力度进行了按压。这是一个任意设定的第二级动作阈值，并不一定是设备可能达到的最大压力值（即 1.0）。

指针的位置通过回调的 `details` 参数提供，该参数是一个 [ForcePressDetails] 对象。

### onStart

指针与屏幕保持接触，且刚刚以超过 [startPressure] 的力度进行了按压。因此，如果存在其他手势检测器，只有力度按压手势会被识别，其余手势都会被拒绝。

指针的位置通过回调的 `details` 参数提供，该参数是一个 [ForcePressDetails] 对象。

### onUpdate

指针与屏幕保持接触，并且正在屏幕平面上移动、以变化的力度按压屏幕，或者两者同时发生。

在 [onStart] 和/或 [onPeak] 被调用之后、[onEnd] 被调用之前，此回调会在每次指针事件发生时被调用，无论这段时间内的压力如何变化。指针的位置和压力通过回调的 `details` 参数提供，该参数是一个 [ForcePressDetails] 对象。

### peakPressure

使力度按压达到峰值所需的按压力度。

0.0 表示无压力，1.0 表示最大压力。此值必须大于 [startPressure]。

### startPressure

触发力度按压所需的按压力度。

0.0 表示无压力，1.0 表示最大压力。
