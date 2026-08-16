---
title: AnimatedCrossFadeBuilder
slug: AnimatedCrossFadeBuilder-typedef
---

```dart
typedef AnimatedCrossFadeBuilder =
    Widget Function(
      Widget topChild,
      Key topChildKey,
      Widget bottomChild,
      Key bottomChildKey,
    )
```

[AnimatedCrossFade.layoutBuilder] 回调的函数签名。

`topChild` 是正在淡入的子组件，通常绘制在上方。`bottomChild` 是正在淡出的子组件，通常绘制在下方。

为了获得良好性能，返回的组件树应同时包含 `topChild` 和 `bottomChild`；从返回的组件到这两个子组件的树深度以及树中组件的类型应保持一致；在某个组件拥有多个子组件的位置，应分别用提供的 `topChildKey` 和 `bottomChildKey` 为顶部子组件和底部子组件设置 key。

{@tool snippet}

```dart
Widget defaultLayoutBuilder(Widget topChild, Key topChildKey, Widget bottomChild, Key bottomChildKey) {
  return Stack(
    children: <Widget>[
      Positioned(
        key: bottomChildKey,
        left: 0.0,
        top: 0.0,
        right: 0.0,
        child: bottomChild,
      ),
      Positioned(
        key: topChildKey,
        child: topChild,
      )
    ],
  );
}
```

{@end-tool}
