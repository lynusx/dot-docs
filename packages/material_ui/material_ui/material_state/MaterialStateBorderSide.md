---
title: MaterialStateBorderSide
slug: MaterialStateBorderSide-typedef
---

```dart
@Deprecated(
  'Use WidgetStateBorderSide instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStateBorderSide = WidgetStateBorderSide
```

定义一个 [BorderSide]，其值取决于一组表示组件交互状态的 [MaterialState]。

要使用 [MaterialStateBorderSide]，应创建一个 [MaterialStateBorderSide] 的子类，并重写抽象方法 `resolve`。

此类使现有的、具有 [BorderSide] 属性的组件实现能够扩展，从而有效支持 `MaterialStateProperty<BorderSide>` 属性值。[MaterialStateBorderSide] 只能用于文档中明确说明支持它的组件，例如 [ActionChip.side]。

<callout-box>

此示例定义了 [MaterialStateBorderSide] 的一个子类，当其组件被选中时，会解析出红色边框边。

{@macro material_ui.dartpad_guide}

{@example /example/lib/material_state/material_state_border_side.0.dart#body}

</callout-box>

此类只能用于文档中明确说明接受 [MaterialStateBorderSide] 的参数，否则只会使用默认状态。

另请参阅：

- [WidgetStateBorderSide]，非 Material 版本，可与 `MaterialStateBorderSide` 互换使用。
