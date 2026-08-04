---
title: ClipboardStatusNotifier
slug: ClipboardStatusNotifier-class
---

A [ValueNotifier] whose [value] indicates whether the current contents of the clipboard can be pasted.

The contents of the clipboard can only be read asynchronously, via [Clipboard.getData], so this maintains a value that can be used synchronously. Call [update] to asynchronously update value if needed.

## 构造函数

### new

```dart
ClipboardStatusNotifier({ClipboardStatus value = ClipboardStatus.unknown})
```

Create a new ClipboardStatusNotifier.

## 实例方法

### update

```dart
Future<void> update()
```

Check the [Clipboard] and update [value] if needed.

