---
title: GestureArenaMember
slug: GestureArenaMember-class
---

表示参与竞技场（arena）的一个对象。

接收来自 GestureArena 的回调，在该对象赢得或输掉手势协商时得到通知。对于此成员被添加到的每一个竞技场，无论该竞技场因何种原因完成裁决，[acceptGesture] 和 [rejectGesture] 中都恰好有一个会被调用。例如，即使某个成员自行使竞技场完成裁决，该成员仍然会收到 [acceptGesture] 回调。

## 实例方法

### acceptGesture

```dart
void acceptGesture(int pointer)
```

当此成员在给定指针 ID 对应的竞技场中获胜时调用。

### rejectGesture

```dart
void rejectGesture(int pointer)
```

当此成员在给定指针 ID 对应的竞技场中落败时调用。
