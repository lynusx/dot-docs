---
title: AnimatedWidgetBaseState
slug: AnimatedWidgetBaseState-class
---

带隐式动画、且需要在动画运行期间重建其组件树的组件的基类。

这个类会在动画每次 tick 时调用 [build]。若想要一个不在每帧都重建的变体，可以考虑直接继承 [ImplicitlyAnimatedWidgetState]。

子类必须实现 [forEachTween] 方法，以便 [AnimatedWidgetBaseState] 遍历子类组件的字段并对其执行动画。
