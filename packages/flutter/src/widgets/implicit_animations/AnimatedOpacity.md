---
title: AnimatedOpacity
slug: AnimatedOpacity-class
---

[Opacity] 的动画版本，只要给定的透明度发生变化，就会在给定的时长内自动过渡子组件的透明度。

{@youtube 560 315 https://www.youtube.com/watch?v=QZAvjqOqiLY}

对透明度执行动画的开销相对较大，因为它需要将子组件绘制到一个中间缓冲区中。

下面是使用此组件效果的示意，使用了 [Curves.fastOutSlowIn] 作为 [curve]。
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_opacity.mp4}

{@tool snippet}

```dart
class LogoFade extends StatefulWidget {
  const LogoFade({super.key});

  @override
  State<LogoFade> createState() => LogoFadeState();
}

class LogoFadeState extends State<LogoFade> {
  double opacityLevel = 1.0;

  void _changeOpacity() {
    setState(() => opacityLevel = opacityLevel == 0 ? 1.0 : 0.0);
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: <Widget>[
        AnimatedOpacity(
          opacity: opacityLevel,
          duration: const Duration(seconds: 3),
          child: const FlutterLogo(),
        ),
        ElevatedButton(
          onPressed: _changeOpacity,
          child: const Text('Fade Logo'),
        ),
      ],
    );
  }
}
```

{@end-tool}

## 命中测试

将 [opacity] 设为零并不会阻止对 [AnimatedOpacity] 组件后代进行的命中测试。这可能会让用户感到困惑：他们可能什么都看不到，却误以为 [AnimatedOpacity] 隐藏组件的那片界面区域是不可交互的。

对于某些只在绘制时才计算自身位置的组件（例如 [Flow]），这实际上可能导致漏洞（从意外的几何形状到异常都有可能），因为当 [opacity] 动画达到零时，[AnimatedOpacity] 组件根本不会绘制这些组件。

为避免此类问题，将 [opacity] 设为零时通常建议同时使用 [IgnorePointer] 组件。这样可以在 [child] 正在动画消失时，阻止子树中任何子组件的交互。

另请参阅：

- [AnimatedCrossFade]，用于在两个子组件之间执行淡入淡出。
- [AnimatedSwitcher]，用于依次在多个子组件之间执行淡入淡出。
- [FadeTransition]，此组件的显式动画版本，由调用方提供 [Animation] 而非内置生成。
- [SliverAnimatedOpacity]，只要给定的透明度发生变化，就会在给定的时长内自动过渡 _sliver_ 的透明度。

## 构造函数

### new

```dart
const AnimatedOpacity({
  Key? key,
  Widget? child,
  required double opacity,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
  bool alwaysIncludeSemantics = false,
})
```

创建一个以隐式方式对其透明度执行动画的组件。

[opacity] 参数必须介于零和一之间（含两端）。

## 实例属性

### alwaysIncludeSemantics

是否始终包含子组件的语义信息。

默认为 false。

为 true 时，无论透明度设置如何，子组件的语义信息都会像组件完全可见一样被公开。这在标签可能在动画过程中被隐藏、但原本会贡献相关语义的场景中很有用。

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### opacity

目标透明度。

透明度为 1.0 表示完全不透明。透明度为 0.0 表示完全透明（即不可见）。
