---
title: GestureArenaManager
slug: GestureArenaManager-class
---

用于消除指针事件序列含义歧义的类。

{@youtube 560 315 https://www.youtube.com/watch?v=Q85LBtBdi0U}

第一个接受（accept）的成员，或者最后一个未拒绝（reject）的成员将获胜。

关于此类在手势系统中所扮演角色的更多信息，请参阅 <https://flutter.dev/to/gesture-disambiguation>。

如需调试手势相关的问题，可以使用 [debugPrintGestureArenaDiagnostics]。

## 实例方法

### add

```dart
GestureArenaEntry add(int pointer, GestureArenaMember member)
```

向竞技场（arena）中添加一个新成员（例如手势识别器）。

### close

```dart
void close(int pointer)
```

阻止新成员进入竞技场。

此方法会在框架完成指针按下事件的分发后被调用。

### hold

```dart
void hold(int pointer)
```

阻止竞技场被清扫（sweep）。

通常情况下，竞技场会在 [PointerUpEvent] 的其余处理都完成后，通过 [sweep] 选出获胜者。如果某个识别器希望将裁决延迟到 [PointerUpEvent] 之后，可以调用此方法对竞技场执行 [hold]（保持）。要释放这一保持状态并让竞技场完成裁决，调用 [release] 即可。

另请参阅：

- [sweep]
- [release]

### release

```dart
void release(int pointer)
```

释放一次保持（hold），使竞技场可以被清扫。

如果在竞技场处于保持状态期间曾尝试过清扫，那么清扫会在释放时执行。

另请参阅：

- [sweep]
- [hold]

### sweep

```dart
void sweep(int pointer)
```

强制对竞技场进行裁决，将胜利判给第一个成员。

清扫（sweep）通常在 [PointerUpEvent] 的其余处理都完成之后进行，用于确保多个被动手势不会造成僵局，从而阻止用户与应用进行交互。

希望将裁决延迟到 [PointerUpEvent] 之后的识别器，应当调用 [hold] 来延迟清扫，直到调用 [release] 为止。

另请参阅：

- [hold]
- [release]
