---
title: ClipboardData
slug: ClipboardData-class
---

存储在系统剪贴板上的数据。

系统剪贴板可以包含各种媒体类型的数据。此数据结构目前仅支持纯文本数据，存放在 [text] 属性中。

## 构造函数

### new

```dart
const ClipboardData({required String? text})
```

为系统剪贴板创建数据。

## 实例属性

### text

此剪贴板数据的纯文本形式。
