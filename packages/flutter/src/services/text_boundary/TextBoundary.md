---
title: TextBoundary
slug: TextBoundary-class
---

一个接口，用于在文档中给定的代码单元偏移处获取逻辑文本边界（区别于视觉边界）。

必须实现 [getTextBoundaryAt] 方法，或者同时实现 [getLeadingTextBoundaryAt] 方法和 [getTrailingTextBoundaryAt] 方法。

## 构造函数

### new

```dart
const TextBoundary()
```

一个常量构造函数，用于支持子类重写。

## 实例方法

### getLeadingTextBoundaryAt

```dart
int? getLeadingTextBoundaryAt(int position)
```

返回给定 `position` 之前或恰好位于该处的最近文本边界的偏移量；如果找不到边界，则返回 null。

如果返回值不为 null，它通常小于或等于 `position`。

返回值的范围由闭区间 `[0, string.length]` 给出。

### getTextBoundaryAt

```dart
TextRange getTextBoundaryAt(int position)
```

返回包含输入位置的文本边界范围。

返回的 [TextRange] 可能包含 `-1`，这表示在该方向上找不到边界。

### getTrailingTextBoundaryAt

```dart
int? getTrailingTextBoundaryAt(int position)
```

返回给定 `position` 之后最近文本边界的偏移量；如果在 `position` 之后找不到边界，则返回 null。

如果返回值不为 null，它通常大于 `position`。

返回值的范围由闭区间 `[0, string.length]` 给出。

