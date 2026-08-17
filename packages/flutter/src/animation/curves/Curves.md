---
title: Curves
slug: Curves-class
---

常见动画曲线的集合。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_bounce_in.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_bounce_in_out.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_bounce_out.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_decelerate.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_sine.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_quad.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_cubic.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_quart.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_quint.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_expo.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_circ.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_back.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_sine.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_quad.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_cubic.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_quart.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_quint.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_expo.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_circ.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_back.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_sine.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_quad.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_cubic.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_quart.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_quint.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_expo.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_circ.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_back.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_elastic_in.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_elastic_in_out.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_elastic_out.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_fast_out_slow_in.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_slow_middle.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_linear.mp4}

另请参阅：

- [Curve]，[Curves] 类中提供的这些常量所实现的接口。
- [Easing]，Material 动画曲线相关内容。

## 静态属性

### bounceIn

一条振幅逐渐增大的振荡曲线。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_bounce_in.mp4}

### bounceInOut

一条振幅先增大后减小的振荡曲线。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_bounce_in_out.mp4}

### bounceOut

一条振幅先增大后减小的振荡曲线。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_bounce_out.mp4}

### decelerate

一条变化速率先快后慢的曲线，是一条倒置的 `f(t) = t²` 抛物线。

这等价于取单位因子（默认因子）的 Android `DecelerateInterpolator` 类。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_decelerate.mp4}

### ease

一条先快速加速、后缓慢结束的三次动画曲线。

这与 CSS 缓动函数 `ease` 相同。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease.mp4}

### easeIn

一条先缓慢开始、后快速结束的三次动画曲线。

这与 CSS 缓动函数 `ease-in` 相同。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in.mp4}

### easeInBack

一条先缓慢开始、后快速结束的三次动画曲线。此曲线类似于 [Curves.elasticIn]，都会在到达终点前超出边界。不过，此曲线不是像后者那样在上升前反复摆动，而是只超出一次边界，然后继续上升。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_back.mp4}

### easeInCirc

一条先缓慢开始、后快速结束的三次动画曲线。此曲线实际上是一个圆的右下四分之一部分。

与 [Curves.easeInExpo] 类似，此曲线的变化相当剧烈，如果动画时长不够长，会降低动画的清晰度。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_circ.mp4}

### easeInCubic

一条先缓慢开始、后快速结束的三次动画曲线。此曲线基于三次方程 `f(t) = t³`。在为将要动画移出视口的组件选择曲线时，这是一个稳妥的选择。

与 [Curves.easeInQuad] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_cubic.mp4}

### easeInExpo

一条先缓慢开始、后快速结束的三次动画曲线。此曲线基于指数方程 `f(t) = 2¹⁰⁽ᵗ⁻¹⁾`。

使用此曲线可以为动画增添额外的张力，但可能需要延长动画时长，以抵消曲线陡峭带来的影响。

与 [Curves.easeInQuint] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_expo.mp4}

### easeInOut

一条先缓慢开始、然后加速、最后缓慢结束的三次动画曲线。

这与 CSS 缓动函数 `ease-in-out` 相同。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out.mp4}

### easeInOutBack

一条先缓慢开始、然后加速、最后缓慢结束的三次动画曲线。此曲线可以想象为前半段是 [Curves.easeInBack]，后半段是 [Curves.easeOutBack]。

由于此曲线是以两条曲线为基础构成的，最终产生的动画会在到达终点前两次超出边界——先超出下边界，再超出上边界，最后回落到最终位置。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_back.mp4}

### easeInOutCirc

一条先缓慢开始、然后加速、最后缓慢结束的三次动画曲线。此曲线可以想象为前半段是 [Curves.easeInCirc]，后半段是 [Curves.easeOutCirc]。

与 [Curves.easeInOutExpo] 类似，此曲线的变化相当剧烈，如果动画时长不够长，会降低动画的清晰度。

与 [Curves.easeInOutExpo] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_circ.mp4}

### easeInOutCubic

一条先缓慢开始、然后加速、最后缓慢结束的三次动画曲线。此曲线可以想象为前半段是 [Curves.easeInCubic]，后半段是 [Curves.easeOutCubic]。

在为初始位置和最终位置都处于视口内的组件选择曲线时，这是一个稳妥的选择。

与 [Curves.easeInOutQuad] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_cubic.mp4}

### easeInOutCubicEmphasized

一条先缓慢开始、随后不久便加速、最后缓慢结束的三次动画曲线。此曲线可以想象成 [easeInOutCubic] 更陡峭的版本。

在为初始位置和最终位置都处于视口内的组件选择曲线时，此曲线能带来更强调的缓动效果。

与 [Curves.easeInOutCubic] 相比，此曲线略微更陡峭。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_cubic_emphasized.mp4}

### easeInOutExpo

一条先缓慢开始、然后加速、最后缓慢结束的三次动画曲线。

由于此曲线是通过指数函数得到的，其中点处的变化异常陡峭。使用此曲线设计动画时应格外留意。

与 [Curves.easeInOutQuint] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_expo.mp4}

### easeInOutQuad

一条先缓慢开始、然后加速、最后缓慢结束的三次动画曲线。此曲线可以想象为前半段是 [Curves.easeInQuad]，后半段是 [Curves.easeOutQuad]。

与 [Curves.easeInOutSine] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_quad.mp4}

### easeInOutQuart

一条先缓慢开始、然后加速、最后缓慢结束的三次动画曲线。此曲线可以想象为前半段是 [Curves.easeInQuart]，后半段是 [Curves.easeOutQuart]。

使用此曲线或更陡峭曲线的动画，适当延长时长有助于避免动作显得不自然。

与 [Curves.easeInOutCubic] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_quart.mp4}

### easeInOutQuint

一条先缓慢开始、然后加速、最后缓慢结束的三次动画曲线。此曲线可以想象为前半段是 [Curves.easeInQuint]，后半段是 [Curves.easeOutQuint]。

与 [Curves.easeInOutQuart] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_quint.mp4}

### easeInOutSine

一条先缓慢开始、然后加速、最后缓慢结束的三次动画曲线。此曲线与 [Curves.easeInOut] 类似，但采用正弦缓动，使开始和结束都略微不那么突兀。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_sine.mp4}

### easeInQuad

一条先缓慢开始、后快速结束的三次动画曲线。基于二次方程 `f(t) = t²`，此曲线实际上是 [Curves.decelerate] 的反函数。

与 [Curves.easeInSine] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_quad.mp4}

### easeInQuart

一条先缓慢开始、后快速结束的三次动画曲线。此曲线基于四次方程 `f(t) = t⁴`。

使用此曲线或更陡峭曲线的动画，适当延长时长有助于避免动作显得不自然。

与 [Curves.easeInCubic] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_quart.mp4}

### easeInQuint

一条先缓慢开始、后快速结束的三次动画曲线。此曲线基于五次方程 `f(t) = t⁵`。

与 [Curves.easeInQuart] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_quint.mp4}

### easeInSine

一条先缓慢开始、后快速结束的三次动画曲线。此曲线与 [Curves.easeIn] 类似，但采用正弦缓动，使开始和结束都略微不那么突兀。尽管如此，其效果依然相当柔和，乍看之下很难与 [Curves.linear] 区分开来。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_sine.mp4}

### easeInToLinear

一条先缓慢开始、后线性结束的三次动画曲线。

与 [linearToEaseOut] 互为对称动画。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_to_linear.mp4}

### easeOut

一条先快速开始、后缓慢结束的三次动画曲线。

这与 CSS 缓动函数 `ease-out` 相同。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out.mp4}

### easeOutBack

一条先快速开始、后缓慢结束的三次动画曲线。此曲线类似于 [Curves.elasticOut]，都会在到达终点前超出边界。不过，此曲线不是像后者那样在上升后反复摆动，而是只超出一次边界。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_back.mp4}

### easeOutCirc

一条先快速开始、后缓慢结束的三次动画曲线。此曲线实际上是一个圆的左上四分之一部分。

与 [Curves.easeOutExpo] 类似，此曲线的变化相当剧烈，如果动画时长不够长，会降低动画的清晰度。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_circ.mp4}

### easeOutCubic

一条先快速开始、后缓慢结束的三次动画曲线。此曲线是 [Curves.easeInCubic] 的翻转版本。

在为将要进入或已处于视口内的组件位置选择动画曲线时，这是一个稳妥的选择。

与 [Curves.easeOutQuad] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_cubic.mp4}

### easeOutExpo

一条先快速开始、后缓慢结束的三次动画曲线。此曲线是 [Curves.easeInExpo] 的翻转版本。使用此曲线可以为动画增添额外的张力，但可能需要延长动画时长，以抵消曲线陡峭带来的影响。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_expo.mp4}

### easeOutQuad

一条先快速开始、后缓慢结束的三次动画曲线。此曲线实际上与 [Curves.decelerate] 相同，只是改用三次贝塞尔函数来模拟。

与 [Curves.easeOutSine] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_quad.mp4}

### easeOutQuart

一条先快速开始、后缓慢结束的三次动画曲线。此曲线是 [Curves.easeInQuart] 的翻转版本。

使用此曲线或更陡峭曲线的动画，适当延长时长有助于避免动作显得不自然。

与 [Curves.easeOutCubic] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_quart.mp4}

### easeOutQuint

一条先快速开始、后缓慢结束的三次动画曲线。此曲线是 [Curves.easeInQuint] 的翻转版本。

与 [Curves.easeOutQuart] 相比，此曲线略微更陡峭。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_quint.mp4}

### easeOutSine

一条先快速开始、后缓慢结束的三次动画曲线。此曲线与 [Curves.easeOut] 类似，但采用正弦缓动，使开始和结束都略微不那么突兀。尽管如此，其效果依然相当柔和，乍看之下很难与 [Curves.linear] 区分开来。

源自 Robert Penner 的缓动函数。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_sine.mp4}

### elasticIn

一条振幅逐渐增大、同时会超出边界的振荡曲线。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_elastic_in.mp4}

### elasticInOut

一条振幅先增大后减小、同时会超出边界的振荡曲线。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_elastic_in_out.mp4}

### elasticOut

一条振幅逐渐减小、同时会超出边界的振荡曲线。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_elastic_out.mp4}

### fastEaseInToSlowEaseOut

一条先缓慢开始、随即快速加速、最后缓慢结束的曲线。

此曲线默认用于为 [CupertinoPageRoute] 所使用的页面过渡制作动画。

此曲线源自对 iPhone 14 Pro Max 上原生 iOS 16.3 动画帧的绘图分析：具体做法是逐帧测量过渡动画的位置，并将其绘制成与时间的对应关系图，然后严格拟合出一条与所测数据点相符的三次曲线。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_fast_ease_in_to_slow_ease_out.mp4}

### fastLinearToSlowEaseIn

一条起始阶段非常陡峭且呈线性、随后迅速趋于平缓、并极其缓慢地缓入结束的曲线。

在 iOS 上，如果滑动手势在滑动过程中途结束，此曲线默认用于将页面动画返回其原始位置。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_fast_linear_to_slow_ease_in.mp4}

### fastOutSlowIn

一条先快速开始、然后缓动至最终位置的曲线。

在整个动画过程中，对象大部分时间都停留在接近最终目的地的位置。因此，用户不会长时间等待动画结束，动效带来的负面影响也会降到最低。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_fast_out_slow_in.mp4}

另请参阅：

- [Easing.legacy]，此曲线在 Material 规范中的名称。

### linear

一条线性动画曲线。

这是单位区间上的恒等映射：其 [Curve.transform] 方法会原样返回输入值。当某处需要一个 [Curve]，但又不希望实际产生任何曲线效果时，可将此曲线用作默认曲线。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_linear.mp4}

### linearToEaseOut

一条先线性开始、后缓慢结束的三次动画曲线。

与 [easeInToLinear] 互为对称动画。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_linear_to_ease_out.mp4}

### slowMiddle

一条先快速开始、中途减速、后快速结束的三次动画曲线。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_slow_middle.mp4}
