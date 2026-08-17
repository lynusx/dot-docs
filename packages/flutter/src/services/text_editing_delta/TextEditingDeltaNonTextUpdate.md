---
title: TextEditingDeltaNonTextUpdate
slug: TextEditingDeltaNonTextUpdate-class
---

一种结构，表示编辑状态的选区和（或）组字区域发生了变化，而文本值本身没有变化。

## 构造函数

### new

```dart
const TextEditingDeltaNonTextUpdate({
  required String oldText,
  required TextSelection selection,
  required TextRange composing,
})
```

创建一个增量，表示当前编辑状态的文本值没有更新。此增量包括对选区和（或）组字区域的更新。

拖动选区手柄就是会产生此类增量的一种场景：文本本身没有变化，但选区、也可能包括组字区域会发生更新。

{@macro flutter.services.TextEditingDelta.optIn}

