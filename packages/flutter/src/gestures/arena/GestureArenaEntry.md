---
title: GestureArenaEntry
slug: GestureArenaEntry-class
---

用于向竞技场（arena）传递信息的接口。

同一个 [GestureArenaMember] 可以在多个竞技场中拥有多个条目，各自对应不同的指针 ID。

## 实例方法

### resolve

```dart
void resolve(GestureDisposition disposition)
```

调用此方法以声明该成员获胜（传入 accepted）或落败（传入 rejected）。

即使竞技场已经完成裁决，尝试再次裁决其中的手势识别器也是允许的。
