---
title: LineBoundary
slug: LineBoundary-class
---

[TextBoundary] 的子类，用于定位离给定 `position` 最近的换行处。

当给定的 `position` 正好指向一个硬换行（hard line break）时，返回的范围是该行在硬换行之前的内容范围，且不包含给定的 `position`。例如，对于字符串 "a\nb"，`position = 1` 处的换行范围是 `[0, 1)`，其中并不包含位置 `1`。

## 构造函数

### new

```dart
const LineBoundary(TextLayoutMetrics _textLayout)
```

用文本和布局信息创建一个 [LineBoundary]。

