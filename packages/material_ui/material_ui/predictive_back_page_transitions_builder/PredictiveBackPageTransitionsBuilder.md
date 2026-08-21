---
title: PredictiveBackPageTransitionsBuilder
slug: PredictiveBackPageTransitionsBuilder-class
---

供 [PageTransitionsTheme] 使用，用于定义一种外观类似 Android U 及以上版本使用预测性返回时的默认页面转场效果的 [MaterialPageRoute] 页面转场动画。

预测性返回仅在 Android U 及以上版本受支持，如果其他平台使用了此 [PageTransitionsBuilder]，将回退为 [FadeForwardsPageTransitionsBuilder]。

在 Android U 及以上版本使用时，会随返回手势一同动画显示目标路由。可以通过向屏幕边缘拖动来取消。

另请参阅：

- [PredictiveBackFullscreenPageTransitionsBuilder]，Android 预测性返回页面转场的另一种变体。
- [FadeForwardsPageTransitionsBuilder]，定义了与 Android 16 中提供的效果类似的默认页面转场。
- [ZoomPageTransitionsBuilder]，定义了与 Android 10 中提供的效果类似的默认页面转场。
- [OpenUpwardsPageTransitionsBuilder]，定义了与 Android 9 提供的效果类似的页面转场。
- [FadeUpwardsPageTransitionsBuilder]，定义了与 Android 8 提供的效果类似的页面转场。
- [CupertinoPageTransitionsBuilder]，定义了与原生 iOS 页面转场相匹配的水平页面转场。
- https://developer.android.com/design/ui/mobile/guides/patterns/predictive-back#shared-element-transition ，此页面转场效果的 Android 规范，称为共享元素（Shared Element）页面转场。

## 构造函数

### new

```dart
const PredictiveBackPageTransitionsBuilder({Color? fallbackColor})
```

创建一个匹配 Android U 预测性返回转场效果的 [PageTransitionsBuilder] 实例。

## 实例属性

### fallbackColor

当不支持预测性返回转场时使用的遮罩层（背景）颜色。

如果未提供，将使用默认 [FadeForwardsPageTransitionsBuilder] 的背景色。
