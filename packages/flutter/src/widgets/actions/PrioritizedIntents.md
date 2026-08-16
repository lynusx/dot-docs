---
title: PrioritizedIntents
slug: PrioritizedIntents-class
---

一个依次评估一系列指定 [orderedIntents] 以确定要执行哪一个的 [Intent]。

会使用第一个匹配到已启用动作的意图。

## 构造函数

### new

```dart
const PrioritizedIntents({required List<Intent> orderedIntents})
```

创建一个与 [PrioritizedAction] 配合使用的意图，用于指定一个意图列表，其中第一个可用的意图将被使用。

## 实例属性

### orderedIntents

按顺序进行执行评估的意图列表。当某个 [Action.isEnabled] 返回 true 时，对应的动作会被调用，并停止在有序意图列表中的继续遍历。
