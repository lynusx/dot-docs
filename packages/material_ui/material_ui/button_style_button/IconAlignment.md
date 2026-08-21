---
title: IconAlignment
slug: IconAlignment-enum
---

{@template material_ui.ButtonStyle.iconAlignment}
确定图标在以下组件中的对齐方式：

- [ElevatedButton.icon]，
- [FilledButton.icon]，
- [FilledButton.tonalIcon]。
- [OutlinedButton.icon]，
- [TextButton.icon]，

`iconAlignment` 的效果取决于 [TextDirection]。如果文本方向为 [TextDirection.ltr]，则 [IconAlignment.start] 和 [IconAlignment.end] 分别将图标对齐到左侧和右侧。如果文本方向为 [TextDirection.rtl]，则对齐方式相反。

默认为 [IconAlignment.start]。

<callout-box>

此示例演示了如何使用 `iconAlignment` 将按钮图标对齐到按钮的起始端或结束端。

{@macro material_ui.dartpad_guide}

{@example /example/lib/icon_alignment/icon_alignment.0.dart#body}

</callout-box>

{@endtemplate}

## 枚举值

### start

图标放置在按钮的起始端。

### end

图标放置在按钮的结束端。
</content>
