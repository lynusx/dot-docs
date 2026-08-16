---
title: ImageFiltered
slug: ImageFiltered-class
---

对其 child 应用一个 [ImageFilter]。

图像滤镜总是会对子组件应用其滤镜操作，即使该滤镜在概念上是"空操作"，例如半径为 0 的 ImageFilter.blur，或使用单位矩阵的 ImageFilter.matrix。将 [ImageFiltered.enabled] 设为 `false` 是禁用图像滤镜更高效的方式。

框架不会尝试优化掉"空操作"滤镜，因为它无法区分故意的空操作和只是碰巧成为空操作的滤镜。设想一个正在播放动画、恰好经过单位矩阵的 ImageFilter.matrix。如果框架将其识别为空操作，就会在动画过程中丢弃并重新创建该图层，这比保留它的开销更大。

{@youtube 560 315 https://www.youtube.com/watch?v=7Lftorq4i2o}

See also:

- [BackdropFilter]，对其 child 下方的所有内容应用一个 [ImageFilter]。
- [ColorFiltered]，对其 child 应用一个 [ColorFilter]。

## 构造函数

### new

```dart
const ImageFiltered({
  Key? key,
  required ImageFilter imageFilter,
  Widget? child,
  bool enabled = true,
})
```

创建一个对其 child 应用 [ImageFilter] 的组件。

## 实例属性

### enabled

是否对该组件的子组件应用图像滤镜操作。

出于性能考虑，建议将 enabled 设为 `false`，而不是创建一个"空操作"类型的滤镜。

### imageFilter

应用于该组件子组件的图像滤镜。
