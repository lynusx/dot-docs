---
title: IconAlignment
slug: IconAlignment-enum
---

{@template flutter.material.ButtonStyle.iconAlignment}
Determines the alignment of the icon within the widgets such as:

- [ElevatedButton.icon],
- [FilledButton.icon],
- [FilledButton.tonalIcon].
- [OutlinedButton.icon],
- [TextButton.icon],

The effect of `iconAlignment` depends on [TextDirection]. If textDirection is [TextDirection.ltr] then [IconAlignment.start] and [IconAlignment.end] align the icon on the left or right respectively. If textDirection is [TextDirection.rtl] the the alignments are reversed.

Defaults to [IconAlignment.start].

{@tool dartpad}
This sample demonstrates how to use `iconAlignment` to align the button icon to the start or the end of the button.

** See code in examples/api/lib/material/icon_alignment/icon_alignment.0.dart **
{@end-tool}

{@endtemplate}

## 枚举值

### start

The icon is placed at the start of the button.

### end

The icon is placed at the end of the button.
