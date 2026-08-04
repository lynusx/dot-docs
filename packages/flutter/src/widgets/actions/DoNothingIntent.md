---
title: DoNothingIntent
slug: DoNothingIntent-class
---

An [Intent] that is bound to a [DoNothingAction].

Attaching a [DoNothingIntent] to a [Shortcuts] mapping is one way to disable a keyboard shortcut defined by a widget higher in the widget hierarchy and consume any key event that triggers it via a shortcut.

This intent cannot be subclassed.

See also:

- [DoNothingAndStopPropagationIntent], a similar intent that will not handle the key event, but will still keep it from being passed to other key handlers in the focus chain.

## 构造函数

### new

```dart
const DoNothingIntent()
```

Creates a const [DoNothingIntent].

