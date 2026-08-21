---
title: TabValueChanged
slug: TabValueChanged-typedef
---

```dart
typedef TabValueChanged<T> = void Function(T value, int index)
```

[TabBar] 回调的函数签名，用于报告位于 `index` 处给定 [Tab] 的底层值发生了变化。

用于 [TabBar.onHover] 和 [TabBar.onFocusChange] 回调。传入的 `value` 为 true 表示已获得焦点，或指针已悬停在标签上；为 false 表示已失去焦点，或指针已停止悬停。
