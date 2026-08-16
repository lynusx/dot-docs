---
title: DirectionalTextEditingIntent
slug: DirectionalTextEditingIntent-class
---

一个与文本编辑相关的 [Intent]，会朝当前插入符位置的给定方向执行操作。

## 构造函数

### new

```dart
const DirectionalTextEditingIntent(bool forward)
```

创建一个 [DirectionalTextEditingIntent]。

## 实例属性

### forward

如果适用，输入框是否应从当前插入符位置朝文档末尾方向执行文本编辑操作。

除非此 intent 的接收方另有说明，否则该参数会依据字符串中字符的逻辑顺序来确定方向，不受文本书写方向的影响。
