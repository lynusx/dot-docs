---
title: AnimatedPositionedDirectional
slug: AnimatedPositionedDirectional-class
---

[PositionedDirectional] 的动画版本，只要给定的位置发生变化，就会在给定的时长内自动过渡子组件的位置。

当前环境中的 [Directionality] 用于决定 [start] 是位于左侧还是右侧。

只有作为 [Stack] 的子组件时才有效。

如果这个动画最终会改变子组件的 _尺寸_，那么这个组件是个不错的选择。如果希望尺寸保持不变、只是 _位置_ 随时间变化，那么可以考虑改用 [SlideTransition]。[SlideTransition] 在动画的每一帧只会触发重绘，而 [AnimatedPositionedDirectional] 还会触发重新布局。（[SlideTransition] 同样能感知文本方向。）

下面是使用此组件效果的示意，使用了 [Curves.fastOutSlowIn] 作为 [curve]。
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_positioned_directional.mp4}

另请参阅：

- [AnimatedPositioned]，以视觉方式指定组件的位置（与此组件相同，只不过是用于动画过渡 [Positioned]）。

## 构造函数

### new

```dart
const AnimatedPositionedDirectional({
  Key? key,
  required Widget child,
  double? start,
  double? top,
  double? end,
  double? bottom,
  double? width,
  double? height,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个以隐式方式对其位置执行动画的组件。

三个水平值（[start]、[end]、[width]）中只能设置两个，三个垂直值（[top]、[bottom]、[height]）中也只能设置两个。在这两种情况下，三个值中都必须至少有一个为 null。

## 实例属性

### bottom

子组件底边与 stack 底部之间的偏移量。

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### end

子组件末端边与 stack 末端之间的偏移量。

### height

子组件的高度。

三个垂直值（[top]、[bottom]、[height]）中只能设置两个。第三个必须为 null。

### start

子组件起始边与 stack 起始位置之间的偏移量。

### top

子组件顶边与 stack 顶部之间的偏移量。

### width

子组件的宽度。

三个水平值（[start]、[end]、[width]）中只能设置两个。第三个必须为 null。
