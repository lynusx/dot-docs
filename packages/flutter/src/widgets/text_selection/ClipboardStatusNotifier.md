---
title: ClipboardStatusNotifier
slug: ClipboardStatusNotifier-class
---

一个 [ValueNotifier]，其 [value] 表示剪贴板当前内容是否可以粘贴。

剪贴板的内容只能通过 [Clipboard.getData] 异步读取，因此该类维护了一个可以同步使用的值。需要时可调用 [update] 异步更新该值。

## 构造函数

### new

```dart
ClipboardStatusNotifier({ClipboardStatus value = ClipboardStatus.unknown})
```

创建一个新的 ClipboardStatusNotifier。

## 实例方法

### update

```dart
Future<void> update()
```

检查 [Clipboard] 并在需要时更新 [value]。
