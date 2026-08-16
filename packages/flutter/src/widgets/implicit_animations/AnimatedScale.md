---
title: AnimatedScale
slug: AnimatedScale-class
---

[Transform.scale] 的动画版本，只要给定的缩放比例发生变化，就会在给定的时长内自动过渡子组件的缩放。

{@tool snippet}

以下代码定义了一个组件，它使用 [AnimatedScale]，每按一次按钮就将 [FlutterLogo] 的大小逐渐变化到新的缩放比例。

```dart
class LogoScale extends StatefulWidget {
  const LogoScale({super.key});

  @override
  State<LogoScale> createState() => LogoScaleState();
}

class LogoScaleState extends State<LogoScale> {
  double scale = 1.0;

  void _changeScale() {
    setState(() => scale = scale == 1.0 ? 3.0 : 1.0);
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisAlignment: MainAxisAlignment.center,
      children: <Widget>[
        ElevatedButton(
          onPressed: _changeScale,
          child: const Text('Scale Logo'),
        ),
        Padding(
          padding: const EdgeInsets.all(50),
          child: AnimatedScale(
            scale: scale,
            duration: const Duration(seconds: 2),
            child: const FlutterLogo(),
          ),
        ),
      ],
    );
  }
}
```

{@end-tool}

另请参阅：

- [AnimatedRotation]，用于对子组件的旋转执行动画。
- [AnimatedSize]，用于根据布局变化对子组件的尺寸调整执行动画。
- [AnimatedSlide]，用于按相对于子组件自身大小的给定偏移量对其位移执行动画。
- [ScaleTransition]，此组件的显式动画版本，由调用方提供 [Animation] 而非内置生成。

## 构造函数

### new

```dart
const AnimatedScale({
  Key? key,
  Widget? child,
  required double scale,
  Alignment alignment = Alignment.center,
  FilterQuality? filterQuality,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

创建一个以隐式方式对其缩放执行动画的组件。

## 实例属性

### alignment

缩放所在坐标系原点相对于盒子大小的对齐方式。

例如，若要将缩放的原点设为底部中间，可以使用 (0.0, 1.0) 这个对齐方式。

### child

树中此组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### filterQuality

以位图操作方式应用该变换时使用的过滤质量。

{@macro flutter.widgets.Transform.optional.FilterQuality}

### scale

目标缩放比例。
