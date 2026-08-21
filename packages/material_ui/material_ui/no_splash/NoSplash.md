---
title: NoSplash
slug: NoSplash-class
---

一个不绘制水波纹的 [InteractiveInkFeature]。

使用 [NoSplash.splashFactory] 可以取消 [InkWell] 或 [ButtonStyle] 绘制的默认墨水水波纹。例如，创建一个在被点击时不绘制默认"涟漪"墨水水波纹的 [ElevatedButton]：

```dart
ElevatedButton(
  style: ElevatedButton.styleFrom(
    splashFactory: NoSplash.splashFactory,
  ),
  onPressed: () { },
  child: const Text('No Splash'),
)
```

## 构造函数

### new

```dart
NoSplash({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required super.color,
  VoidCallback? onRemoved,
})
```

创建一个不绘制水波纹的 [InteractiveInkFeature]。

## 静态属性

### splashFactory

用于为 [InkWell]、[InkResponse] 的 material [Theme] 或 [ButtonStyle] 指定此类型的墨水水波纹。
