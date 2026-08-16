---
title: OverlayState
slug: OverlayState-class
---

[Overlay] 的当前状态。

使用 [insert] 和 [insertAll] 函数将 [OverlayEntry] 插入到 overlay 中。

## 实例方法

### debugIsVisible

```dart
bool debugIsVisible(OverlayEntry entry)
```

（仅限调试模式）检查给定的 entry 是否可见（即，未被某个不透明的 entry 遮挡）。

这是一个 O(N) 算法，除调试断言外不应有其他必要用途。为避免有人依赖它，此函数仅在调试模式下实现，在发布模式下始终返回 false。

### insert

```dart
void insert(
  OverlayEntry entry, {
  OverlayEntry? below,
  OverlayEntry? above,
})
```

将给定的 entry 插入到 overlay 中。

如果 `below` 非空，该 entry 会被插入到 `below` 的正下方。如果 `above` 非空，该 entry 会被插入到 `above` 的正上方。否则，该 entry 会被插入到最顶层。

同时指定 `above` 和 `below` 是错误的用法。

### insertAll

```dart
void insertAll(
  Iterable<OverlayEntry> entries, {
  OverlayEntry? below,
  OverlayEntry? above,
})
```

插入给定可迭代对象中的所有 entry。

如果 `below` 非空，这些 entry 会被插入到 `below` 的正下方。如果 `above` 非空，这些 entry 会被插入到 `above` 的正上方。否则，这些 entry 会被插入到最顶层。

同时指定 `above` 和 `below` 是错误的用法。

### rearrange

```dart
void rearrange(
  Iterable<OverlayEntry> newEntries, {
  OverlayEntry? below,
  OverlayEntry? above,
})
```

移除给定可迭代对象中列出的所有 entry，然后按给定的顺序将它们重新插入到 overlay 中。

在 `newEntries` 中提及但不存在于 overlay 中的 entry，会像使用 [insertAll] 一样被插入。

未在 `newEntries` 中提及、但存在于 overlay 中的 entry，会作为一个整体，相对于被移动的那些 entry，按 `below` 或 `above` 二者之一指定的方式，定位在结果列表中；如果指定了 `below` 或 `above`，其值必须是 `newEntries` 中的某个 entry：

如果 `below` 非空，该组会被定位到 `below` 的正下方。如果 `above` 非空，该组会被定位到 `above` 的正上方。否则，该组会被留在最顶层，所有重新排列的 entry 都位于其下方。

同时指定 `above` 和 `below` 是错误的用法。
