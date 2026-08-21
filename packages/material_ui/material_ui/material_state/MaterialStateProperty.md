---
title: MaterialStateProperty
slug: MaterialStateProperty-typedef
---

```dart
@Deprecated(
  'Use WidgetStateProperty instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStateProperty<T> = WidgetStateProperty<T>
```

该接口供那些能根据组件的交互"状态"（即一组 [MaterialState]）[resolve] 出 `T` 类型值的类实现。

要了解更多关于 [WidgetStateProperty] 的信息，请参阅 [Flutter YouTube 频道](https://www.youtube.com/watch?v=CylXr3AF3uU)。

Material 状态属性表示的是取决于组件 material "状态"的值。该状态被编码为一组 [MaterialState] 值，例如 [WidgetState.focused]、[WidgetState.hovered]、[WidgetState.pressed]。例如，[InkWell.overlayColor] 定义了水波纹响应区（InkWell）在按下（即"溅落颜色"）、聚焦或悬停时所填充的颜色。[InkWell] 使用 overlay color 的 [resolve] 方法，根据水波纹响应区的当前状态计算出对应的颜色。

[ButtonStyle] 用于配置 [TextButton]、[ElevatedButton]、[OutlinedButton] 等按钮的外观，它拥有许多 Material 状态属性。按钮组件会追踪自身当前的 Material 状态，并在需要时对按钮样式的 Material 状态属性进行 [resolve]。

<callout-box>

此示例展示了如何使用 [MaterialStateProperty] 覆盖 [TextButton] 默认的文本和图标颜色（即"前景色"）。在此示例中，当按钮处于按下、悬停或聚焦状态时，按钮文本颜色为 `Colors.blue`；否则为 `Colors.red`。

{@macro material_ui.dartpad_guide}

{@example /example/lib/material_state/material_state_property.0.dart#body}

</callout-box>

另请参阅：

- [WidgetStateProperty]，非 Material 版本，可与 `MaterialStateProperty` 互换使用。
  {@macro material_ui.MaterialStateProperty.implementations}
