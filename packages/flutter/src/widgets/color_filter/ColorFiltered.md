---
title: ColorFiltered
slug: ColorFiltered-class
---

将 [ColorFilter] 应用到其子组件上。

该组件会根据指定的 [ColorFilter]，独立地对 [child] 内容的每个像素应用一个函数。使用 [ColorFilter.mode] 构造函数，可以借助 [BlendMode] 来应用一个 [Color]。如果需要将 [ColorFilter] 应用到 [child] 下方的内容上，请改用 [BackdropFilter] 组件。

{@youtube 560 315 https://www.youtube.com/watch?v=F7Cll22Dno8}

{@tool dartpad}
下面这两张图片应用了两种不同 [BlendMode] 的 [ColorFilter]，一种使用红色和 [BlendMode.modulate]，另一种使用灰色和 [BlendMode.saturation]。

** See code in examples/api/lib/widgets/color_filter/color_filtered.0.dart **
{@end-tool}

另请参阅：

- [BlendMode]，描述如何将源图像与目标图像混合。
- [ColorFilter]，描述一个将某种颜色修改为另一种颜色的函数。

## 构造函数

### new

```dart
const ColorFiltered({
  required ColorFilter colorFilter,
  Widget? child,
  Key? key,
})
```

创建一个将 [ColorFilter] 应用到其子组件上的组件。

## 实例属性

### colorFilter

应用到该组件子组件上的颜色滤镜。
