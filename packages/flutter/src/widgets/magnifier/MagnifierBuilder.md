---
title: MagnifierBuilder
slug: MagnifierBuilder-typedef
---

```dart
typedef MagnifierBuilder =
    Widget? Function(
      BuildContext context,
      MagnifierController controller,
      ValueNotifier<MagnifierInfo> magnifierInfo,
    )
```

使用 [MagnifierController] 构建 [Widget] 的构建器签名。

每个放大镜只会调用该构建器一次。

若 `controller` 参数的 [MagnifierController.animationController] 字段被（由构建器）设置为一个 [AnimationController]，[MagnifierController] 会在进入和退出期间驱动该动画。

在所构建放大镜的生命周期内，`magnifierInfo` 参数会持续更新为新的 [MagnifierInfo] 实例，例如用户在文本字段周围移动手指时。
