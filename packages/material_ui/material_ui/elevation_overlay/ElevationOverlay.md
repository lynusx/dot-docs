---
title: ElevationOverlay
slug: ElevationOverlay-class
---

一个用于处理表示表面高度所需叠加颜色的工具类。

## 静态方法

### applyOverlay

```dart
Color applyOverlay(
  BuildContext context,
  Color color,
  double elevation,
)
```

将叠加颜色应用于表面颜色，以表示深色主题下表面高度的等级。

如果使用 Material Design 3，则不再使用这种颜色叠加方式，而是改用“表面色调”（surface tint）叠加。详情参见 [applySurfaceTint]、[ThemeData.useMaterial3]。

在深色主题下，Material 投影可能很难看清，因此表面的高度除了投影外，还应通过“叠加层”来体现。随着组件高度的增加，叠加层的不透明度也会增加。此函数会按需计算并将此叠加层应用于给定颜色。

如果环境主题为深色（[ThemeData.brightness] 为 [Brightness.dark]），且 [ThemeData.applyElevationOverlayColor] 为 true，且给定的 [color] 为 [ColorScheme.surface]，则此函数会返回叠加了半透明 [ColorScheme.onSurface] 的 [color] 版本。叠加层的不透明度根据 [elevation] 计算得出。

否则将直接返回未经修改的 [color]。

另请参阅：

- [ThemeData.applyElevationOverlayColor]，控制是否应用叠加颜色以表示高度。
- [overlayColor]，计算所需的叠加颜色。
- [Material]，使用此方法为其表面应用高度叠加。
- <https://material.io/design/color/dark-theme.html>，规定了叠加层应如何应用。

### applySurfaceTint

```dart
Color applySurfaceTint(
  Color color,
  Color? surfaceTint,
  double elevation,
)
```

将表面色调颜色应用于给定的容器颜色，以表示其高度等级。

在 Material Design 3 中，一些组件会在基础颜色上使用带有一定不透明度的“表面色调”颜色叠加，以表示它们处于凸起状态。不透明度会随高度变化，具体说明参见：https://m3.material.io/styles/color/the-color-system/color-roles。

如果 [surfaceTint] 非 null 且不是完全透明的（[Color.alpha] 不为 0），则返回的颜色是叠加了相应不透明度 [surfaceTint] 的给定 [color]。否则将直接返回未经修改的 [color]。

### colorWithOverlay

```dart
Color colorWithOverlay(
  Color surface,
  Color overlay,
  double elevation,
)
```

返回将半透明叠加层（使用 [overlay] 颜色）叠加在表面（使用 [surface] 颜色）之上混合而成的颜色。

如果使用 Material Design 3，则不再使用这种颜色叠加方式，而是改用“表面色调”叠加。详情参见 [applySurfaceTint]、[ThemeData.useMaterial3]。

叠加层的不透明度取决于 [elevation]。随着 [elevation] 增大，不透明度也会增大。

参见 https://material.io/design/color/dark-theme.html#properties。

### overlayColor

```dart
Color overlayColor(BuildContext context, double elevation)
```

计算用于在深色主题中表示高度的相应叠加颜色。

如果使用 Material Design 3，则不再使用这种颜色叠加方式，而是改用“表面色调”叠加。详情参见 [applySurfaceTint]、[ThemeData.useMaterial3]。

另请参阅：

- https://material.io/design/color/dark-theme.html#properties，规定了给定高度对应的确切叠加值。
