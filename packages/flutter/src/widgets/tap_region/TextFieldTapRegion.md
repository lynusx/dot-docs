---
title: TextFieldTapRegion
slug: TextFieldTapRegion-class
---

一个 [TapRegion]，会将其子组件添加到基于 [EditableText] 文本编辑组件的点按区域分组中，例如 [TextField] 和 [CupertinoTextField]。

在失焦行为方面，被 [TextFieldTapRegion] 包裹的组件会被视为文本框的一部分。因此，当用户点按这些组件时，当前获得焦点的文本框默认不会失去焦点。这样一来，像微调按钮、复制按钮和格式化按钮这样的控件就可以与某个文本框相关联，而在与它们交互时不会导致该文本框失去焦点。

{@tool dartpad}
本示例演示了如何使用 [TextFieldTapRegion] 包裹一组用于在文本框中增减数值的"微调"按钮，同时不会导致该文本框失去键盘焦点。

本示例包含一个通用的 `SpinnerField<T>` 类，你可以将其复制粘贴到自己的项目中并进行定制。

** See code in examples/api/lib/widgets/tap_region/text_field_tap_region.0.dart **
{@end-tool}

另请参阅：

- [TapRegion]，本组件借助它来将组件添加到文本框分组中。

## 构造函数

### new

```dart
const TextFieldTapRegion({
  Key? key,
  required Widget? child,
  bool enabled,
  TapRegionCallback? onTapOutside,
  TapRegionCallback? onTapInside,
  TapRegionUpCallback? onTapUpOutside,
  TapRegionUpCallback? onTapUpInside,
  bool consumeOutsideTaps,
  String? debugLabel,
  Object? groupId = EditableText,
})
```

创建一个 const 的 [TextFieldTapRegion]。

[child] 字段是必需的。
