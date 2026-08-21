---
title: kElevationToShadow
slug: kElevationToShadow-variable
---

Material Design 中阴影高度（elevation）到 [BoxShadow] 定义的映射表。

以下阴影高度已定义阴影：1、2、3、4、6、8、9、12、16、24。

每一项都包含三层阴影，需要将它们叠加组合才能得到该阴影高度对应的效果。

在使用 [BoxDecoration] 或其他依赖 [BoxShadow] 对象列表的类来模拟阴影时，这张表非常有用。

[kElevationToShadow] 定义的阴影使用 [BlurStyle.normal]。如果要把 [kElevationToShadow] 中的阴影转换为使用其他 [BlurStyle]（例如用于 [MagnifierDecoration]），可以考虑如下表达式：

```dart
kElevationToShadow[12]!.map((BoxShadow shadow) => shadow.copyWith(blurStyle: BlurStyle.outer)).toList(),
```

另请参阅：

- [Material]，它的阴影高度接受任意 double 值，并动态生成阴影。
- <https://material.io/design/environment/elevation.html>
