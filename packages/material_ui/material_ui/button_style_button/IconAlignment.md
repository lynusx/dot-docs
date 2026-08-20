---
title: IconAlignment
slug: IconAlignment-enum
---

{@template material_ui.ButtonStyle.iconAlignment}
Determines the alignment of the icon within the widgets such as:

- [ElevatedButton.icon],
- [FilledButton.icon],
- [FilledButton.tonalIcon].
- [OutlinedButton.icon],
- [TextButton.icon],

The effect of `iconAlignment` depends on [TextDirection]. If textDirection is [TextDirection.ltr] then [IconAlignment.start] and [IconAlignment.end] align the icon on the left or right respectively. If textDirection is [TextDirection.rtl] the the alignments are reversed.

Defaults to [IconAlignment.start].

<callout-box>

This sample demonstrates how to use `iconAlignment` to align the button icon to the start or the end of the button.

{@macro material_ui.dartpad_guide}

{@example /example/lib/icon_alignment/icon_alignment.0.dart#body}

</callout-box>

{@endtemplate}

## 枚举值

### start

The icon is placed at the start of the button.

### end

The icon is placed at the end of the button.
