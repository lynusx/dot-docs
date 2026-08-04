---
title: PrioritizedIntents
slug: PrioritizedIntents-class
---

An [Intent] that evaluates a series of specified [orderedIntents] for execution.

The first intent that matches an enabled action is used.

## 构造函数

### new

```dart
const PrioritizedIntents({required List<Intent> orderedIntents})
```

Creates an intent that is used with [PrioritizedAction] to specify a list of intents, the first available of which will be used.

## 实例属性

### orderedIntents
List of intents to be evaluated in order for execution. When an [Action.isEnabled] returns true, that action will be invoked and progression through the ordered intents stops.

