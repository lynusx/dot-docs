---
title: CopySelectionTextIntent
slug: CopySelectionTextIntent-class
---

表示用户尝试复制或剪切字段中当前选区这一交互行为的 [Intent]。

## 构造函数

### cut

```dart
const CopySelectionTextIntent.cut(SelectionChangedCause cause)
```

创建一个表示用户尝试剪切字段中当前选区这一交互行为的 [Intent]。

## 静态属性

### copy

表示用户尝试复制字段中当前选区这一交互行为的 [Intent]。

## 实例属性

### cause

{@macro flutter.widgets.TextEditingIntents.cause}

### collapseSelection

如果复制操作成功，是否需要将原文本从输入字段中移除。
