---
title: DeleteCharacterIntent
slug: DeleteCharacterIntent-class
---

根据 `forward` 是否为 true，删除插入符位置之前或之后的字符。

{@template flutter.widgets.TextEditingIntents.logicalOrder}
{@endtemplate}

如果文本框没有激活的插入符（即当前选区的 [TextSelection.isValid] 为 false），通常不会响应此 intent。

## 构造函数

### new

```dart
const DeleteCharacterIntent({required bool forward})
```

创建一个 [DeleteCharacterIntent]。
