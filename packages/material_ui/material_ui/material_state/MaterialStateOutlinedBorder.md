---
title: MaterialStateOutlinedBorder
slug: MaterialStateOutlinedBorder-typedef
---

```dart
@Deprecated(
  'Use WidgetStateOutlinedBorder instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStateOutlinedBorder = WidgetStateOutlinedBorder
```

定义一个 [OutlinedBorder]，其值取决于一组表示组件交互状态的 [MaterialState]。

要使用 [MaterialStateOutlinedBorder]，应创建一个 [OutlinedBorder] 的子类，并实现 [MaterialStateOutlinedBorder] 的抽象方法 `resolve`。

<callout-box>

此示例定义了一个 [RoundedRectangleBorder] 的子类，并实现了 [MaterialStateOutlinedBorder]，当其组件被选中时会解析为 [RoundedRectangleBorder]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/material_state/material_state_outlined_border.0.dart#body}

</callout-box>

此类只应用于文档中明确支持接收 [MaterialStateOutlinedBorder] 的参数，否则将只使用默认状态。

另请参阅：

- [WidgetStateOutlinedBorder]，非 Material 版本，可与 `MaterialStateOutlinedBorder` 互换使用。
- [ShapeBorder]，形状轮廓的基类。
