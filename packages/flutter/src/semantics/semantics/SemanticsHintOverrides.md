---
title: SemanticsHintOverrides
slug: SemanticsHintOverrides-class
---

提供在受支持平台上覆盖默认提示的提示值。

在 iOS 上，这些值始终会被忽略。

## 构造函数

### new

```dart
const SemanticsHintOverrides({String? onTapHint, String? onLongPressHint})
```

创建一个语义提示覆盖。

## 实例属性

### isNotEmpty

no setter
是否存在任何非空的提示值。

### onLongPressHint

长按操作的提示文本。

如果为 null，则改用标准提示。

该提示应描述长按发生时会出现什么结果，而不是描述如何完成长按操作。

不推荐："Double tap and hold to show tooltip"。推荐："show tooltip"。

### onTapHint

点击操作的提示文本。

如果为 null，则改用标准提示。

该提示应描述点击发生时会出现什么结果，而不是描述如何完成点击操作。

不推荐："Double tap to show movies"。推荐："show movies"。
